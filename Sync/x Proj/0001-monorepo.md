# 0001 - Monorepo con pnpm workspaces

- Stato: proposta (da confermare con il team)
- Data: 2026-11-20
- Decisori: team SideQuest

## Contesto

Il progetto comprende un backend (NestJS), un frontend (React) e un pacchetto di schemi condivisi.
Backend e frontend devono usare gli stessi contratti di input e output, senza disallinearsi.

## Decisione

Un unico repository Git gestito con **pnpm workspaces**, con questa struttura:

- `apps/identity-service`: backend NestJS
- `apps/web`: frontend React + Vite
- `packages/contracts`: schemi Zod e tipi condivisi (`@sidequest/contracts`)
- `infra/`, `docker/`, `docs/`: aggiunti quando servono

Regole di dipendenza:

- `packages/contracts` non dipende da nessuna app.
- `apps/web` e `apps/identity-service` dipendono da `contracts`, mai l'uno dall'altro.
- Il frontend comunica con il backend solo via HTTP.

## Alternative considerate

- **Repository separati per backend e frontend**: il pacchetto condiviso andrebbe pubblicato su un registry privato, con un ciclo di versioni in più da gestire.
- **Monorepo con Nx o Turborepo**: utili con molti pacchetti e build lente. Per ora sono strumenti in più da imparare, senza un vantaggio concreto. Si possono aggiungere in seguito.

## Conseguenze

+ Una modifica a un contratto è visibile e verificata in un'unica PR.
+ Un solo posto per le regole di lint, formattazione e TypeScript (`tsconfig.base.json`).
- Il repository cresce e i tempi di CI vanno gestiti con job separati per app.
- Serve disciplina nelle dipendenze tra workspace, altrimenti i confini si erodono.
