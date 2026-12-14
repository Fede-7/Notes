# Diario di bordo — Review codebase SideQuest (Qwen4 locale)

> Revisione incrementalе eseguita da **Qwen4 35B-A3B (IQ3_XXS)** in locale via LM Studio + OpenCode,
> supervisionata dall'orchestratore. Ogni batch legge solo i file indicati e appende qui sotto.
> Fonti escluse per policy: `dist/`, `node_modules/`, `.turbo/`, `src/generated/`, binari, lockfile.

## Indice
1. Intento e documentazione (docs, ADR, SRS, README)
2. Packages condivisi (contracts, messaging, tooling)
3. Servizio Quest — codice
4. Servizio Quest — test e persistenza
5. Servizio Identity — codice
6. Servizio Identity — test e persistenza
7. Servizio Notifications
8. Infra, CI, configurazioni
9. Flusso logico end-to-end
10. Contraddizioni e bug prioritari
11. Domande aperte

---

## Batch 1 — Intento e documentazione

### README.md (root)
- **Scopo dichiarato:** nessuno. Il file è un stub di una riga (`# SideQuest`).
- **Problemi:** nessuna istruzione di avvio, architettura o link alla documentazione. Contraddice la scadenza TECWEB del 18/12/2026 (MANIFESTO §1: "scheda sintetica, README") e l'affermazione MANIFESTO.md:152 ("`docker compose up` avvia tutto"): il comando reale è `docker compose -f infra/compose.yaml up -d` e non avvia affatto i servizi applicativi.

### docs/MANIFESTO.md
- **Scopo:** decisioni architetturali definitive (v1.2, 06/12/2026), fonte di verità per codice e PR; regola §10 per le modifiche via ADR approvato da tutti e tre i membri.
- **Concetti chiave:** 3 microservizi + SPA + gateway Caddy; DB per servizio con utenti distinti; zod come unica fonte di verità; JWT ML-DSA-44 TTL 10 min; NATS JetStream + outbox/inbox; SSE; merge commit (ADR-19); gate CI §7.
- **Problemi/contraddizioni:**
  - MANIFESTO.md:152 promette `docker compose up` con "migrazioni e seed compresi", ma `infra/compose.yaml` contiene solo postgres+nats e i README dei servizi richiedono `prisma migrate deploy` (+seed) manuali per servizio.
  - MANIFESTO.md:48 e :146 prevedono gateway Caddy (`infra/caddy/`) e rotta `/.well-known/jwks.json`; nessun servizio caddy in compose.yaml (accettabile solo se il gateway è fuori scope dev, ma non è dichiarato).
  - MANIFESTO.md:150 elenca branch di lavoro `feature/*`, `fix/*`, `docs/*`; ADR-19:24 include anche `test/*`, `refactor/*`, `chore/*`, `ci/*` nel ruleset — elenco incoerente tra i due documenti.
  - MANIFESTO.md:107 elenca claim `sub, roles, amr, jti`; ADR-20:34 aggiunge `iat, exp` — dettaglio minimo, da allineare.

### docs/requirements/srs.md
- **Scopo:** SRS v1.0 per la consegna anticipata INGSW; requisiti R01–R06 + D (R16–R18) + E (R19–R21), UC formalizzato UC-04.1, matrice di tracciabilità completa.
- **Punti di forza:** assunzioni A-01…A-24 con alternative scartate; RD verificabili; estensioni del caso d'uso coprono idempotenza, concorrenza e orologio client (coerenti con MANIFESTO §5–6 e RNF-06/07).
- **Problemi:**
  - srs.md:10,12,14 — placeholder `[matricola]` non compilati nel front-matter: da riempire prima della consegna.
  - Glossario (srs.md:68–69) definisce *Esploratore* e *Autore* come "ruolo", ma `apps/services/identity/README.md:43` ammette solo i ruoli `user`, `moderator`, `admin`: Esploratore/Autore sono derivati da partecipazione/proprietà, non ruoli persistiti. Da chiarire per non ingannare chi implementa le policy (MANIFESTO §5: policy nel servizio proprietario).
  - RNF-12 ("oltre 3 s") vs MANIFESTO.md:94 (timeout 1.500 ms + max un retry = ~3 s): coerenti solo se il retry è incluso; da esplicitare.
  - Riferimenti a `diagrams/*.svg` e `mockups/uc04-m*.png`: non verificabili in questo batch (binari esclusi) — verificare che esistano nel repo.

### docs/adr/ADR-19 e ADR-20
- **Scopo:** ADR-19: merge commit verso `development`, branch persistenti, no rebase/force-push. ADR-20: firma access token ML-DSA-44 (FIPS 204) con JWKS AKP e patch pnpm su `@nestjs/authentication@0.1.8`.
- **Verifica incrociata positiva:** la patch è registrata in `pnpm-workspace.yaml:12-13` (`patchedDependencies`) come promesso da ADR-20:41; il requisito Node `>= 24.7.0` (ADR-20:35) coincide con `package.json:7` (`engines.node`) e i README dei tre servizi.
- **Problemi:**
  - Entrambi gli ADR hanno stato **"proposto"** (ADR-19:3, ADR-20:3), ma il manifesto v1.2 li incorpora come decisioni definitive e dichiara "Stato: approvato". La procedura §10 richiede approvazione di tutti i membri nella PR: gli stati degli ADR vanno aggiornati a "approvato" (o il manifesto sta violando la propria regola).
  - ADR-20:13 dà per scontato che `node:crypto` espone ML-DSA e export JWK AKP senza flag: da verificare su Node 24.7 reale (se il supporto è sperimentale serve un flag o una prova di test in CI — non verificabile in questo batch).
  - ADR-19:39 cita il repo `GritHat/SideQuest` per la verifica dei ruleset: i settings del repository non sono verificabili dai file.

### README dei servizi (quest, identity, notifications)
- **Scopo:** setup locale, endpoint, autenticazione via JWKS AKP, quality checks. Porta 3000/3001/3002 coerente con il routing MANIFESTO §3.
- **Problemi/osservazioni:**
  - `apps/services/quest/README.md:39-41`: la tabella endpoint elenca **solo** `GET /health`, mentre il manifesto (§2) attribuisce a quest missioni, obiettivi, tentativi, prove e Discovery. O il servizio è in fase iniziale (da verificare rispetto alla consegna backend del 18/12) o il README è incompleto.
  - `apps/services/identity/README.md:76`: password demo shared `Password123!` per tutti gli account seed — accettabile solo dev; assicurarsi che non compaia in ambienti dimostrativi consegnati (RNF-04).
  - Coerenza positiva: account demo (admin/moderator/author/explorer) identici tra MANIFESTO.md:152 e identity README:78-83.
  - notifications README:43: workaround `?lastEventId=` per EventSource ben documentato; lo stream muore alla scadenza del token (≤10 min) con reconnect SPA — coerente con MANIFESTO §3/§5, ma il costo di riconnessione ogni ≤10 minuti va testato (RNF-08: notifica entro 2 s).

### package.json / pnpm-workspace.yaml / turbo.json
- **Scopo:** monorepo root delega a Turborepo; workspace `apps/services/*`, `apps/web`, `packages/*` — coincide con MANIFESTO §8.
- **Problemi minori:**
  - `package.json:9-15`: nessuno script root di avvio/seed; nessun aggregato `test:integration`. La promessa "un solo comando" (RNF-14) è lontana.
  - `turbo.json`: `typecheck` e `lint` dipendono da `^build` (serve il client Prisma generato) — ok, ma significa che un errore di build blocca anche lint/typecheck con messaggi meno chiari; `openapi:generate` non è un task turbo (CI lo esegue per servizio, non cachato).

### infra/ (compose.yaml, README.md, 01-service-databases.sql)
- **Scopo:** postgres+postgis su 5433 e NATS JetStream su 4222/8222, bind su 127.0.0.1; un DB e un utente per servizio con isolamento reciproco.
- **Punti di forza:** il trucco PostGIS nello schema `extensions` + `quest_shadow` pre-creato (SQL:12-14, README:29) aggira correttamente il `DROP SCHEMA public CASCADE` di Prisma; `REVOKE ALL ... FROM PUBLIC` incluso sul DB `postgres` (SQL:21).
- **Problemi:**
  - compose.yaml non contiene né caddy né i servizi applicativi né job di migrazione/seed → vedi contraddizione col manifesto §8 sopra.
  - Credenziali dev debolissime (`postgres/postgres`, `identity/identity`…): dichiarate "dev-only", ok, ma il file SQL gira solo al primo avvio del volume: se lo schema cambia, serve `down -v` (documentato in infra/README.md:44).
  - Healthcheck NATS usa `wget`: presente nell'immagine alpine busybox, ma da confermare che non fallisca su `nats:2.11-alpine`.

