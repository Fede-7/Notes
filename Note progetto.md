# Architettura e Flusso Logico di SideQuest

## Panoramica del Sistema e Infrastruttura

SideQuest è un sistema a **microservizi** TypeScript organizzato come **monorepo** gestito da `pnpm` con le task orchestrate da `Turborepo`.

```yaml
packages:
  - 'apps/services/*'
  - 'apps/web'
  - 'packages/*'
```

- **`apps/services`**: contiene i tre microservizi NestJS `identity`, `quest` e `notifications`.
- **`packages/contracts`**: schemi Zod e contratti di evento condivisi tra i servizi.
- **`packages/messaging`**: client NATS/JetStream, busta dell'evento e classe `OutboxRelay`.
- **`packages/tooling`**: configurazioni condivise di lint, formato e `tsconfig`.
- **`turbo.json`**: definisce le task `build`, `typecheck`, `lint` e `test`, ognuna dipendente da `^build`.

L'infrastruttura locale è descritta da `infra/compose.yaml`: un container PostgreSQL con estensione PostGIS (`postgis/postgis:17-3.5`) e un container NATS avviato con JetStream abilitato (`-js`). Il database ha un utente e uno schema per servizio, creati allo script di inizializzazione `infra/postgres/init/01-service-databases.sql` solo al primo avvio del volume.

> [!warning] Database per service
> **Ogni microservizio possiede il proprio database** e non può leggere le tabelle altrui: nessuna chiave esterna attraversa il confine di un servizio, per esempio `Notification.recipientId` è un identificativo ma non una FK verso `identity`.

**NATS JetStream** è il broker degli eventi tra i servizi: ogni produttore ha uno stream dedicato, come `IDENTITY` con soggetti `identity.>`.

## Modellazione dei Dati con Prisma

Ogni servizio ha il proprio `prisma/schema.prisma` e genera il client dentro il package, non in `node_modules`: con `pnpm` tre servizi condividerebbero una sola copia del client generato.

```prisma
generator client {
  provider            = "prisma-client"
  output              = "../src/generated/prisma"
  moduleFormat        = "esm"
  importFileExtension = "js"
}
```

### Il modello di identity

- **`User`**: `username` ed `email` uniche, `Role` (`USER`, `MODERATOR`, `ADMIN`), `UserStatus` e campo `version`, incrementato a ogni modifica che emette un evento e usato come `aggregateVersion`.
- **`Session` e `RefreshToken`**: una famiglia di refresh token è una sessione; `userId` è deliberatamente non chiave esterna, perché lo store deve accettare qualunque id utente.
- **`EmailToken`**: memorizza il SHA-256 del token, mai il token stesso, per i link email monouso.
- **`OutboxEvent`**: riga per ogni evento `identity.user.*`, con indice su `publishedAt`.

### Il modello di quest

- **`Mission`**: `MissionStatus` (`DRAFT`, `PUBLISHED`, `WITHDRAWN`, `INVALIDATED`), `MissionMode`, difficoltà, xp e finestra di disponibilità; le colonne geografiche PostGIS `geography(Point, 4326)` sono mappate come `Unsupported` e indicizzate con `Gist`.
- **`MissionObjective`**: obiettivi ordinati della missione, con `ObjectiveKind` ed `EvidenceFormat`.
- **`Attempt`**: al massimo un tentativo per coppia missione-esploratore, con `deadline` e indice su `status, deadline`.
- **`AttemptObjectiveProgress`**: avanzamento per obiettivo con chiave composta `(attemptId, objectiveId)`.
- **`AcceptIdempotencyKey`**: chiavi di idempotenza per i ritentati di accettazione di una missione.

```prisma
model Attempt {
  missionId  String        @map("mission_id") @db.Uuid
  explorerId String        @map("explorer_id") @db.Uuid
  status     AttemptStatus @default(IN_PROGRESS)
  @@unique([missionId, explorerId])
}
```

### Il modello di notifications

- **`Notification`**: messaggio permanente della inbox; l'univocità su `(sourceEventId, recipientId)` rende la redelivery di un evento un no-op, e l'`id` UUIDv7 ordina per creazione facendo da cursore di paginazione.
- **`InboxEvent`**: una riga per ogni evento già elaborato, base dell'idempotenza del consumatore.
- **`UserProfile`**: proiezione locale degli utenti di `identity`, con `usernameVersion` e `statusVersion` che ricordano da quale `aggregateVersion` proviene ogni campo.

> [!def] Transactional outbox
> **Tabella `outbox`** con la stessa forma in tutti i servizi: ogni evento è scritto nella stessa transazione della modifica di stato che lo genera, poi un relay lo pubblica sul broker e ne marca `publishedAt`.

## Architettura Interna dei Microservizi NestJS

### Bootstrap e configurazione

`main.ts` crea l'applicazione con `NestFactory`, applica la funzione `configureApp` e, quando `NODE_ENV` è `development`, monta Swagger sul prefisso API. La configurazione è validata all'avvio: `ConfigModule.forRoot` passa ogni variabile a `envSchema.parse`, uno schema Zod in `config/env.schema.ts`.

