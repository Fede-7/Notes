## Regola pratica

Per ogni task:

1. Parti da `development` aggiornato.
2. Crea un branch con un nome che spiega lo scopo.
3. Modifica pochi file alla volta.
4. Esegui i test e il typecheck del servizio interessato.
5. Fai commit con un messaggio chiaro.
6. Apri una PR verso `development`.
7. Dopo il merge, torna su `development` e allineati con `git merge origin/development`.

Usa questi comandi in fish:

```fish
git switch development
git fetch origin
git merge origin/development
git switch -c feature/r02-mission-persistence
```

Il branch `feature/r02-mission-persistence` è il primo da creare. Non usare `rebase` o `force push`: il manifesto richiede di riallineare i branch con `merge`.

## Task 1: salvare le missioni nel database

**Crea il branch** `feature/r02-mission-persistence`.

### 1. Modifica lo schema Prisma

**Modifica** `schema.prisma` e aggiungi i modelli `Mission` e `MissionObjective`.

Perché: Prisma usa questo file come descrizione delle tabelle. Attualmente descrive l’outbox, ma non le missioni né i loro obiettivi. Gli obiettivi appartengono a una missione, quindi il modello dovrà rappresentare questa relazione.

Per ogni campo, confronta il modello di dominio in `mission.ts` e i tipi in `mission.types.ts`. Non inventare campi nuovi senza una necessità di dominio.

### 2. Crea la migrazione

Dopo la modifica dello schema, genera e applica una migrazione Prisma chiamata, per esempio, `add_missions`.

Perché: la migrazione traduce la descrizione Prisma in SQL versionato. In questo progetto le migrazioni si tengono nel repository, così il database di ogni ambiente può essere ricreato in modo ripetibile. Dopo aver modificato `schema.prisma`, usa lo strumento Prisma Migrate previsto nell’ambiente, non modificare a mano il database.

### 3. Crea il repository Prisma

**Crea** `apps/services/quest/src/missions/infrastructure/prisma-mission.repository.ts`.

Perché: il repository è l’adapter che traduce tra i modelli Prisma e il modello di dominio `Mission`. Deve implementare l’interfaccia già definita in `mission.repository.ts`: cercare una missione, salvarla e cancellarla.

Aggiungi test d’integrazione per verificare che una missione e i suoi obiettivi vengano salvati e riletti correttamente dal PostgreSQL di test. Non mettere query Prisma nel service: il service deve continuare a dipendere dall’interfaccia repository.

### 4. Collega il repository all’applicazione

**Crea** `apps/services/quest/src/missions/missions.module.ts` per registrare il repository concreto come implementazione di `MISSION_REPOSITORY`.

**Modifica** `app.module.ts` per importare `MissionsModule`.

Perché: NestJS deve sapere quale classe usare quando `MissionsService` richiede `MISSION_REPOSITORY`. Tieni questo passaggio separato dalla persistenza: il wiring può sovrapporsi alla PR #34, che modifica lo stesso modulo. Se #34 viene integrata nel frattempo, aggiorna prima il branch con `git merge origin/development` e conserva entrambe le configurazioni.

**Verifica il task:**

```fish
pnpm turbo run typecheck test --filter='@sidequest/quest'
pnpm turbo run lint --filter='@sidequest/quest' -- --deny-warnings
```

Quando lo schema o la migrazione cambiano, includi nella PR schema, migrazione, repository e test insieme.

## Task 2: rendere raggiungibili le missioni via HTTP

Quando Task 1 è pronto, crea un nuovo branch da `development`: `feature/r02-mission-api`.

### 1. Aggiungi il controller

**Crea** `apps/services/quest/src/missions/missions.controller.ts`.

Aggiungi gli endpoint per i casi d’uso già presenti in `missions.service.ts`: creare una bozza, modificarla, eliminarla, pubblicarla, ritirarla, invalidarla e leggere le viste previste.

Perché: il service contiene già le operazioni applicative; il controller è il punto che le rende disponibili tramite HTTP. Mantienilo sottile: valida l’input, ricava l’identità dell’utente autenticato e chiama il service. Non spostare nel controller regole di dominio già presenti nel service o nel dominio.

### 2. Aggiungi i test API

**Crea** test d’integrazione per ciascun endpoint: caso valido, utente non autenticato o non autorizzato, input non valido e risorsa inesistente, secondo il comportamento previsto.

Perché: i test API verificano insieme controller, autenticazione, validazione e service; i test unitari del service da soli non verificano che le rotte funzionino davvero.