### .github/ (ci.yml, branch-policy.yml, dependabot.yml, PR template)
- **Scopo:** gate di qualità per PR e push; policy dei branch; update delle Actions pinizzate per SHA; template PR con DoD.
- **Problemi:**
  - **Manca il job E2E**: MANIFESTO §7 (riga 139) richiede "E2E smoke" tra i gate di merge, ma `ci.yml` ha solo identity/notifications/messaging/quest (typecheck/lint/unit/integrazione/OpenAPI/migrazioni). Nessun Playwright in CI.
  - **Manca SonarQube**: ADR-14 (MANIFESTO.md:86) lo prevede per il backend; nessun step o workflow dedicato nel batch.
  - `ci.yml:45`: job identity usa `node-version: '^24.7.0'` mentre gli altri usano `'>=24.7.0 <25'` — incoerenza di stile, stesso range risolto; uniformare.
  - `branch-policy.yml:39-44`: il check "stacked-pr" fallisce *sempre* per PR verso branch di lavoro (intenzionale e documentato), ma resta un check rosso permanente finché la base non cambia: ok, purché il team sappia che è atteso.
  - La policy "merge commit obbligatorio / squash disabilitato" (ADR-19) vive solo nelle impostazioni del repo: nessun workflow la verifica — da confermare via `gh api` come indicato in ADR-19:39.
  - Positivi: checkout/setup-node pinizzati per SHA, `permissions` minimi, dependabot solo su github-actions (coerente con MANIFESTO §8 sui major update).

### Contraddizioni tra documenti (riassunto)
1. Manifesto §8 "compose up avvia tutto" vs infra reale (solo DB+bus, setup manuale per servizio).
2. ADR-19/ADR-20 "proposti" vs manifesto v1.2 che li dichiara approvati e definitivi.
3. Gate CI del manifesto (§7) con E2E smoke vs ci.yml senza E2E.
4. Ruoli SRS (Esploratore/Autore come ruoli) vs enum identity (`user/moderator/admin`).
5. Gateway Caddy previsto dal manifesto ma assente dall'infra locale.

### Domande aperte
- Quest è volutamente solo `/health` in questa fase? Gli endpoint di missione arriveranno entro il 18/12 (consegna backend)?
- Dove e come gira l'E2E (tests/e2e) se non in CI? E SonarQube Cloud?
- I file citati da ADR-20 (`patches/@nestjs__authentication@0.1.8.patch`, `scripts/generate-keys.mjs`, `test/auth.int-spec.ts`) esistono davvero? (non leggibili in questo batch)
- ML-DSA in `node:crypto` richiede flag sperimentale su Node 24.7? La prova verificabile dell'ADR-20 lo dimostra?
- I ruleset citati da ADR-19 sono applicati al repo reale?
- Diagrammi SVG e mockup PNG referenziati dall'SRS sono presenti nel repository?

## Batch 2 — Packages condivisi

### Contratto condiviso: assente
`packages/contracts/src/index.ts` è un guscio vuoto (`export {}`, riga 2): nessun tipo di evento, nessuno schema Zod. Eppure `packages/messaging/package.json:20` dichiara zod come dipendenza e il README di messaging (riga 18) afferma che i tipi di evento "belong to the producer's contract (`defineEvent` in `packages/contracts`)". Contraddizione interna: il contratto non esiste ancora, quindi ogni servizio rischia di ridefinire schemi payload in modo divergente. Il package è pronto (build/typecheck/lint ok) ma inutilizzato.

### Envelope ed eventi
- `envelope.ts`: schema completo e ben validato (`eventId` UUID, `type` con regex, `occurredAt` con offset obbligatorio, `producer` enum, `aggregateVersion` intero non negativo). `defineEvent` valida il nome del tipo a definizione (riga 54), `readEvent` fa il narrowing del payload.
- Duplicazione: i producer sono hard-coded due volte — array `PRODUCERS` (riga 4) e regex `EVENT_TYPE_PATTERN` (riga 9). Aggiungere un servizio richiede editare entrambi; la divergenza passerebbe inosservata finché zod non rifiuta il nuovo producer a runtime.
- Il README (riga 7) dice "eventId (UUIDv7)" ma `z.uuid()` (riga 16) accetta qualsiasi versione di UUID: nessuna garanzia v7, quindi ordinabilità temporale degli ID non assicurata dal contratto.

### Outbox relay
`outbox-relay.ts`: design corretto — publish sequenziale con stop alla prima fallenza (riga 49-52), `markPublished` solo dopo ack del broker in un `finally` (riga 53-57), così un crash tra publish e mark porta a ri-publish, deduplicato da JetStream. Il loop `start()` gestisce bene stop/backlog (batch pieno → tick immediato, riga 82). Debolezza: nessun backoff esponenziale — un broker giù viene ritestato ogni `intervalMs` all'infinito con spam su `onError`.

### JetStream: durabilità, ack, idempotenza, ordering
- Una stream per producer (`QUEST`, subject `quest.>`), consumer pull durable con ack esplicito e `DeliverPolicy.All`: durabilità affidata al broker, resume dopo restart coperto dai test.
- Idempotenza a due livelli: `msgID = eventId` (jetstream.ts:46) deduplica **solo entro la finestra di 2 minuti** di JetStream; per outage più lunghi la vera rete di sicurezza è l'inbox del consumer, demandato ai servizi (README riga 17). Il codice non lo verifica.
- Ordering: relay in-order + consumo sequenziale (`max_messages: 50`, un evento alla volta) garantiscono ordering per stream; head-of-line blocking accettato e documentato (righe 112-114), con `aggregateVersion` come difesa lato consumer.
- Ack: handler ok → ack; throw → nak con retry (default 5 s); envelope invalido → term (riga 96). Ma un **payload** non valido lancia da `readEvent` dentro l'handler → viene trattato come errore temporaneo e ritestato fino a `max_deliver=20`, per poi sparire: nessun dead-letter/overflow configurato (riga 129).

### Rischi concreti
1. `jetstream.ts:26-33` — race in `ensureStream`: due processi che partono insieme ottengono `StreamAlreadyExists` (non gestito, solo `StreamNotFound`) → crash all'avvio. Stesso problema per consumer in righe 131-144.
2. `jetstream.ts:99-107` + `envelope.ts:82` — payload avvelenato ritestato 20 volte e perso silenziosamente (nessun error stream).
3. `jetstream.ts:38` — dedup a 2 minuti: ri-publish dopo outage lungo produce duplicati che arrivano ai consumer; l'inbox è obbligatorio ma non imposto dal codice.
4. `envelope.ts:4,9` — lista producer duplicata in due punti.
5. `oxlintrc.json:3` — `no-explicit-any` spento: indebolisce la strictness dichiarata da `tsconfig.base.json:17`; nessuna altra regola configurata (lint quasi vuoto).
6. `tsconfig.base.json:18` — `strictPropertyInitialization: false` rammolla strict; righe 10-11 (`emitDecoratorMetadata`) suggeriscono residui di scaffold senza decorator visibili in questi package.

### Copertura test
Buona: `envelope.spec.ts` copre naming, validazioni e readEvent; `outbox-relay.spec.ts` copre ordering, batchSize, resume da fallimento e loop con fake timers; `jetstream.int-spec.ts` (Testcontainers) verifica dedup reale, ordering+retry, resume durable e term del veleno. Lacune: `ensureStream`, `JetStreamPublisher.publish` e la configurazione consumer non hanno test unitari; nessun test su esaurimento di `max_deliver`, race di stream/consumer, o `markPublished` che fallisce dopo il publish. Il config integration (riga 9) punta a `test/setup/global-setup.ts`, fuori da questo batch: non verificato.

### Sintesi
- Il protocollo di messaging è solido e onestamente documentato (at-least-once, dedup a finestra, inbox demandato ai servizi); i test reali confermano il comportamento chiave.
- Il contratto condiviso non esiste: `packages/contracts` è vuoto mentre il README lo dà per esistente — da riempire prima che i servizi definiscano eventi in modo divergente.
- Rischi operativi veri: race all'avvio su stream/consumer, messaggi con payload invalido persi senza dead-letter, duplicati oltre la finestra di 2 minuti.
- Tooling indebolito rispetto alla strictness dichiarata (`no-explicit-any` off, `strictPropertyInitialization` false, lint quasi vuoto).
- Piccole incoerenze da sistemare: producer duplicati nel codice, "UUIDv7" non imposto dallo schema, residui di decorator nel tsconfig base.

## Batch 3 — Servizio Quest (codice)

### Modello dati (schema.prisma + migrazioni)
- `OutboxEvent` → tabella `outbox`: id/eventId UUIDv7, eventType, aggregateId+version, correlationId, payload JSONB, occurredAt/publishedAt; unique su eventId, index su publishedAt. Coerente con manifesto §3/ADR-15… sulla carta.
- `Mission` → `missions`: autore, status, title/presentation/category, difficulty, xp, mode (ORDINARY/SECRET_TIMED), durationMinutes, `location` e `approximate_center` come PostGIS `geography(Point,4326)` (Unsupported nel client Prisma), raggio zona, finestra availabilityWindow, equipmentNotes, attemptsCount, timestamp di ciclo di vita. Indici Gist su location e approximate_center.
- `MissionObjective`: order, title/description, kind (SELF_REPORTED/EVIDENCE_REQUIRED), evidenceFormat (TEXT/IMAGE); FK cascade; index (missionId, order).
- **Manca del tutto il modello Attempt**: nessuna tabella/migrazione per tentativi né progresso obiettivi, nonostante l'intero strato domain/application di `attempts/` esista.

### State machine missioni (`mission.lifecycle.ts`)
DRAFT → PUBLISHED (solo autore; validazione completezza) · DRAFT → eliminabile (solo autore) · PUBLISHED → WITHDRAWN (autore) · PUBLISHED|WITHDRAWN → INVALIDATED (ruolo `admin`, reason non vuoto). Nessuna uscita dagli stati terminali. Update consentito su DRAFT **o** PUBLISHED con `attemptsCount === 0`.