```typescript
providers: [
  { provide: APP_GUARD, useClass: ThrottlerGuard },
  { provide: APP_FILTER, useClass: ProblemDetailsFilter },
  JwtAuth,
],
```

- **`ThrottlerGuard`** globale: limite di 100 richieste al minuto per servizio.
- **`ProblemDetailsFilter`** globale: converte le eccezioni in risposte Problem Details uniformi.
- **`PrismaService`**: estende `PrismaClient` con adapter `PrismaPg`, legge `DATABASE_URL` da `ConfigService` e gestisce `$connect` e `$disconnect` nei cicli di vita del modulo.

### Autenticazione e guardie

`identity` è l'unico servizio che emette token: `AuthenticationModule.forRootAsync` firma access token con algoritmo `ML-DSA-44` (JWT post-quantum) e TTL di 10 minuti, con refresh token a 30 giorni; `quest` e `notifications` dichiarano `AuthenticationModule.forRoot({ refreshToken: false })`, perché verificano soltanto. Il provider `JwtAuth` estende `JwtBearerProvider`, recupera il token anche dal cookie `sq_access` quando manca l'header `Authorization` e accetta solo utenti con stato `ACTIVE`. Il `jwks.controller.ts` pubblica le chiavi di verifica (`JWKS`) per gli altri servizi.

```typescript
async validate({ sub }: JwtClaims) {
  if (!sub) return null;
  const user = await this.usersRepository.findById(sub);
  return user?.status === 'ACTIVE' ? user : null;
}
```

### Controller, schemi di ingresso e autorizzazione

I controller restano smistatori senza logica di business: la decisione di autorizzazione è delegata a una policy con il decoratore `@Can`, mentre i corpi delle richieste sono validati da schemi Zod passati direttamente al decoratore di parametro. L'identità dell'utente arriva sempre dalla sessione tramite `@CurrentUser()`, mai da un campo della richiesta.

```typescript
@Patch('me')
@Can(UserPolicy, 'updateSelf')
updateMe(@CurrentUser() currentUser: User,
  @Body({ schema: updateProfileSchema }) changes: UpdateProfileDto) {
  return this.usersService.updateProfile(currentUser.id, changes);
}
```

### Service, dominio e repository

In `identity` il **service** incapsula le regole, per esempio `changeRole` revoca tutte le sessioni dell'utente perché il ruolo viaggia nei token, e il **repository** traduce le operazioni in query Prisma. In `quest` la struttura è esagonale: `domain` contiene funzioni pure del ciclo di vita (`createDraftMission`, `publishMission`, `withdrawMission`), `application` il servizio che orchestra e `infrastructure` l'adapter Prisma. Il binding porta-adattatore avviene nel modulo, con il token `MISSION_REPOSITORY`.

```typescript
providers: [
  MissionsService,
  { provide: MISSION_REPOSITORY, useClass: PrismaMissionRepository },
],
```

- **`CLOCK` e `ID_GENERATOR`**: tempo e identificatori (UUIDv7) sono dipendenze iniettabili, così i test li controllano.
- **Colonne PostGIS**: non esposte dal client Prisma perché mappate come `Unsupported`, sono lette e scritte con SQL parametrizzato dentro l'adapter `PrismaMissionRepository`.

```typescript
await tx.$executeRaw`
  UPDATE "missions"
  SET "location" = ${pointSql(mission.location)},
      "approximate_center" = ${pointSql(zoneCenter)}
  WHERE "id" = ${mission.id}`;
```

L'adapter sincronizza gli obiettivi con `updateMany` limitato a `missionId` e crea solo se la riga manca, perché le relazioni `ON DELETE RESTRICT` verso i tentativi vietano di cancellare e ricreare gli obiettivi di una missione con tentativi attivi.

### Eventi tra servizi

`packages/contracts` definisce con `defineEvent` i tipi di evento nel formato `<service>.<aggregate>.<fact>.v<N>`, come `identity.user.registered.v1`, insieme ai payload Zod `strict`; `packages/messaging` definisce la **busta** dell'evento che viaggia sul broker.

```typescript
export const eventEnvelopeSchema = z.object({
  eventId: z.uuid(),
  type: z.string().regex(EVENT_TYPE_PATTERN),
  occurredAt: z.iso.datetime({ offset: true }),
  producer: z.enum(PRODUCERS),
});
```

Il flusso di pubblicazione procede sempre nello stesso ordine: il repository scrive la riga in `outbox` nella stessa `$transaction` della modifica, il `OutboxRelayService` legge le righe non pubblicate tramite `PrismaOutboxStore` e le passa alla classe `OutboxRelay`, che pubblica in ordine batch per batch e marca `publishedAt` solo dopo l'acknowledgment del broker. Senza la variabile `NATS_URL` il relay resta fermo e gli eventi aspettano nella outbox: l'avvio non aspetta mai il broker, la connessione è ritentata in background.

> [!info] Consegna at-least-once
> **JetStream consegna ogni evento almeno una volta**: il broker scarta i duplicati per `eventId` e ogni consumatore deve rendere idempotente la propria elaborazione con l'inbox.

