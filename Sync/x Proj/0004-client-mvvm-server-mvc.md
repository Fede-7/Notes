# 0004 - Client in MVVM, server in MVC

- Stato: proposta (da confermare con il team)
- Data: 2026-11-20
- Decisori: team SideQuest

## Contesto

Il progetto ha un client React e un server NestJS. I due lati comunicano via HTTP e condividono `packages/contracts`.
Ogni framework ha un pattern naturale, e il team vuole regole chiare su dove va ogni codice.

## Decisione

**Server (NestJS): MVC per funzionalità**

- **Controller**: riceve la richiesta, valida l'input con gli schemi di `contracts`, chiama il service, restituisce la risposta. Non contiene logica di business.
- **Service**: contiene la logica della funzionalità.
- **Repository e model**: accesso al database e tipi interni. Non vengono esposti al client.
- Il codice trasversale sta in `common/`, mentre `infrastructure/` contiene gli adattatori verso l'esterno (Prisma, mail, sessioni).

**Client (React): MVVM**

- **View** (`view/`): componenti che mostrano dati e gestiscono l'interazione. Non chiamano le API direttamente.
- **ViewModel** (`viewmodel/`): hook che espongono stato e azioni alla View, usando `useQuery` e `useMutation`.
- **Model** (`model/`): chiamate HTTP e tipi, senza dipendenze da React.
- **`pages/`**: compone le view delle feature per ogni route, senza logica.

**Regole di dipendenza**

- Il client non importa mai codice del server, e viceversa.
- Il server non conosce i componenti React; il client non conosce Prisma.
- L'unico codice condiviso è `packages/contracts`.

## Alternative considerate

- **MVVM anche sul server**: aggiunge un layer intermedio che, senza interfaccia grafica, tende a duplicare il service.
- **MVC anche sul client**: in React non esiste un controller naturale; la separazione tra stato e rendering sarebbe meno chiara.
- **Architettura esagonale sul server**: utile con molte integrazioni, ma eccessiva per le funzionalità attuali. Si applica solo ai confini con l'esterno.

## Conseguenze

+ Ogni lato usa il pattern più naturale per il proprio framework.
+ I contratti condivisi evitano disallineamenti tra client e server.
+ I test del client possono simulare il server con MSW, validando le risposte con gli stessi schemi.
- Il team deve conoscere due pattern diversi.
- Serve disciplina nelle regole di dipendenza, o i confini si erodono nel tempo.