### 3. Completa la conversione degli errori

**Modifica** `problem-details.filter.ts`.

Mappa ogni errore di dominio di `mission.errors.ts` a un codice HTTP appropriato e al formato RFC 9457 già usato dal servizio.

Perché: il filtro esiste già, ma gli errori di dominio non riconosciuti finiscono come 500. Il client deve ricevere errori coerenti senza esporre dettagli interni.

**Verifica il task:**

```fish
pnpm turbo run typecheck test --filter='@sidequest/quest'
pnpm turbo run lint --filter='@sidequest/quest' -- --deny-warnings
```

## Task 3: completare R03 sul backend

Crea il branch `feature/r03-mission-catalog`.

**Modifica** repository, service e controller R02 per aggiungere l’elenco pubblico delle missioni con paginazione e filtri per parola chiave, categoria e disponibilità. Definisci prima input e output con schemi Zod, seguendo gli schemi esistenti in `schemas`.

Perché: la ricerca è un caso d’uso diverso dalla lettura di una singola missione. Separare le query aiuta a testare limiti, filtri e paginazione senza complicare gli altri endpoint.

Aggiungi test per:
- risultati paginati e pagina successiva;
- filtri combinati;
- missioni in bozza o ritirate non visibili;
- obiettivi segreti e posizione non rivelati prima dell’accettazione;
- differenza tra vista pubblica e vista autore.

La mappa interattiva del frontend viene dopo. Per il backend, prima verifica che la query geografica usi PostGIS e che i dati pubblici siano quelli corretti. Il dominio conserva `location`; non rendere pubblica una posizione esatta se il requisito prevede soltanto la zona approssimata.

## Task 4: completare R04 dopo le PR #31 e #32

Aspetta che #31 e #32 siano integrate prima di iniziare questo task, perché contengono il dominio e il service R04. Poi crea `feature/r04-attempt-persistence-api`.

**Aggiungi** modelli Prisma e migrazione per i tentativi; **crea** repository Prisma e store idempotenza persistente; **registra** i provider nel modulo quest; **aggiungi** gli endpoint accept e get attempt.

Perché: il service e le regole di scadenza saranno già nel branch principale dopo i merge; questo task deve aggiungere i loro adapter persistenti e l’interfaccia HTTP, non riscrivere la logica di dominio.

Aggiungi poi lo scheduler che richiama `expireOverdueAttempts()` e registra nella stessa transazione il cambiamento e l’evento outbox. Testa il limite esatto della deadline e il retry con la stessa `Idempotency-Key`.

## Task 5: R06, eventi end-to-end

Questo task può procedere in parallelo ai Task 1–3, su `feature/r06-event-workers`, ma fai prima un piccolo disegno del flusso.

**Crea** il worker relay per `quest`, riusando `OutboxRelay` in `messaging`. **Aggiungi** un consumer JetStream per `notifications` che chiami `PrismaInbox.processOnce()` e gestisca gli eventi ammessi dal contratto.

Perché: outbox e inbox sono componenti già presenti, ma al momento nessun worker li collega a NATS. Il relay pubblica gli eventi registrati dal servizio; il consumer li riceve e li applica una sola volta.

Attendi il merge di #33 per importare gli schemi evento condivisi. Non copiare a mano le definizioni dei contratti nel servizio. Per prima cosa fai funzionare un solo evento end-to-end, con test di integrazione su NATS; poi aggiungi gli altri eventi e le relative notifiche.

## Dopo il backend core

Prosegui in questo ordine:

1. **R05:** tabelle prove e revisioni, upload con limiti di formato e dimensione, avanzamento obiettivi, revisione motivata e accredito XP idempotente.
2. **R06 restante:** notifiche per gli eventi richiesti, proiezione `user_profiles` e verifica della riconnessione SSE.
3. **Pacchetto D:** ledger XP, classifiche, badge e statistiche.
4. **Pacchetto E:** percorsi, missioni vicine e arricchimento Wikipedia.

Poi avvia il frontend: crea il workspace React/Vite, collega le API generate e costruisci schermate usando gli endpoint già testati. In questo modo il frontend non diventa il posto dove scoprire che il contratto backend è ancora instabile.

Per ogni task, tieni la PR piccola e con un solo risultato comprensibile. Prima di aprire la PR controlla che test, lint e typecheck siano verdi e che, quando hai cambiato API, eventi o schema DB, la stessa PR contenga anche i contratti, le migrazioni e i test necessari.