### State machine tentativi (`attempt.types.ts` / `attempt.lifecycle.ts`)
Stati: IN_PROGRESS, IN_REVIEW, SUCCEEDED, ABANDONED, EXPIRED (finali: ultimi tre). Transizioni realmente implementate: creazione → IN_PROGRESS; scadenza su read/sweep IN_PROGRESS → EXPIRED (`t = deadline` già scaduto, A-03); abandon IN_PROGRESS → ABANDONED (solo explorer, 0 XP, prima controlla scadenza → AttemptExpiredError). **IN_REVIEW e SUCCEEDED non hanno nessuna transizione**: nessun flusso di submit prove/completamento. Progressi obiettivo PENDING/SUBMITTED/COMPLETED/REJECTED definiti ma mai avanzati da codice.

### Regole di validazione
- Strutturali (dominio): geo point finiti in range; startsAt < endsAt strettamente; objective title/description non vuoti, order intero ≥1; EVIDENCE_REQUIRED ⇒ evidenceFormat obbligatorio, SELF_REPORTED ⇒ vietato.
- Completezza alla pubblicazione: title/presentation/category non vuoti; 1–10 objectives; SECRET_TIMED ⇒ duration intera 5–240 e approximateZone se location presente; ORDINARY ⇒ durationMinutes vietata.
- Zod (schemas): title ≤120, presentation ≤2000, category ≤60, notes ≤500, reason invalidazione ≤500, idempotency key ≤128.

### Approximate-zone e privacy
Zona calcolata solo per SECRET_TIMED con location: offset casuale bearing 0–2π, distanza 50–240 m (haversine su raggio medio 6.371 km), raggio zona fisso 300 m ⇒ il punto esatto è sempre dentro la zona ma mai al centro. La vista pubblica SECRET_TIMED espone solo `approximateZone` (niente location, nemmeno objectives: solo objectivesCount); ORDINARY espone location esatta e objectives completi; la participant view rivela tutto dopo l'accettazione. Riuso della zona tra update/publish se location invariata (`resolveApproximateZone`). Piccola incoerenza: haversine sferico a livello applicativo vs PostGIS ellissoidale nel DB.

### Outbox
La tabella esiste ma **nessun codice la scrive**: MissionsService/AttemptsService non producono eventi, nessun publisher/poller, nessuna transazione outbox+stato. L'infrastruttura èschema-only e in contraddizione con manifesto §3/ADR-15.

### Auth/JWT
`JwtAuth` estende `JwtBearerProvider` di `@nestjs/authentication`: verifica locale JWKS di identity, **solo ML-DSA-44**, iss+aud obbligatori, realm 'quest'; token accettato da header Authorization o cookie `sq_access` (header vince); claims validati con zod (sub, roles user/moderator/admin default [], exp opzionale). Il ruolo `moderator` è definito ma non usato da nessuna regola. Nota: il commento in app.module dice "global guard" ma non c'è un APP_GUARD auth esplicito — dipende dall'interno del pacchetto v0.1.8 (fragile, versione early).

### Endpoint reali esposti
`openapi.json` documenta **un solo endpoint**: `GET /api/quests/health` (@Public). Non esiste alcun controller per missioni o tentativi: MissionsService e AttemptsService sono inaccessibili via HTTP. Swagger solo in development. Throttler globale 100 req/60s, CSRF con trustedOrigins localhost, prefisso `api/quests`, errori RFC 9457 via ProblemDetailsFilter.

### Flusso logico di una missione
1) autore crea DRAFT (validazione strutturale, zona se SECRET_TIMED) → 2) update finché DRAFT o PUBLISHED senza tentativi → 3) publish (autore, completezza, zona retroattiva se manca) → 4) explorer accetta: idempotency key → missione PUBLISHED, non propria, dentro la finestra, duration presente se SECRET_TIMED → attempt IN_PROGRESS con deadline (SECRET_TIMED: acceptedAt+duration; ORDINARY: fine finestra o null) → vista participant con serverNow/remainingMs autoritativi dal server → 5) read con riconciliazione scadenza on-read → 6) abandon (0 XP) o sweep `expireOverdueAttempts` → EXPIRED (per un futuro job che emetterà `quest.attempt.finished`) → 7) withdraw autore / invalidate admin.

### Bug concreti e contraddizioni
1. **AttemptsService non è collegato**: nessun AttemptsModule, i port ATTEMPT_REPOSITORY/ACCEPT_IDEMPOTENCY_STORE non hanno implementazioni né binding; senza tabella attempts il servizio non potrebbe funzionare nemmeno se fosse registrato. Codice morto di produzione.
2. **Nessun controller HTTP** per missioni/tentativi: tutti gli UC citati (UC-03, UC-04.x, UC-05.4) irraggiungibili; l'openapi lo conferma.
3. **Outbox mai scritto** e **attemptsCount mai incrementato**: una PUBLISHED resta editabile all'infinito perché il conteggio non sale mai — contraddice la regola "niente modifiche dopo accettazione".
4. **Idempotenza non atomica**: findAttemptId → save senza transazione/unique constraint; retry concorrenti possono creare tentativi doppi (anche findByMissionAndExplorer è razzoloso).
5. **Errori di dominio → 500**: MissionError/AttemptError non sono HttpException e non c'è mapping, quindi ProblemDetailsFilter li renderizza come 500 generico — viola manifesto §6 (dovrebbero essere 404/403/409 problem+json).
6. **Contraddizione schema/dominio sul titolo**: zod richiede title min(1) anche in draft, mentre `createDraftMission` tollera '' e rimanda la completezza al publish; durationMinutes ORDINARY accettata dallo schema ma rifiutata solo al publish (validazione tardiva).
7. Prove/evidenze: ObjectiveKind/EvidenceFormat esistono ma nessun submit, nessuna transizione IN_REVIEW/SUCCEEDED, nessun XP awarded da SUCCEEDED — il loop "completamento missiona e ricompensa" è assente rispetto all'SRS.
8. Minori: exp opzionale nei claim JWT; `moderator` ruolo orfano; raggio zona 300 m vs offset max 240 m va bene ma la costante è duplicata tra dominio e schema zod; `toDomain` casta radiusMeters anche se null in DB (incoerenza dati non gestita).

- Il servizio è un excellent domain layer (ports & adapters, lifecycle puro, clock/ID iniettabili) ma **manca completamente il transport**: solo health esposto.
- Attempts è architettura senza persistenza né wiring: tabella, modulo e adapter da scrivere prima di qualsiasi test E2E.
- Outbox e attemptsCount sono promesse del manifesto non mantenute: eventi assenti e missioni PUBLISHED editabili per sempre.
- Errori di dominio non mappati su HTTP: ogni errore atteso 4xx diverrebbe 500 in produzione.
- Priorità: controller + AttemptsModule/persistenza, outbox nella stessa transazione dei cambi di stato, mapping errori → problem+json.

## Batch 4 — Servizio Quest (test e persistenza)

### Cosa coprono davvero i test
- Ottimi boundary test a ±1 ms: scadenza esatta `t = deadline` → EXPIRED, `deadline - 1ms` ancora IN_PROGRESS (`attempt.lifecycle.spec.ts:213-250`); availability window startsAt inclusivo / endsAt esclusivo per A-03 (`:169-209`).
- Idempotency RNF-07 coprita bene a livello applicativo: retry con stessa chiave non riavvia il timer e ricalcola `remainingMs` (`attempts.service.spec.ts:115-136`); chiave diversa → `AttemptAlreadyExistsError` mantenendo deadline originale (`:138-168`).
- Non-leakage dei segreti verificato in due punti indipendenti (service + schema) con `JSON.stringify(...).not.toContain` su titolo/descrizione/coordinate (`missions.service.spec.ts:71-72`, `mission.schemas.spec.ts:70-73`) — buona ridondanza.
- Coerenza XP verificata in due file: EASY=60/MEDIUM=120/HARD=200 (`mission.lifecycle.spec.ts:122-139` e `missions.service.spec.ts:65`).
- JWT solido: token forgiato/scaduto/iss-aud errati/senza sub/ruoli malformati → 401 con problem+json (`jwt-auth.provider.spec.ts:158-186`); rotazione JWKS con kid nuovo testata senza sleep reali (`:188-214`).
- Sweep `expireOverdueAttempts` e persistenza EXPIRED verificati anche sul repository in-memory (`attempts.service.spec.ts:272-296`).

### Casi limite mancanti
- **Nessun test d'integrazione per attempts/idempotency su Postgres**: esiste solo `mission-repository.int-spec.ts`. L'unicità DB-level della chiave idempotency (RNF-07) e la persistenza EXPIRED non sono verificate contro il database reale — è il gap più serio del batch.
- Outbox: `outbox.int-spec.ts:38-45` asserisce solo un sottoinsieme con `toMatchObject`; il round-trip di `payload` (JSONB) e `occurredAt` non è mai verificato, e manca un test del pattern di polling/consumo (lettura eventi pendenti in ordine).
- `attempts.service.spec.ts:298-305`: testa la chiave oltre MAX ma non l'accettazione esatta a `MAX_IDEMPOTENCY_KEY_LENGTH`.
- `id-generator.spec.ts:7-15`: unicità di 50 id sì, ma monotonicità/ordinamento temporale (il senso stesso di UUIDv7) no.
- JWT: manca il path "kid sconosciuto in JWKS" (distinto da chiave sbagliata) e il comportamento se il server JWKS è giù; nessuna prova di clock-skew tolerance su exp/nbf.
- Antimeridian testato solo verso est (`approximate-zone.spec.ts:35-47`); attraversamento ovest non coperto.
- Nessuna prova di concorrenza (doppio accept simultaneo con chiavi diverse) — limite noto degli in-memory, ma va dichiarato.

