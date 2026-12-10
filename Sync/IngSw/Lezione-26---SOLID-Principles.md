# Lezione 26 SOLID Principles

## Software smells

Lo sviluppo software non è un gioco di Jenga: i problemi di qualità hanno forme riconoscibili, i **software smells**:

- **Rigid system**: difficile da cambiare, perché tutto deve cambiare insieme (sintomo tipico: *shotgun surgery*).
- **Fragile system**: le modifiche rompono il sistema nei punti più insospettabili.
- **Immobile system**: non riutilizzabile.
- **Opaque system**: difficile da capire.
- **Needless complexity**: contiene complessità superflua.
- **Needless repetition**: contiene ripetizioni superflue.

## SOLID

> [!info] SOLID
> I **SOLID Design Principles** sono stati introdotti da Robert C. Martin tra il 2000 e il 2003 e riuniscono cinque principi di design: **Single Responsibility**, **Open/Closed**, **Liskov Substitution**, **Interface Segregation**, **Dependency Inversion**.

## Single Responsibility Principle

> [!def] Single Responsibility Principle
> **Una classe deve avere una sola responsabilità, cioè un solo motivo per cambiare**: una responsabilità è «a reason for change».

Le responsabilità di una classe sono assi di cambiamento: se ne ha due, sono accoppiate nel design e cambiano insieme; con più di una responsabilità la classe diventa fragile al variare dei requisiti. Il rimedio è spezzare la classe che accumula più responsabilità in classi specializzate (acquisizione dati, formattazione, stampa) che collaborano tra loro.

I benefici dell'SRP:

- **Reuse**: con classi a singola responsabilità è più probabile riusarne alcune.
- **Clarity**: le classi non fanno cose inattese, il codice è più pulito.
- **Naming**: con una sola responsabilità per classe scegliere un buon nome è facile.
- **Readability**: chiarezza, nomi e file brevi migliorano molto la leggibilità.

## Open/Closed Principle

> [!def] Open/Closed Principle
> **Le entità software (moduli, classi, funzioni…) devono essere aperte all'estensione ma chiuse alla modifica**: si estende il comportamento del sistema in risposta a un cambiamento richiesto, aggiungendo codice nuovo, senza modificare il codice esistente.

Una volta completata, l'implementazione di una classe va modificata solo per correggere errori; una funzionalità nuova o cambiata richiede la creazione di una classe diversa, tramite specializzazione e overriding, estendendo il comportamento senza toccare il codice esistente.

> [!def] Meccanismo dell'OCP
> **Astrazione e subtype polymorphism sono le chiavi dell'OCP**: basi astratte, implementazione di interfacce comuni, derivazione da interfacce o classi comuni.

I benefici dell'OCP: design più stabile (il codice funzionante esistente non cambia, i cambiamenti si fanno aggiungendo e non modificando), cambiamenti isolati senza cascade nel codice, codice potenzialmente più facile da testare e sostituire, design estendibile, codice potenzialmente riutilizzabile, maggiore astrazione.

## Liskov Substitution Principle

> [!def] Liskov Substitution Principle (LSP)
> **Le sottoclassi devono essere sostituibili con la loro classe base**: se un modulo usa una Base class, il riferimento alla Base può essere sostituito con una Derived class senza alterare la funzionalità del modulo.

Una derived class deve avere un comportamento specializzato: offre gli stessi servizi della superclasse, di cui almeno alcuni forniti in modo diverso; **il contratto della classe base deve essere onorato dalla classe derivata**.

Nell'OO l'ereditarietà è di solito descritta come relazione «is a» (un Developer è un SoftwareProfessional), ma è facile esagerare e finire in design sbagliati con ereditarietà cattiva: l'LSP è il modo di garantire che l'ereditarietà sia usata correttamente. Un errore classico è la **wrong implementation inheritance**: ereditare da una classe già implementata che fa «quasi» ciò che serve (es. derivare Stack da List aggiungendo Push, Pop, Top): questo uso dell'ereditarietà viola il contratto della base.

Se l'LSP non è rispettato, le gerarchie di classi diventano un caos: passare un'istanza di sottoclasse a metodi attesi con la base può produrre comportamenti strani, e i unit test delle classi base non avranno mai successo sulle sottoclassi. Se l'LSP è violato, anche l'Open/Closed Principle viene violato.

## Interface Segregation Principle

> [!def] Interface Segregation Principle (ISP)
> **I client non devono essere forzati a dipendere da interfacce che non usano** (R. C. Martin): molte interfacce specifiche per i client sono meglio di una sola interfaccia generale; le interfacce devono essere sottili, non *fat*.

Con un'interfaccia con 20 metodi, non tutti gli implementatori avranno valori sensati per tutti quei metodi. Le interfacce grandi e fat portano a coupling involontario e dipendenze accidentali tra classi; conviene spezzarle in interfacce più piccole che raggruppino metodi correlati. Lo scopo è far usare ai client interfacce il più piccole e coerenti possibile: in un design pessimo qualsiasi cambiamento di servizio introdotto da un client forza la ricompilazione del servizio e degli altri client; in un design buono i cambiamenti di un client colpiscono solo la sua interfaccia dedicata.

> [!error] Implementazioni forzate
> Forzare una classe a dare il corpo di un metodo dell'interfaccia che non le serve, con metodo vuoto o che lancia eccezione, significa violare l'Interface Segregation Principle: ad esempio un'interfaccia `Vehicle` con `openDoors()` costringe `MotorBike` a implementare un metodo senza senso per lui.

La rimessa in ordine è spezzare l'interfaccia grande in interfacce più piccole che raggruppino metodi correlati: così ogni classe implementa solo ciò che le serve. I benefici: la **cohesion** aumenta (i client chiedono interfacce coerenti), il design è più stabile (cambiamenti isolati, non a cascata), e l'ISP supporta il Liskov Substitution Principle.

## Dependency Inversion Principle

> [!def] Dependency Inversion Principle (DIP)
> **I moduli di alto livello non devono dipendere da moduli di basso livello: entrambi devono dipendere da astrazioni.** Le astrazioni non devono dipendere dai dettagli; è il dettaglio a dipendere dall'astrazione.

La dipendenza da componenti di basso livello limita le opportunità di riuso dei componenti di alto livello; lo scopo del DIP è di disaccoppiare i componenti high-level da quelli low-level, così che il riuso con diverse implementazioni low-level diventi possibile. Le classi high-level contengono la business logic, le low-level i dettagli dell'implementazione corrente; alle istanze si accede tramite interfacce o classi astratte, per evitare l'inversione che dipende dalle classi concrete.

I benefici del DIP: abilita il *design by contract*, la modifica è più facile da gestire, il codice è più facile da sostituire, il design è estendibile, il codice è potenzialmente più facile da testare.