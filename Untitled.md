Grazie per la persistenza. Lo schema è ben mappato, il salvataggio della missione e degli obiettivi in una sola transazione è corretto, e il cast `geography::geometry` per leggere le coordinate funziona. Ci sono però dei problemi che bloccano il merge.
$$
**Bloccanti**
$$
1. **L'app non si avvia (CI `quest` rossa).** Lo step `openapi:generate` fallisce in silenzio perché ha `logger: false`. Riattivando il logger in locale esce questo:
   ```
   UnknownDependenciesException: Nest can't resolve dependencies of the MissionsService
   (Symbol(MISSION_REPOSITORY), ?, Symbol(ID_GENERATOR), Symbol(ZONE_OFFSET_GENERATOR))
   ```
   `CLOCK` e `ID_GENERATOR` sono registrati in `AppModule` e quindi non sono visibili dentro `MissionsModule`. In più **`ZONE_OFFSET_GENERATOR` non ha nessuna implementazione registrata** in tutto il servizio. Proposta: un `CommonModule` `@Global()` che esporti `CLOCK` e `ID_GENERATOR`, più un provider concreto per l'offset della zona in `MissionsModule`, basato su `node:crypto` (`randomInt`) e non su `Math.random`, come avevo notato in #28. Aggiungete anche un test d'integrazione che avvii `AppModule` (esiste già `health.int-spec.ts`), così il problema si vede prima della CI.
2. **`findNearBy` espone la posizione esatta e le bozze.**
   - La query filtra e ordina per `location`, cioè le coordinate esatte, che restano segrete fino all'accettazione. Basta ripetere la ricerca con raggi diversi per triangolare il punto preciso. La ricerca per l'esplorazione deve usare `approximate_center` (o l'intersezione con la zona approssimata), mai `location`.
   - Non c'è filtro sullo stato: escono anche `DRAFT`, `WITHDRAWN` e `INVALIDATED`. RD-01 dice che le bozze sono visibili solo all'autore, e RD-08 che le missioni ritirate non compaiono nell'esplorazione. Serve almeno `status = 'PUBLISHED'`, più la finestra di disponibilità.
   - La firma `findNearBy(location, approximateZone)` mescola i due concetti. Suggerisco `findPublishedNear(center: GeoPoint, radiusMeters: number, { limit, cursor })`. Per §6 l'esplorazione è una lista che cresce, quindi va paginata a cursore e non con un `LIMIT 50` fisso.
   - Se la discovery non serve in questa PR, toglierei del tutto `findNearBy`: la PR si accorcia (ora è circa 630 righe contro le ~400 di §8) e la query arriva con il suo endpoint.
3. **Prettier**: `mission.repository.ts`, `prisma-mission.repository.ts`, `in-memory-mission.repository.ts` e `test/health.int-spec.ts` non sono formattati (`pnpm exec prettier --check src test`). In `mission.repository.ts` mancano anche gli `import type`.
4. **Test d'integrazione mai eseguiti** (lo dice la checklist). Una volta sistemato il punto 1, la CI li esegue con PostGIS: devono essere verdi prima del merge.
$$
**Da valutare (non bloccanti)**
$$
- **Concorrenza.** `upsert` è last-write-wins su tutta la riga, compreso `attempts_count`. Una modifica dell'autore in parallelo alla prima accettazione può riportare `attempts_count` a 0, e così si aggira A-01 (dopo il primo tentativo la missione non si modifica più). È il punto `version` / `expectedVersion` che avevo segnalato in #29: questa è la PR giusta per aggiungere una colonna `version` e fare `UPDATE … WHERE version = $expected`.
- **Vincoli DB.** `@@index([missionId, order])` → `@@unique`, così l'ordine degli obiettivi non si duplica (era la nota su `order` in #28). Valuterei anche dei `CHECK`: `xp > 0`, `duration_minutes BETWEEN 5 AND 240` quando `mode = 'SECRET_TIMED'`, e `approximate_center` e `approximate_radius_meters` entrambi null o entrambi valorizzati. La validazione Zod e quella del dominio restano la prima difesa, ma il DB non dovrebbe accettare stati impossibili.
- `delete()` su un id inesistente lancia P2025, che diventa un 500. Meglio `deleteMany` e restituire o ignorare il conteggio, oppure mappare l'errore su `MissionNotFoundError`.
- `findById` fa due query separate (riga Prisma e coordinate raw). Si possono unire in una sola `$queryRaw`, oppure leggere le coordinate dentro la stessa `$transaction`.