### Contraddizioni e fragilità
- **Contraddizione config/realtà**: `vitest.config.ts:3` dichiara "no network, no database", ma `jwt-auth.provider.spec.ts` è nella suite unit (`include: src/**/*.spec.ts`) e apre server HTTP reali su 127.0.0.1 (`:88-115`). Se la sandbox CI blocca i bind loopback, la suite unit fallisce; inoltre imposta `DATABASE_URL=localhost:5433` (`:99-104`) senza mai ripristinare l'env — se `AppModule` connette Prisma eagerly, la suite unit dipende di fatto da un DB.
- `mission.schemas.spec.ts:67` hard-codifica raggio 300 mentre `approximate-zone.spec.ts` usa la costante `APPROXIMATE_ZONE_RADIUS_METERS`: accoppiamento incostruente, il primo si rompe se cambia la costante.
- Assert condizionali `if (view.mode === 'SECRET_TIMED')` (`mission.schemas.spec.ts:66`, `:104`): se il mode fosse altro, i controlli saltano silenziosamente; meglio asserire il mode e poi accedere direttamente.
- `health.int-spec.ts:28`: `toEqual({ status: 'ok' })` esatto — fragile se l'endpoint aggiungerà campi (es. check DB).
- Il mock di `Date.now` (`jwt-auth.provider.spec.ts:193-195`) dipende dal cooldown interno a 30s del JwksClient e dall'uso di `Date.now`: accoppiamento implementativo fragile tra versioni della libreria.

### Integrazioni (Postgres/Testcontainers, outbox)
- Design complessivo sound: container condiviso via `project.provide('databaseUrl')` + `fileParallelism: false` (`vitest.config.integration.ts:8-9`), cleanup per-spec con disconnect (`mission-repository.int-spec.ts:68-73`, `outbox.int-spec.ts:17-23`), stop del container in caso di errore setup (`global-setup.ts:34-37`).
- Round-trip repository fedele: `findById` restituisce mission identica incluso approximateZone/window (`mission-repository.int-spec.ts:80-81`), cascade objectives verificata (`:143-154`), P2002 su eventId duplicato coperto (`outbox.int-spec.ts:48-65`).
- Hack `as unknown as ConfigService` (`mission-repository.int-spec.ts:16-18`, `outbox.int-spec.ts:8-10`): se il repository usasse altri metodi di config, rottura silenziosa.

### Affidabilità CI
- **Tag immagine mutabile**: `global-setup.ts:17-18` usa `postgis/postgis:17-3.5-alpine` senza digest pin → build non riproducibili; il pull a freddo su runner CI può superare `hookTimeout: 180_000`.
- `execFileSync('pnpm', ['exec','prisma','migrate','deploy'])` (`global-setup.ts:25`) presuppone pnpm nel PATH e cwd corretta; nessun retry per flake del daemon Docker (dolore CI classico).
- Timeout 60s/180s ragionevoli; serialità evita contese sul DB condiviso. Rischio flaky residuo: mock `Date.now` globale nel test JWT se il worker riusa lo stesso processo tra file.

**5 punti chiave:**
- Copertura unitaria del dominio eccellente (boundary ±1 ms, idempotency, non-leakage doppio); i veri gap sono a livello DB: nessun int-test per attempts/idempotency e payload outbox mai verificato.
- `vitest.config.ts` mente: la suite "no network" include test JWT con server HTTP reali e env mutato senza restore — da spostare in integration o isolare.
- Testcontainers usa tag mutabile e niente retry: riproducibilità e flakiness CI sono il rischio principale; pin del digest e health-check esplicito.
- Accoppiamenti fragili: mock `Date.now` legato al cooldown JwksClient, raggio 300 hard-coded in un solo file, assert condizionali che saltano controlli.
- Mancano prove di concorrenza (doppio accept), monotonicità UUIDv7 e path JWKS kid-sconosciuto/server-giù: tutti casi realistici in produzione.

## Batch 5 — Servizio Identity (codice)

### Modello utenti/ruoli e schema Prisma
- `schema.prisma`: `User` (id uuid, username/email unici, firstName/lastName opzionali, emailVerified, passwordHash nullable, role enum USER/MODERATOR/ADMIN, status ACTIVE/SUSPENDED/DISABLED). Tre migrazioni coerenti: init, email_tokens, personal_details.
- Tipo di dominio `Role = 'user'|'moderator'|'admin'` (minuscolo) mappato dall'enum DB con `toLowerCase()` in `toUser`; ogni utente ha un solo ruolo dentro l'array `roles`.
- **Contraddizione SRS/ADR-20**: non esiste alcun modello per i ruoli di prodotto *Esploratore/Autore*. Il seed crea utenti `author` e `explorer` ma entrambi con `Role.USER`: la distinzione è solo nel nome, il DB non la rappresenta. Ruoli reali = USER/MODERATOR/ADMIN, non conformi allo SRS.
- `Session.userId` volutamente senza FK (documentato: il contratto accetta qualsiasi id; cancellazione revoca prima). `RefreshToken.id` e `EmailToken.id` sono SHA-256 del token, mai il token stesso: buona pratica.

### Registrazione / login / refresh / logout
- `POST /register`: schema zod (username 3–64, email, password ≥12 con complessità), throttle 10/min; crea utente con ruolo USER e invia email di verifica (fallimento loggato, registrazione non fallisce). `CredentialsService.register` gestisce P2002 → 409.
- `POST /login`: throttle 5/min; `verify()` usa dummy-hash Argon2id per timing uniforme quando non c'è passwordHash, e re-hashing su `needsRehash`. Poi `tokenService.issue(userId, { method:'password', claims:{ roles } })`. Cookie `sq_access` (path `/api`, maxAge 10 min) e `sq_refresh` (path `/api/identity`, maxAge 30d), httpOnly, sameSite=strict, secure solo in produzione.
- **Bug/rischio**: il login NON controlla `emailVerified`: account non verificati possono autenticarsi pienamente.
- **Enumerazione utenti**: register distingue "Email already registered" vs "Username already taken"; PATCH /me rivela username esistenti (409). Il forgot invece è corretto (202 sempre).
- `POST /refresh` e `POST /logout` sono `@Public`; logout revoca il refresh token ignorando gli errori e cancella i cookie. L'access token resta valido fino a 10 min dopo il logout (JWT stateless, non revocabile) — da documentare come limite accettato o mitigare.
- Decoratori ridondanti su logout: `@Public()` + `@Can.Anyone()`.