Il consumatore di `notifications` registra due **durable consumer** separati: `notifications` per gli eventi di `quest`, che generano notifiche, e `notifications-user-profiles` per gli eventi di `identity`, che alimentano la proiezione dei profili. La classe `PrismaInbox` esegue l'handler solo se l'evento non è mai stato processato.

```typescript
const { count } = await tx.inboxEvent.createMany({
  data: [{ eventId: event.eventId, type: event.type, processedAt }],
  skipDuplicates: true,
});
if (count === 0) return false;
await handle(tx);
```

## Architettura della Single Page Application

Il workspace dichiara il package `apps/web` per la SPA, che nella branch `development` non è ancora presente come codice frontend. I vincoli che il backend impone alla SPA restano comunque fissati dal codice dei servizi.

- **Autenticazione**: l'access token viaggia nel cookie `sq_access`, accettato dal provider `JwtAuth` in alternativa all'header `Authorization`, con TTL di 10 minuti; il refresh token dura 30 giorni e le operazioni amministrative revocano tutte le sessioni con `TokenService.revokeAll`.
- **Scoperta delle API**: ogni servizio pubblica un `openapi.json` e in sviluppo monta Swagger sul prefisso API, così i tipi di richiesta e risposta coincidono con gli schemi Zod dei controller.
- **Contratto degli errori**: le risposte di errore seguono il formato Problem Details prodotto da `ProblemDetailsFilter`.
- **Aggiornamenti in tempo reale**: l'endpoint `@Sse('stream')` della inbox espone Server-Sent Events con evento `notification` e un `ping` ogni 25 secondi.

```typescript
@Sse('stream')
@ApiProduces('text/event-stream')
stream(@CurrentUser() user: AuthUser,
  @Headers('last-event-id') lastEventId?: string,
  @Query('lastEventId') lastEventIdQuery?: string,
) { /* ... */ }
```

Il flusso dati della SPA con l'inbox procede così: la lista `GET /inbox` è impaginata per cursore dal più recente; la stream SSE accetta l'header `Last-Event-ID`, inviato dal browser alla riconnessione, oppure il parametro `lastEventId` in query quando è la SPA stessa a riaprire lo stream, e riproduce prima le notifiche memorizzate dopo quel punto; lo stream termina alla scadenza del token, quindi la SPA deve riconnettersi dopo aver rinnovato la sessione.

## Flusso End-to-End di una Feature e Vincoli Architetturali

### Registrazione di un utente

Il percorso dell'evento `identity.user.registered.v1` mostra la collaborazione tra i tre servizi.

1. `UsersRepository.create` inserisce la riga `User` e la riga `OutboxEvent` nella stessa `$transaction`.
2. `OutboxRelayService` pubblica l'evento sullo stream `IDENTITY` di JetStream.
3. Il durable consumer `notifications-user-profiles` riceve l'evento: `PrismaInbox` ne registra l'identificativo e `UserProfileProjection` aggiorna la proiezione.
4. La proiezione confronta l'`aggregateVersion` dell'evento con `usernameVersion` e `statusVersion` memorizzate: un evento tardivo o rideliverato non sovrascrive un valore più recente.

> [!error] Consumo non idempotente
> **Senza l'inbox transazionale una redelivery crea duplicati**: la registrazione dell'`eventId` deve avvenire nella stessa transazione degli effetti dell'evento, altrimenti un fallimento a metà lascia lo stato incoerente.

### Accettazione di una missione

L'accettazione di una missione da parte di un esploratore applica le regole di unicita e idempotenza del servizio `quest`, descritte qui sotto.

- **Unicità del tentativo**: il vincolo `@@unique([missionId, explorerId])` blocca a livello di database un secondo tentativo sulla stessa missione.
- **Idempotenza delle richieste**: `AcceptIdempotencyKey` lega ogni chiave dei ritentati allo stesso `attemptId`, così una richiesta ripetuta non crea un secondo tentativo.
- **Contatore concorrente**: `attemptsCount` è incrementato atomicamente dall'adapter dei tentativi e il salvataggio di una missione non lo riscrive mai, per non annullare un'accettazione avvenuta nel frattempo.

### Vincoli architetturali del sistema

Le regole che il codice di SideQuest applica in modo trasversale definiscono i confini del progetto.

- **Dipendenze verso il basso**: il flusso è controller, poi service, poi repository; il service non conosce oggetti HTTP, header o status code.
- **Dati privati confinati**: i payload degli eventi di `identity` sono schemi `strict` con soli identificativi pubblici, nickname e stato; email, nomi propri e hash delle password non attraversano mai il confine del servizio.
- **Coerenza transazionale**: ogni scrittura su più tabelle passa da `$transaction`, dalla creazione utente con outbox alla sincronizzazione degli obiettivi.
- **Degradazione controllata**: senza broker gli eventi restano nella outbox del produttore o nella stream, senza perdita, e gli endpoint di health permettono ai container di verificarne la disponibilità.
- **Versionamento dei contratti**: ogni tipo di evento porta un suffisso `v<N>`, quindi un produttore e un consumatore possono evolvere senza rompersi finché il payload rispetta lo schema Zod condiviso.