### Reset password e verifica email
- `POST /password/forgot` (3/min, 202) e `/password/reset` (10/min); TTL reset 1h, verifica 24h. Handler `PasswordResetMailer.findUser` esclude utenti non ACTIVE; `markEmailVerified` è una scrittura condizionale (verifica solo se l'email è ancora quella attuale): buono.
- **Bug di sicurezza concreto**: `NoSessionStore` è un no-op e il reset password invoca `deleteUserSessions`. Risultato: dopo il reset, i refresh token/sessioni già emessi NON vengono revocati — una sessione rubata sopravvive fino a 30d/90d. La tabella `sessions` esiste ma è usata solo come "famiglia" dei refresh token.
- `PrismaEmailTokenStore.consumeEmailToken`: findFirst + deleteMany con check `count===1` — single-use corretto anche in concorrenza (non atomico ma sicuro).

### JWT / JWKS (chiavi, rotazione, TTL)
- Access token firmato **ML-DSA-44** (FIPS 204), chiave privata letta da `JWT_PRIVATE_KEY_FILE` all'avvio, kid/issuer/audience da env, **TTL '10m' — conforme ad ADR-20**. Refresh 30d, absoluteTtl 90d.
- JWKS in `/.well-known/jwks.json` (escluso dal prefisso `/api/identity`), chiave pubblica derivata dalla privata con `createPublicKey`, Cache-Control 300s: allineato al manifesto §3/§5.
- **Nessuna rotazione chiavi**: un solo kid statico, documento costruito una volta in constructor; ruotare richiede riavvio e invalida i token in volo (TTL 10 min limita il danno). Se l'ADR-20 prevede rotazione, è assente.
- `JwtAuth.authenticate` accetta il cookie `sq_access` come fallback Bearer: aggiunta oltre lo schema "Bearer header" — coerente con la strategia cookie/CSRF del servizio (sameSite=strict + `enableCsrfProtection` con trustedOrigins), ma va verificato che il CSRF guard copra `/refresh` e `/logout`.
- **Incoerenza commenti/codice**: `users.service` dice "il ruolo viaggia nei token, quindi revoca le sessioni"; invece `JwtAuth.validate()` rilegge l'utente dal DB a ogni richiesta (`findById`), quindi il cambio ruolo ha effetto immediato senza re-login. Il claim `roles` nel JWT è ridondante rispetto al DB (e costa una query per richiesta).

### Store sessioni/refresh token
- `PrismaRefreshTokenStore.saveRefreshToken`: upsert famiglia + insert token + pulizia globale dei sessioni scaduti in una transazione — write amplification a ogni login, accettabile ma da monitorare.
- `markRefreshTokenUsed` con `updateMany { usedAt: null }` e check count: rilevamento riuso (rotation/reuse detection) corretto.
- `revokeRefreshTokenFamily` upserta la sessione anche se non esiste (revoca prima del primo salvataggio): coerente con lo schema.
- `PrismaService`: `getOrThrow` seguito da un controllo ridondante su connectionString (dead code).

### Policy ruoli ed endpoint admin
- `UserPolicy.before()`: admin → true su tutto; `manage()` → false per non-admin; deleteSelf/updateSelf → utente autenticato. Il service duplica i controlli admin in codice (defense in depth, ok). Auto-lockout evitato: un admin non può cambiare il proprio ruolo/status.
- Endpoint reali sotto `/api/identity`: register, login, refresh, logout; password/forgot, password/reset; email/verify, email/verification; GET/PATCH/DELETE `me`; GET `admin/users`, DELETE `admin/users/:id`, POST `admin/users/:id/{role,suspend,reactivate}`; più `GET /health` e `/.well-known/jwks.json`.
- **Bug probabile**: `POST /email/verification` (resend) è `@Can.Anyone()` ma usa `@CurrentUser()`: se un non autenticato arriva all'handler, `user.emailVerified` lancia TypeError → 500. Da verificare la semantica di `Can.Anyone` nella libreria.
- Throttler globale 100/60s per IP con `TRUST_PROXY=false` di default: dietro un reverse proxy tutti gli utenti condividono il bucket del proxy → DoS sul login di tutto il mondo. Configurare TRUST_PROXY in produzione.

### Seed e altre note
- `seed.ts`: password demo hardcoded `Password123!`, `emailVerified: true` (bypassa il flusso reale), upsert che a ogni esecuzione resetta ruolo e status ad ACTIVE (riattiva account sospesi). Accettabile solo per demo, mai in produzione.
- `health.controller.ts` ha indentazione rotta (cosmetico); `openapi/generate.ts` usa preview mode senza DB/chiavi: ok; Swagger esposto solo in development: ok.

### Sintesi finale (5 punti)
1. **Sicurezza**: il reset password non revoca le sessioni (`NoSessionStore` no-op) — sessione rubata sopravvive al cambio password; è il bug più grave del batch.
2. **Conformità SRS/ADR-20**: ruoli USER/MODERATOR/ADMIN non modellano Esploratore/Autore (il seed nomina solo gli utenti ma non li distingue); ML-DSA-44 e TTL 10 min invece sono conformi; manca la rotazione chiavi JWKS.
3. **Auth**: login senza verifica email, enumerazione utenti via register/PATCH me, access token valido post-logout, `Can.Anyone`+`CurrentUser` sul resend che può dare 500.
4. **Qualità**: commenti su ruoli-nei-token contradetti da `validate()` che rilegge il DB; dead code in PrismaService; throttler fragile dietro proxy senza TRUST_PROXY.
5. **Punti forti**: hash Argon2id con dummy-hash e rehash, token memorizzati come SHA-256, single-use dei token email, scrittura condizionale su markEmailVerified, problem+json RFC 9457 uniforme.

## Batch 6 — Servizio Identity (test)

### Copertura reale: unit + integration
- **Unit** (`vitest.config.ts`, solo `src/**/*.spec.ts`): separazione pulita, nessun DB/rete — a differenza del batch Quest. Boundary test a ±1 su username/password (`auth.schemas.spec.ts:16-27`), complessità password per classe (`:29-36`), strict/no-campi-extra ovunque.
- `credentials.service.spec.ts`: ottimi — hash verificato con `argon2.verify` reale e mai il plain (`:40-43`), P2002→409 anche su insert concorrente (`:49`), errori inattesi non mascherati (`:57-62`); dummy-hash per account inesistente testato a livello unit (`:84`) e SUSPENDED/DISABLED → null (`:85-86`).
- `users.service.spec.ts`: ordine revoca→cancellazione verificato con `invocationCallOrder` (`:40`), auto-lockout admin 409 senza side-effect (`:82-87`, `:105-109`), race P2002 su nickname (`:139-143`).
- **Integration** (`auth.int-spec.ts`, 641 righe): copertura end-to-end ampia e realistica — cookie HttpOnly/SameSite/Path (`:124-134`), claim ML-DSA-44 + limite 4 KiB Set-Cookie worst-case (`:136-153`), rotazione refresh con revoca della famiglia su riuso (`:172-178`), logout idempotente (`:188-190`), matrice autorizzazioni user/mod/admin (`:204-231`, `:337-354`), CSRF su origin (`:358-370`), rate-limit login 5/min e forgot 3/min (`:372-378`, `:560-566`), JWKS solo pubblica + firma verificata + payload forgiato rifiutato via `JwtVerifier` reale (`:385-436`), reset password completo con scadenza simulata via DB (`:606-617`) e invalidazione dei link precedenti (`:619-627`).
- Store contract (`email-token-store.int-spec.ts`, `refresh-token-store.int-spec.ts`): `authenticationStoreContract` con `concurrent: true` contro Postgres reale — la concorrenza read-then-write è verificata davvero. Bene.

### Percorsi auth non testati / lacune
1. **Login senza verifica email**: i test *codificano* il bug del Batch 5 — `registerAndLogin` (`auth.int-spec.ts:74-78`) fa login subito senza verificare; nessun test asserisce se un account non verificato DEVE poter loggarsi. Il comportamento sbagliato è diventato "specifica".
2. **Access token post-logout/reset**: nessun test invia un `sq_access` catturato prima del logout o del reset — il JWT stateless resta valido fino a 10 min (Batch 5). Il titolo "signs out every session" (`:570`) verifica solo il refresh token di UNA sessione; più sessioni concorrenti non sono testate.
3. **CSRF su `/refresh` e `/logout`**: il test CSRF copre solo `register` (`:358-366`); le rotte state-changing @Public non sono verificate — esattamente il dubbio aperto del Batch 5.
4. **Enumerazione**: i test asseriscono 409 su email E username duplicati (`:103-108`) senza confrontare i messaggi (diversi → enumerabile); PATCH /me con nickname altrui rivela l'esistenza (`:249-255`). Nessun test di timing (forgot unknown vs known) né di uniformità delle risposte.
5. **Throttle di register e password/reset** non testati; nessun test con `TRUST_PROXY=true` + `X-Forwarded-For` (rischio DoS collettivo del Batch 5).

### Sicurezza: cosa i test NON provano
- Nessun assert che i token in DB siano memorizzati hashati (SHA-256, Batch 5): i contract-test potrebbero passare anche con token in chiaro.
- Revoca/reset non è atomica: `revokeAll` e delete/update senza transazione — nessun test di fallimento intermedio (utente revocato ma non cancellato).

### Qualità dei test e fragilità
- **Accoppiamento agli internals del Throttler**: `auth.int-spec.ts:91-93` accede a `storage.storage`/`hitExpirations` con doppi cast — il clear per-test è fragile rispetto alla versione di `@nestjs/throttler`; i conteggi esatti `[401×5, 429]` (`:377`) e `[202×3, 429]` (`:565`) si rompono al primo cambio di config.
- **Env mutato a livello di modulo** (`auth.int-spec.ts:15-27`) prima degli import dinamici: funziona ma è order-dependent; le chiavi in `mkdtempSync` non vengono mai ripulite (leak minore).
- Cast `as never`/`as unknown as` ripetuti (`:166`, store int-spec `:11-14`): se le firme cambiano, la rottura è silenziosa.
- `user.policy.spec.ts:103` usa `Symbol.for('nestjs.authentication.state')`: dipendenza da un dettaglio implementativo della libreria v0.1.x.

### Setup Testcontainers / flakiness CI
- `global-setup.ts:22`: tag `postgres:17-alpine` **mutabile, senza digest pin** (stesso difetto del Batch 4); override `TEST_POSTGRES_IMAGE` bene.
- **Leak del container su errore migrazioni**: se `execFileSync('pnpm', ...)` (`global-setup.ts:26`) fallisce, la teardown non viene registrata e il container resta attivo — serve try/catch con stop immediato.
- Positivi: `fileParallelism: false`, timeout 60s/180s sensati, `project.provide('databaseUrl')` + `inject()` pulito, dati unici per test (niente reset distruttivo).

### Contraddizioni test vs codice/SRS
- Titolo "signs out every session" (`:570`) vs `NoSessionStore` no-op del Batch 5: il test passa ma verifica meno di quanto dichiara.
- Ruoli nei test solo user/moderator/admin: coerenti col codice, incoerenti con SRS (Esploratore/Autore) — già segnalato al Batch 1/5, qui i test consolidano la divergenza.

**5 punti chiave:**
- Copertura complessiva eccellente e onesta: boundary unit, rotazione refresh con family-revocation, JWKS/forgery reali, contract store in concorrenza su Postgres.
- Il rischio maggiore è "test che codificano bug": login senza verifica email e revoca sessioni overstata nei titoli — i test legittimano comportamenti da fixare (Batch 5).
- Lacune mirate: access token post-logout/reset, CSRF su /refresh e /logout, enumerazione via messaggi/timing, throttle di register/reset.
- Fragilità CI: internals del Throttler con cast, tag Postgres senza digest, container orfano se `migrate deploy` fallisce in global-setup.
- Manca la prova che i token in DB siano hashati e che revoca+cancellazione siano atomiche: due assert cheap ad alto valore di sicurezza.

## Batch 7 — Servizio Notifications

### Modello e schema (prisma/schema.prisma + migration)
- `Notification`: id UUIDv7 (ordinamento = tempo di creazione, quindi cursor di paginazione *e* `Last-Event-ID` SSE), `recipientId` senza FK cross-service (§0.3 rispettata), `payload` JSONB "solo rendering", `readAt` nullable. Indici corretti: PK + `(recipientId, id DESC)` per la lista newest-first, unique `(sourceEventId, recipientId)`.
- `InboxEvent`: PK su `eventId`, una riga per evento già consumato — inbox pattern classico. Migration coerente con lo schema (verificato colonna per colonna).
- Limite: nessuna TTL/pulizia di `notifications` e `inbox`: crescono all'infinito; l'inbox accumula anche eventi che non producono notifica alcuna.

### Consumo eventi e idempotenza (PrismaInbox)
- `processOnce(event, processedAt, handle)`: `createMany({skipDuplicates})` dentro la stessa transazione degli effetti → ridelivery = no-op; se `handle` fallisce la riga inbox non viene scritta (rollback) e l'evento è ritentabile. Coperto bene dai test (`inbox.int-spec.ts`, incluso il caso di 5 consegne concorrenti sullo stesso evento: in PG `ON CONFLICT DO NOTHING` attende la transazione concorrente, come dice il commento).
- **Bug/gap principale**: nel servizio NON esiste alcun consumer JetStream/NATS — `package.json` non ha dipendenze NATS e nessun modulo subscribe ad eventi. `processOnce` è chiamato solo dai test: in produzione le notifiche non vengono mai create da questo codice (o il consumer vive altrove, fuori dal batch). Il pattern c'è, l'integrazione no.
- Incoerenza: `processedAt` è un parametro invece di essere iniettato via `CLOCK` come fa `NotificationsService`; la stessa porta Clock non è usata qui.

### Hub e stream SSE (NotificationHub, NotificationStreamService)
- Hub = `Subject<Notification>` in-process, filtro per recipient; `publish` va chiamato dopo il commit (documentato). `onModuleDestroy` completa lo Subject → gli stream chiudono allo shutdown. Corretto.
- Stream: subscription al hub PRIMA del replay del gap (niente buchi tra query e live), eventi live durante il replay accodati in `pending` e flushati dopo, dedup via confronto lessicografico `n.id <= lastSent` (valido solo per UUIDv7 lowercase — fragile se un id arrivesca mai uppercase). Heartbeat `ping` ogni 25 s senza `id` (non sovrascrive il Last-Event-ID del browser: buona scelta). Fine stream a `exp` del token. Teardown pulisce subscription, interval e timeout: niente leak ovvio.
- **Rischio concreto (multi-istanza)**: l'hub copre solo lo stesso processo. Se il consumer salva su istanza A ma lo stream SSE è su B, B non riceve nulla in live — e il heartbeat tiene il stream vivo all'infinito, impedendo la riconnessione che innescherebbe il replay dal DB. Il commento del controller ammette "another instance" coperto da Last-Event-ID, ma quello funziona solo alla riconnessione: con heartbeat attivo non arriva mai. Serve fan-out tra istanze (JetStream) o polling di fallback.
- **Rischio memoria/concorrenza**: il replay (`listAfter` a pagine da 50) non verifica mai lo stato dello subscriber: se il client si disconnette durante un gap grande, le query DB continuano fino alla fine e `subscriber.next/error` vengono chiamati su uno stream chiuso (rxjs li ignora, ma è lavoro sprecato sotto carico). `pending` è un array non limitato: un utente con backlog enorme accumula in memoria. Nessun cap sul replay → tempo di riconnessione illimitato per backlot grande (in tensione con "notifica <2s").
- Throttler globale 100 req/60 s applicato anche a `/inbox/stream`: storm di riconnessioni (token scaduto → EventSource fallisce su 401, la SPA ritenta) può hitare il 429 senza alcuna eccezione per-route.

### JWT e isolamento per utente
- `JwtAuth` extends `JwtBearerProvider`: solo ML-DSA-44, `iss`/`aud` obbligatori, JWKS cachato con refetch su kid sconosciuto (doc del provider). Verify-only: nessun signer (identity emette). Fallback cookie `sq_access`, header vince; `readCookie` gestisce encoding malformato → 401 non 500. `validate` senza `sub` → null (401).
- Isolamento: ogni query del repository è scoped da `recipientId`; `markRead` su notifica altrui → 404 identico a inesistente (§5, no hint). View esclude `recipientId` e `sourceEventId`. Test integration verificano isolamento su lista, mark-read e stream. Solido.
- Account sospeso/eliminato mantiene accesso fino a exp (≤10 min): dichiarato accettabile in §5 — coerente col manifesto.

### Endpoint (NotificationsController)
- `GET /inbox` (limit 1–50 default 20, cursor UUID), `GET /inbox/stream` (header `Last-Event-ID` o query `?lastEventId`, header vince; id malformato ignorato silenziosamente — scelta documentata e testata), `GET /inbox/unread-count`, `POST /inbox/read-all` (200 + count), `POST /inbox/:id/read` (204, idempotente). Health pubblica. Errori RFC 9457 via filter globale; validazione StandardSchema con pipe condivisa main/test.
- **Contraddizione doc**: `openapi.ts` descrive il servizio come contenente "engagement (XP ledger, leaderboards, badges, statistics)" — nulla di tutto questo esiste qui: description copiata/stale da un altro servizio.

### Contraddizioni col MANIFESTO
- SSE + Last-Event-ID: implementato come da §3, ma la copertura multi-istanza promessa è di fatto rotta dal heartbeat (vedi sopra).
- Notifica <2 s: il path live in-process è sincrono post-commit (ok), ma il replay del gap è sequenziale e illimitato, e cross-istanza non arriva affatto finché lo stream non si riconnette.
- TTL token 10 min: rispettato — stream termina a `exp`, test integration con token emesso 9m59s fa prima verifica la chiusura.

### Lacune dei test
- Nessun test per `readCookie` (duplicati, cookie con prefisso simile) né per `JwtAuth.validate` (sub mancante).
- Nessuna asserzione integration sul `ping`: il heartbeat non è mai verificato end-to-end (solo unit con fake timers).
- Precedenza header vs query `lastEventId` ("header wins") dichiarata nel doc Swagger ma non testata.
- Nessun test di disconnessione client durante il replay, né di throttler su `/stream`.
- `NotificationHub` testato solo indirettamente; nessun test che `publish` prima del commit venga trattato (comportamento non definibile in-process).

### Sintesi (5 bullet)
- **Bug concreto**: manca il consumer eventi — `PrismaInbox` e `repository.add` esistono ma nulla le chiama in produzione (nessuna dipendenza NATS/JetStream nel package.json).
- **Design flaw multi-istanza**: hub in-process + heartbeat 25 s tengono vivo uno stream che non riceverà mai notifiche salvate su un'altra istanza; il replay da DB scatta solo alla riconnessione, che il heartbeat previene.
- **Risorse/concorrenza**: replay senza check del subscriber e senza cap (query sprecate post-disconnessione, `pending` illimitato); inbox/notifications senza TTL; `markRead` con doppio round-trip e piccola finestra TOCTOU su delete.
- **Man manifesto**: SSE conforme in app ma non in deployment multi-replica; "<2s" a rischio per gap grandi; TTL 10 min rispettato (stream bound da `exp`).
- **Test**: buona copertura repository/inbox/API, ma zero verifiche integration di ping, precedenza Last-Event-ID header/query, disconnessione durante replay e throttling dello stream.

## Batch 8 — Infra, CI e integrazione

### Coerenza porte / DATABASE_URL / JWT (positivo)

Le tre configurazioni sono allineate: identity `PORT=3000`, quest `3001`, notifications `3002`; i `DATABASE_URL` usano `localhost:5433`, coerente con il mapping compose `127.0.0.1:5433:5432` e con l'init SQL (utenti/db per servizio, PostGIS in schema `extensions` con `search_path`). `JWT_ISSUER=sidequest-identity` / `JWT_AUDIENCE=sidequest-api` identici nei tre `.env.example`, e i `JWKS_URL` puntano a `http://localhost:3000/.well-known/jwks.json`. I commenti "Must match identity's JWT_ISSUER/AUDIENCE" sono corretti ma la coerenza è solo convenzionale: nessuna verifica automatica che quest/notifications accettino davvero gli stessi valori (nessun test di integrazione cross-servizio in CI).

### Patch pnpm vs drift delle versioni — PROBLEMA CONCRETO

`pnpm-workspace.yaml` patcha `@nestjs/authentication@0.1.8`, ma **identity dichiara `^0.1.3`** mentre quest/notifications dichiarano `^0.1.8`. Il caret risolve all'ultima 0.x disponibile: se il lockfile non pinna esattamente `0.1.8`, la patch (che aggiunge ML-DSA-44/65/87 a `jws.util.js`, `jwks.client.js` e alla interfaccia) **non viene applicata silenziosamente** e identity firma/verifica senza supporto post-quantum, contraddicendo ADR-20. Fix: pin esatto `"0.1.8"` (senza caret) in tutti e tre i package.json, o `pnpm.overrides`.
> **Verifica dell'orchestratore:** oggi il lockfile risolve `@nestjs/authentication@0.1.8` **con `patch_hash`** (righe 3802/3809 di `pnpm-lock.yaml`), quindi la patch è attualmente applicata. Il rischio è di drift futuro (una 0.1.9 non riceverebbe la patch), non un bypass già in corso.

### Chiavi RSA-2048 vs ML-DSA-44 (evidenza orchestratore)

`scripts/generate-keys.mjs` genera `ml-dsa-44`, ma le chiavi presenti sono RSA-2048. Con la patch, `algorithmFor(key)` deriverebbe RS256 dalla chiave RSA: il JWKS verrebbe pubblicato con un JWK non-AKP e la verifica ML-DSA di quest/notifications fallirebbe (o peggio, si verificherebbe con un alg diverso da quello richiesto da ADR-20). Le chiavi dev vanno rigenerate (`pnpm keys:generate`) dopo aver caricato Node ≥ 24.7 (supporto `ml-dsa-*` in `node:crypto`). Nota: `.env.example` non espone un `JWT_ALG`: l'algoritmo è implicito nel tipo di chiave — fragile ma coerente con la patch.

### NATS: esposto ma mai referenziato dagli env

Compose avvia JetStream su `localhost:4222` e `packages/messaging` usa `@nats-io/jetstream`, ma **nessuno dei tre `.env.example` ha una variabile tipo `NATS_URL`**. O i servizi non usano ancora messaging (allora perché quest/notifications dipendono dai contratti ma non da messaging — verificato: nessuno dei due dichiara `@sidequest/messaging`!), o manca la configurazione. In entrambi i casi c'è un buco: se il piano MANIFESTO §3 prevede eventi tra servizi, la pipeline NATS non è cablata da nessuna parte (né dipendenza, né env, né compose con gli app).

### SPA, gateway e Dockerfile mancanti

- `apps/web/` ha solo una directory `src/` vuota (0 file), ma è dichiarata in `pnpm-workspace.yaml` e i link email puntano a `http://localhost:5173/verify-email` e `/reset-password`: **flusso di verifica/reset rotto in dev** — non esiste la pagina che riceve il token.
- Nessun Dockerfile (verificato dall'orchestratore) e compose contiene solo l'infra: `start:prod` (`node dist/main`) esiste negli script ma non c'è nessuna immagine, né gateway/Caddy. Conseguenza su CORS/CSRF/TRUST_PROXY: `TRUST_PROXY=false` è corretto *solo* dietro porta locale; appena si introduce un proxy (necessario per una SPA servita da Caddy), tutti e tre i servizi dovranno flipparlo — nessun meccanismo lo documenta. `TRUSTED_ORIGINS` include comunque `5173`, cioè un'origine che non esiste.

### Pipeline turbo vs script reali

- `turbo.json` definisce `start:dev` (persistent) ma il root `package.json` non ha alcuno script che lo invochi: task orfano.
- Identity ha `"deploy": "nest deploy"` — comando inesistente nella CLI Nest e task `deploy` non definito in turbo.json: script morto da rimuovere.
- CI lancia `pnpm turbo run typecheck build test` + lint con `--deny-warnings`: i gate sono reali (il commento "già eseguiti nel job identity" è vero perché turbo gira su tutto il workspace). Ma **manca un gate di formattazione** (`format` esiste in turbo e negli script, mai eseguito in CI) e **mancano test E2E**, che la PR template richiede nella checklist ("Test unit/integrazione/E2E pertinenti").

### Drift CI vs infra locale

- `node-version`: il job identity usa `'^24.7.0'`, gli altri `'>=24.7.0 <25'` — due formati diversi per lo stesso requisito (e `^…` non è un selettori documentato di setup-node: da uniformare).
- Identity/notifications usano `postgres:17-alpine` in CI vs `postgis/postgis:17-3.5-alpine` in compose: accettabile (non usano PostGIS), ma il pin minore 3.5 è assente in CI.
- **Quest**: l'init locale fa `ALTER DATABASE quest SET search_path TO public, extensions`, ma il job CI crea solo `quest_schema_check` senza schema `extensions` né search_path: se una migrazione o un test assume `geography(Point,4326)` non prefissato, passa in dev e fallisce (o viceversa) in CI. Riplicare l'init SQL nel service container.
- Il job quest usa Testcontainers "PostGIS" per i test di integrazione: immagine da allineare a compose (stesso punto 3.5).

### Env e segreti ignorati da git — OK

Verificato con `git check-ignore`: `.env` e l'intera `keys/` (private + public) sono ignorati (`apps/services/identity/.gitignore:62`). Nessun PEM tracciato. I `.env.example` non contengono segreti reali (password dev ovvie, documentate come tali). Bene.

### Dependabot e branch policy — coerenti

Dependabot copre solo `github-actions` con pin SHA e target `development`: coerente con MANIFESTO §8 (aggiornamenti major deliberati dopo il 1/3/2027), ma proprio per questo il drift che ho segnalato (`@nestjs/authentication`, supertest `^7.0.0` vs `^7.3.2`, `@types/supertest ^7.0.0` vs `^7.2.1`) non verrà mai rilevato automaticamente: va sistemato a mano ora. `branch-policy.yml` (main solo da development, rifiuto merge su branch di lavoro) è coerente con ADR-19 e con la PR template; `permissions: {}` minimo corretto.

### Bullet finali

- **Fragilità**: pin esatto `@nestjs/authentication@0.1.8` in identity (`^0.1.3` oggi risolve a 0.1.8 patchata, ma un futuro bump 0.1.9 perderebbe la patch ML-DSA) + rigenerare le chiavi dev da RSA-2048 a ML-DSA-44 (ADR-20).
- **Buco funzionale**: NATS in compose ma senza `NATS_URL` negli env e senza dipendenza `@sidequest/messaging` nei servizi; la comunicazione eventi §3 non è cablata.
- **SPA assente**: link email verso `localhost:5173` inesistente (`apps/web` vuota) e nessun Dockerfile/gateway Caddy: il flusso verifica/reset e il deploy non sono avviabili.
- **CI da uniformare**: formato `node-version`, search_path/PostGIS di quest replicato in CI, gate `format` ed E2E aggiunti (la PR template li pretende).
- **Pulizia**: rimuovere `"deploy": "nest deploy"` e il task turbo orfano `start:dev`; allineare supertest/@types/supertest tra i tre servizi.

## Batch 9 — Flusso logico end-to-end

### Passo per passo (stato reale, con evidenza)

1. **Login identity** [IMPLEMENTATO] — `POST /api/identity/login` (`apps/services/identity/src/auth/auth.controller.ts:61-64`), verifica Argon2id + dummy-hash, throttle 5/min; cookie via `setAuthCookies` (:48-50). Bug noto: nessun controllo `emailVerified` (Batch 5).
2. **Cookie/JWT** [PARZIALE] — access TTL 10 min + refresh 30 d; cookie `sq_access` path `/api`, `sq_refresh` path `/api/identity`, httpOnly/sameSite=strict (`auth.controller.ts:36-50`); JWKS su `/.well-known/jwks.json`. Parziale: le chiavi dev sono RSA-2048, non ML-DSA-44 → con la patch l'alg deriverebbe RS256, violando ADR-20 (Batch 8).
3. **Chiamata a quest** [ASSENTE] — il lato verifica funziona: JwtBearerProvider con JWKS locale e fallback cookie `sq_access`, header vince (`apps/services/quest/src/auth/jwt-auth.provider.ts:48,53`). Ma non esiste endpoint da chiamare: l'openapi espone solo `GET /api/quests/health`.
4. **Accettazione missione** [ASSENTE via HTTP] — dominio/applicazione esiste ed è testato: `acceptMission` con idempotency key (`apps/services/quest/src/attempts/application/attempts.service.ts:56`, findAttemptId :66, save :107); ma nessun controller e nessun AttemptsModule → irraggiungibile.
5. **Persistenza attempt** [ASSENTE] — nessuna tabella/migrazione Attempt; port ATTEMPT_REPOSITORY/ACCEPT_IDEMPOTENCY_STORE non collegati; solo repository in-memory di test (`src/attempts/test/in-memory-attempt.repository.ts`). IN_REVIEW/SUCCEEDED senza transizioni: loop completamento assente.
6. **Outbox/evento** [ASSENTE] — modello e migrazione esistono (`apps/services/quest/prisma/schema.prisma:19`, `migrations/20261205090000_create_outbox_event`) ma zero writer in produzione: solo i test inseriscono righe direttamente (`test/outbox.int-spec.ts:26`). `attemptsCount` inizializzato a 0 (`mission.lifecycle.ts:85`), usato nel guard update (:106), mai incrementato → PUBLISHED editabile per sempre.
7. **Relay NATS** [ASSENTE] — `packages/messaging` è completo (outbox-relay, jetstream) ma quest/notifications non dichiarano `@sidequest/messaging`, nessun `NATS_URL` negli env; contracts vuoto (`packages/contracts/src/index.ts:2`). Nessun evento esce dal DB.
8. **Notifications/inbox** [PARZIALE] — `PrismaInbox.processOnce` implementato e registrato (`apps/services/notifications/src/inbox/prisma-inbox.ts:20`, `src/app.module.ts:39`) ma chiamato solo dai test; nessun consumer JetStream → in produzione le notifiche non vengono mai create.
9. **SSE** [IMPLEMENTATO in-process / PARZIALE globale] — `@Sse('stream')` con Last-Event-ID header/query (`notifications.controller.ts:65-93`); hub subscribe prima del replay, ping 25 s, chiusura a `exp` (`notification-stream.service.ts:11, :50, :55, :58-60, :65`). Multi-istanza rotto dal heartbeat (Batch 7) e in produzione nessuno pubblica sull'hub.

### Diagramma compatto

```
login(identity) ─OK─> cookie sq_access + JWT(10m) ─OK─> quest JwtAuth(JWKS) ─X─> controller missioni [ASSENTE]
                                                                        │
                                          acceptMission dominio [esiste, irraggiungibile via HTTP]
                                                                        ↓
   persistenza attempt [ASSENTE] → outbox [ASSENTE] → NATS [ASSENTE] → inbox [PARZIALE: solo test] → SSE hub [nessun publisher in prod]
```

## Batch 10 — Contraddizioni e bug prioritari

| Priorità | Cosa dicono i docs | Cosa fa il codice | Evidenza (file:riga) | Azione consigliata |
|---|---|---|---|---|
| P0 | MANIFESTO §2: quest espone missioni, tentativi, prove | Solo `GET /api/quests/health`; nessun controller missioni/tentativi | `quest/src/openapi/openapi.ts`, `src/health/health.controller.ts` (Batch 3) | Controller + OpenAPI prima della consegna backend 18/12 |
| P0 | SRS UC-04.x: accettazione e tentativi persistiti | Nessuna tabella/migrazione Attempt, AttemptsModule assente, port non collegati | `quest/prisma/schema.prisma` (nessun model); `attempts.service.ts:56` irraggiungibile | Migrazione + modulo + adapter Prisma + int-test su PG |
| P0 | MANIFESTO §3/ADR-15: outbox transazionale su ogni cambio stato | Modello presente ma zero writer in produzione; solo test inseriscono righe | `quest/prisma/schema.prisma:19`; `test/outbox.int-spec.ts:26` | Scrivere outbox nella stessa transazione dei cambi di stato + cablare il relay |
| P0 | ADR-20: access token ML-DSA-44 (FIPS 204) | Chiavi dev RSA-2048: JWKS non-AKP, verifica fallisce o degrada a RS256 | `scripts/generate-keys.mjs` vs `keys/` (Batch 8); `pnpm-workspace.yaml:12-13` | Rigenerare chiavi su Node ≥24.7 + test CI di firma/verifica reale |
| P1 | ADR-20: patch `@nestjs/authentication@0.1.8` con ML-DSA | identity dichiara `^0.1.3`: oggi il lockfile risolve a 0.1.8 patchata, ma il caret non garantisce la patch ai bump futuri | `identity/package.json:30`; `pnpm-lock.yaml:3802` (Batch 8) | Pin esatto `"0.1.8"` nei tre servizi + verifica lockfile (`pnpm why`) |
| P0 | SRS/manifesto: il reset password revoca le sessioni | `NoSessionStore` è un no-op: sessione rubata sopravvive fino a 30 d dopo il reset | identity auth (Batch 5); tabella `sessions` inutilizzata | Implementare lo store o revocare la famiglia refresh al reset |
| P1 | A-01/SRS: niente modifiche alla missione dopo accettazione | `attemptsCount` mai incrementato: PUBLISHED resta editabile all'infinito | `quest/src/missions/domain/mission.lifecycle.ts:85, :106`; nessun incremento in src | Incrementare nella transazione di acceptMission + vincolo di unicità |
| P1 | MANIFESTO §6: errori di dominio → problem+json 404/403/409 | MissionError/AttemptError non sono HttpException: il filter li rende 500 generici | `quest/src/common/problem-details.filter.ts`; `src/missions/domain/mission.errors.ts` (Batch 3) | Mapping nel filter o eccezioni che estendono HttpException |
| P1 | MANIFESTO §3: eventi NATS tra servizi | Nessuna dipendenza `@sidequest/messaging`, nessun `NATS_URL`, nessun subscriber | package.json dei tre servizi + `.env.example` (Batch 7/8) | Cablare consumer JetStream + env + test di integrazione cross-servizio |
| P1 | README messaging: i tipi evento stanno nel contract del producer | `packages/contracts` è vuoto (`export {}`): rischio schemi payload divergenti | `packages/contracts/src/index.ts:2` (Batch 2) | Definire gli eventi `quest.attempt.*` prima che i servizi divergano |
| P1 | SRS: verifica email prima dell'uso del servizio | Il login non controlla `emailVerified`; i test codificano il bug come spec | `identity/test/auth.int-spec.ts:74-78` (Batch 5/6) | Bloccare il login o politica esplicita + test che asserisce la scelta |
| P1 | Glossario SRS: Esploratore/Autore come ruoli | Enum solo USER/MODERATOR/ADMIN; seed author/explorer entrambi Role.USER | `identity/prisma/schema.prisma`; `srs.md:68-69` (Batch 5) | Decidere derivati vs persistiti e allineare SRS/codice/policy |
| P1 | RNF-07: accettazione idempotente anche a livello DB | findAttemptId→save senza transazione/unique constraint; nessun int-test PG | `quest/src/attempts/application/attempts.service.ts:66, :107` (Batch 3/4) | Indice unique sulla chiave + transazione + test d'integrazione |
| P2 | MANIFESTO §8: `compose up` avvia tutto; email linkano a :5173 | `apps/web/src` vuota, nessun Dockerfile/Caddy: flusso verifica/reset rotto in dev | `pnpm-workspace.yaml`; `infra/compose.yaml` (Batch 8) | SPA minima o rimozione dei link; dichiarare lo scope del gateway |
| P2 | MANIFESTO §7 + PR template: gate E2E smoke | ci.yml senza E2E, senza gate `format`, senza SonarQube | `.github/workflows/ci.yml` (Batch 1/8) | Aggiungere i job o aggiornare manifesto/template alla realtà |
| P2 | MANIFESTO §3: SSE con Last-Event-ID coperto anche multi-istanza | Hub in-process + ping 25 s: stream cross-istanza non riceve mai e il replay non scatta | `notifications/src/notifications/notification-stream.service.ts:11, :50, :55` (Batch 7) | Fan-out JetStream o polling di fallback; dichiarare replica singola |
| P2 | MANIFESTO §5: i ruoli viaggiano nei token | `validate()` rilegge il DB a ogni richiesta: claim ridondante e commento contraddetto | identity `src/auth/jwt-auth.provider.ts` (Batch 5) | Allineare doc al codice o eliminare la query per richiesta |

## Batch 11 — Perché "sembra contraddittorio" e domande aperte

### Causa radice (perché i docs e il codice non tornano)

Le contraddizioni non sono errori di design ma istantanee di un progetto in corso: MANIFESTO v1.2, SRS e ADR descrivono lo **stato target** (dichiarato definitivo/approvato), mentre il codice è a livelli di completamento diversi per servizio — identity è quasi completo con test forti; quest ha un domain layer eccellente ma zero transport e nessuna persistenza per gli attempt; notifications ha hub/inbox/SSE ma nessun consumer eventi. Il branch `feature/r02` avanza in modo incrementale, quindi ogni batch vede una fetta parziale: i docs promettono il sistema intero, il codice consegna un pezzo alla volta. I veri bug (NoSessionStore no-op, chiavi RSA) vanno distinti dai gap: i primi violano requisiti già esistenti, i secondi sono semplicemente non ancora implementati.

### Domande aperte (ordinate per importanza)

1. Gli endpoint missioni/tentativi di quest arriveranno entro la consegna backend del 18/12/2026? (oggi l'openapi espone solo `/health`)
2. Le chiavi dev sono RSA perché si usa Node <24.7? Esiste un test CI che prova firma/verifica ML-DSA reale?
3. Il `^0.1.3` di identity continuerà a risolvere a 0.1.8 patchata dopo il prossimo `pnpm update`? Verificabile con `pnpm why @nestjs/authentication` (oggi: sì, `patch_hash` presente).
4. Chi emette e chi consuma gli eventi `quest.attempt.*`? Il consumer è previsto in notifications o in quest?
5. Esploratore/Autore: ruoli derivati da partecipazione/proprietà o persistiti? Decisione necessaria prima delle policy.
6. `apps/web` è fuori scope volutamente, o i link email verso :5173 verranno fixati/rimossi?
7. `NoSessionStore` avrà un'implementazione reale (la tabella `sessions` esiste ma è inutilizzata)?
8. ADR-19/20 sono "proposti" o "approvati"? Chi firma l'approvazione §10 e quando?
9. Esiste una suite E2E (`tests/e2e`) e dove gira, se non in CI?
10. La consegna presume replica singola, o serve fan-out multi-istanza subito per gli SSE?

### Verdetto finale

SideQuest ha fondamenta solide: identity è quasi production-ready, il domain layer di quest è eccellente, messaging/SSE sono ben progettati e testati. Ma il flusso end-to-end è interrotto a metà — nessun endpoint missioni, nessuna persistenza attempt, outbox/NATS/inbox non cablati: oggi nessun caso d'uso si completa davvero. Priorità: controller + AttemptsModule, poi la pipeline eventi, poi chiavi/patch prima di qualsiasi demo.

<!-- FINE-DIARIO -->

Ne creerei **5 branch** complessive:

### R04 — 2 branch

1. **`feature/quest-attempts-api`**  
   Espone:
   - accettazione tentativo;
   - lettura tentativo;
   - abbandono;
   - errori HTTP;
   - controller, DTO Zod e test.

2. **`feature/quest-attempt-expiration`** — già PR #51  
   Completa:
   - sweep periodico;
   - transizione a `EXPIRED`;
   - evento outbox di scadenza;
   - test dello scheduler.

### R05 — 3 branch

3. **`feature/quest-objective-progress`**  
   Segnare gli obiettivi come completati e consultarne i progressi.

4. **`feature/quest-attempt-evidence`**  
   Allegare prove testuali o fotografiche, con validazione, storage e limiti.

5. **`feature/quest-evidence-verification`**  
   Verifica dell’autore, approvazione/rifiuto, motivazione, esito finale e assegna XP una sola volta.

Totale: **5 branch/PR**.

Le terrei separate perché R05 richiede almeno upload, verifica e determinazione dell’esito. Questa suddivisione rende più semplice review, rollback e test.
