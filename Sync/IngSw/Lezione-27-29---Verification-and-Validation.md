# Lezione 27-29 Verification and Validation

## Software Development Life Cycle

Il ciclo di vita del software comprende Requirements Engineering, System Design, Software and UI Design, Implementation, Testing e Operation and Maintenance.

- **Requirements Engineering**: requisiti raccolti con interviste con gli stakeholder, personas, stories e scenarios, e specificati con use case, linguaggio naturale e modelli di dominio.
- **System Design**: i requisiti sono allocati a sottosistemi software, che a loro volta sono allocati a risorse hardware; si usano pattern architetturali.
- **Software and UI Design**: si definiscono gli oggetti necessari a realizzare ogni sottosistema, con design pattern, usability engineering e wireframing ad alta fedeltà.
- **Implementation**: ogni sottosistema è implementato con codice sorgente e altri caratteri, clean code, framework e ORM, con focus sulla qualità del software.
- **Testing**: si garantisce che il software soddisfi i clienti con code inspection, testing funzionale (unit, integration, system) e usability testing.
- **Operation and Maintenance**: il sistema è messo in uso; la manutenzione serve a correggere errori non scoperti nelle fasi precedenti e ad adattare il software ai cambiamenti di requisiti o ambiente.

## V&V: motivazione e fallimenti storici

Finito di scrivere il codice non si è finito lo sviluppo: gli errori possono accadere in ogni fase del ciclo di vita. Historical cases lo dimostrano a tutti i livelli:

- **Il primo bug della storia**: una falena entrò nel Pannello F, Relay #70 del computer Harvard Mark II nel 1945, creando un cortocircuito: il computer sbagliava addizioni e moltiplicazioni. La falena fu rimossa (de-bug) e incollata sul logbook con la scritta «first actual case of bug being found».
- **Errori di progettazione (NASA Mars Climate Orbiter)**: la sonda, costata 125 milioni di dollari, fu persa il 23 settembre 1999 entrando in orbita marziana. Gli analisti non specificarono il sistema di riferimento per i motori dello atterraggio: il team di controllo di volo usava il sistema metrico (kg), il fornitore quello imperiale (pounds); passando i parametri tra moduli non ci fu conversione e le direzioni di volo furono completamente errate.
- **Errori di coding (ESA Ariane 5)**: il vettore esplose nel volo inaugurale del 4 giugno 1996. Riutilizzava codice dell'Ariane 4, con una routine di conversione da floating point a 64 bit a intero a 16 bit; i motori più potenti dell'Ariane 5 generavano valori più grandi; il conseguente overflow della conversione portò al crash dei sistemi di navigazione primario e secondario, e quindi all'esplosione.
- **Errori di valutazione (NASA Spirit Rover)**: il robot cessò di comunicare con la Terra perché un errore frammentò il File System della Flash memory durante la scrittura sul Flash; isolando la causa, dopo 3 giorni il robot ripartì e funzionò correttamente per altri 6 anni.
- **Errori di metodologie di sviluppo (Boeing 737 MAX)**: versione con motori più grandi, che spostano il baricentro in fase di accelerazione; fu introdotto il software MCAS (Maneuvering Characteristics Augmentation System). Per risparmiare, l'MCAS non fu descritto nel manuale di volo (piloti senza training) e un suo eventuale errore fu classificato «hazardous» invece di «Catastrophic», senza ridondanza del sensore. Il 29/10/2018 (Lion Air 610) e il 10/03/2019 (Ethiopian 302) letture errate del sensore fecero perdere il controllo ai piloti; dopo oltre un anno di blocco, il 18 novembre 2020 l'aereo riottenne la certificazione con modifiche software.

## Verification & Validation

> [!quote] Sommerville
> V&V sono i checking processes che assicurano che il software conformi alla sua specifica (ad ogni fase dello sviluppo) e soddisfa le esigenze del customer del software.

> [!quote] Boehm '79
> Verification: «Have we built the product right?». Validation: «Have we built the right product?».

La fase di verifica e validazione (o convalida) accerta che il software rispetti i requisiti e che li rispetti nella maniera dovuta:

- **Verification**: il software rispetta le specifiche? È stato implementato tutto ciò che è descritto nel documento dei requisiti? Le funzionalità sono state implementate correttamente? Da sola non basta.
- **Validation**: il software rispetta ciò che voleva il cliente? I requisiti modellano ciò che il cliente voleva davvero? Dopo l'intero processo si può ottenere un software funzionante e senza errori ma inutile se non rispecchia quanto chiesto all'inizio.

La verifica può essere **statica**, se fatta senza eseguire il codice, o **dinamica**, se fatta tramite l'esecuzione del software.

## Software reliability

> [!def] Terminologia
- **Reliability**: misura di quanto un sistema fornisce i servizi attesi dagli utenti, espressa in termini di software failures.
- **Software failure**: evento di esecuzione in cui il software si comporta in modo inatteso o indesiderato.
- **Software fault (bug)**: porzione errata di un sistema software che può causare failure se eseguita in un certo stato o con certi input.

La distinzione fault/failure si esemplifica con la funzione `raddoppia(int x) { int y; y = x * x; return y; }`: per l'input `x = 3` l'output `y = 9` è una failure causata dal fault di riga 2 (usato `*` invece di `+`); per `x = 2` l'output è `y = 4` e non c'è failure.

Note sui rapporti tra i due concetti:

- Non tutti i fault generano failure.
- Una failure può essere generata da più fault.
- Un fault può generare diverse failure.
- Il termine **defect** (difetto) si usa quando non serve distinguere fault (causa) e failure (effetto).

## Qualità e processo

- **La qualità non può essere aggiunta dopo lo sviluppo**: nasce da un insieme di attività interdipendenti.
- **Analysis e testing sono cruciali ma ben lontani dall'essere sufficienti**; V&V non è una fase, ma uno stile di vita: le attività di test vanno dalle prime fasi dell'ingegneria dei requisiti fino alla consegna e all'evoluzione.
- La qualità dipende da ogni parte del processo software, ed è essenziale che il test e l'analisi siano integrati nel processo e non un ripensamento.

Lo standard **ISO 9126** definisce sei caratteristiche di qualità completamente gerarchiche: le caratteristiche sono divise in sotto-caratteristiche misurabili tramite metriche.

## Programming for reliability

Le tecniche per migliorare l'affidabilità del sistema si dividono in tre macro-categorie:

- **Maturity - Fault Avoidance**: il processo di sviluppo mira a non introdurre difetti, prevenendoli prima che il sistema sia realizzato; include metodologie di sviluppo, gestione delle configurazioni e verifica (modelli di processo adeguati, verifica formale, verifica statica).
- **Fault Detection**: tecniche per identificare stati di errore e trovare il difetto prima del rilascio (usate anche dopo il rilascio): testing (esperimenti controllati) e debugging (esperimenti non controllati).
- **Fault Tolerance**: tecniche che assumono che il sistema possa contenere bug e che i fallimenti siano gestiti con recovery al run-time, ad esempio con transazioni atomiche e modular redundancy (ridondanza).

## Test e casi di test

- Un programma è «stressato» da un **test case** (insieme di dati di input).
- Un **test** è formato da un insieme di test cases, la cui esecuzione è l'esecuzione del programma per tutti i casi.
- Un test ha successo se rileva uno o più malfunzionamenti del programma.

> [!def] Oracolo
> **L'entità che conosce il comportamento atteso per ogni caso di prova**, necessario per confrontarlo con quello osservato; senza oracolo non è possibile effettuare un test.

Tipi di oracolo:

- **Oracolo umano**: si basa sulle specifiche o sul giudizio.
- **Oracolo automatico**: generato da specifiche formali, o da un software identico sviluppato da altri, oppure da una versione precedente (test di regressione).

## I limiti del testing

- **Il testing esaustivo è impossibile**: un programma di media dimensione può avere migliaia di miliardi di cammini possibili (1014 cammini: a 1 test/millisecondo servono circa 3170 anni), e non è tutto.
- **Problemi indecidibili**: la verifica è tormentata da problemi indecidibili, cioè per i quali è dimostrabile che non esistono algoritmi che li risolvono (macchina di Turing, halting problem, equivalenza di funzioni): ad esempio stabilire se un programma termina per un input arbitrario è indecidibile.

Il livello di fiducia che V&V può certificare dipende dallo scopo: non significa assenza totale di difetti, ma che il software sia *abbastanza buono per l'uso a cui è destinato*, e proprio il tipo di uso determina il livello di fiducia richiesto (scopi e funzioni, attese degli utenti, time-to-market).

## Verifica statica

> [!def] Verifica statica
> **Software inspection**: analisi statica delle rappresentazioni del sistema per scoprire problemi, valutazione basata su forma, struttura, contenuto e documentazione, senza eseguire il codice.

- Non è testing!
- Le tecniche includono ispezione, tecniche tipo compilatore, esecuzione simbolica, e tool come metriche di size/complexity e analisi del flusso di dati.

### Review

Due tipi di review, entrambe ispezione manuale del codice sorgente:

- **Walkthrough**: lo sviluppatore presenta informalmente al team le API, il codice e la documentazione delle componenti.
- **Inspection**: come il walkthrough ma con presentazione formale; lo sviluppatore non può presentare gli artefatti, ci pensa il team di review, responsabile del controllo di interfacce e codice verso i requisiti e dell'efficienza degli algoritmi rispetto ai requisiti non funzionali; lo sviluppatore interviene solo per chiarimenti.

> [!def] Ispezione (Fagan, 1976)
> **Tecnica che trova fault in una componente rivedendo il codice sorgente in meeting formali**, condotta da un team di sviluppatori che include l'autore della componente, un moderatore e uno o più revisori.

L'ispezione è una tecnica completamente manuale, poco tecnologica ma efficace, estendibile ad altri artifact seguendo principi organizzativi analoghi.

### Vantaggi dell'ispezione rispetto al testing

- Durante un test un errore può nascondere altri errori: leggendo il codice sorgente ciò viene superato.
- Non servono driver e stub: l'ispezione si applica a codice definitivo in unità incomplete.
- Permette di valutare anche altri attributi del software (qualità, leggibilità, aderenza agli standard…).

### Ruoli e processo di ispezione

I ruoli nella ispezione di software:

- **Moderatore**: tipicamente proveniente da un altro progetto; presiede le sedute, sceglie i partecipanti, controlla il processo.
- **Lettori, addetti al test**: leggono il codice al gruppo e cercano difetti.
- **Autore**: partecipante passivo, risponde alle domande se richiesto.

Il processo di ispezione si articola in:

- **Pianificazione**: scelta di partecipanti e checklist, pianificazione dei meeting.
- **Fasi preliminari**: fornitura delle informazioni necessarie e assegnazione dei ruoli.
- **Preparazione**: lettura del documento e individuazione dei difetti.
- **Ispezione**: meeting di raccolta e discussione congiunta dei problemi trovati, con ricerca di ulteriori difetti.
- **Lavoro a valle**: l'autore modifica il documento per rimuovere i difetti.
- **Seguito** (possibile re-ispezione): controllo delle modifiche e aggiornamento delle checklist.

Nelle riunioni l'obiettivo è trovare il maggior numero possibile di difetti: massimo 2 riunioni al giorno di 2 ore ciascuna, circa 150 linee di codice sorgente all'ora. L'approccio è parafrasare il codice linea per linea ricostruendo l'obiettivo dal sorgente; si segue la checklist, si trovano e registrano difetti ma non si correggono, e il moderatore è responsabile di evitare anarchia.

### Checklist

Le checklist NASA (circa 2.5 pagine per codice C, 4 per FORTRAN) sono divise in: funzionalità, uso dei dati, controllo, connessioni, calcolo, manutenibilità, chiarezza. Esempi di domande: ogni modulo contiene una singola funzione? Il codice corrisponde al progetto dettagliato? I nomi di constant sono maiuscoli? Si usa il cast di tipo dei puntatori? Gli `INCLUDE` annidati sono evitati? Gli usi non standard sono isolati in sottoprogrammi ben documentati? I commenti bastano per capire il codice?

Le checklist per Java si occupano di:

- **Sintassi**: controlli ortografici, grammaticali e linguistici; commenti formattati per javadoc.
- **Struttura**: dati identificativi (titolo, data, versione, autore); librerie non standard usate e piattaforma Java richiesta.
- **Stile**: niente abbreviazioni indiscriminate, niente troppe ripetizioni, linguaggio comprensibile e leggibile; commento presente in ogni classe e ben visibile; variabili commentate alla dichiarazione; commenti né dispersivi né troppo densi nel codice.

I risultati sono tracciati in forme standard (Defect List Form e Inspection Defect Log), con per ogni difetto descrizione, tipo, location e severity.

### Perché l'ispezione funziona

- I metodi di ispezione individuano circa l'85% dei fault.
- L'evidenza dice che è cost-effective: processo formale e dettagliato con tracciamento dei risultati, checklist che rendono il processo auto-migliorante, aspetti sociali del processo (specialmente per gli autori).
- Considera l'intero spazio di ingresso e si applica anche a programmi incompleti.

Limiti: scala (è una tecnica inerentemente a livello di unità) e non è incrementale.

## Verifica dinamica

> [!def] Verifica dinamica
> **Software testing**: analisi e osservazione del comportamento del prodotto in esecuzione, fondata sull'esecuzione del software con scelta mirata dei dati di input.

Il testing è un approccio strutturato alla selezione di casi di test e dati associati; comporta strumentazione del codice (es. inserimento di probe), monitoraggio e la necessità di un oracolo.

Il **debugging**, in letteratura in modo non uniforme, riguarda l'individuazione e l'eliminazione dei difetti: implica formulare ipotesi osservando il comportamento del programma e verificarle per localizzare gli errori.

### Il ruolo del testing

Il testing consiste nel trovare le differenze tra il comportamento atteso (specificato dal modello del sistema/modulo/unità) e il comportamento osservato del sistema/modulo/unità implementato. L'obiettivo è massimizzare il numero di errori scoperti, così che gli sviluppatori possano correggerli: a differenza delle attività costruttive precedenti (analisi, design, implementazione), il testing tenta di «rompere» il sistema, per questo dovrebbe essere realizzato da persone non coinvolte nello sviluppo.

## I livelli di testing

Il testing avviene a vari livelli, ognuno confrontato con un modello diverso:

- **Unit testing**: trova differenze tra object design model e componente corrispondente.
- **Integration testing**: trova differenze tra system design model e un sottoinsieme integrato di sottosistemi.
- **Functional testing**: trova differenze tra use case model e sistema.
- **System testing**: trova differenze tra requisiti non funzionali e sistema.

Nel **modello a V** ogni attività di design corrisponde a un livello di test: Requirement Analysis → Acceptance Tests, System Specification → System Tests, Architecture Design → Integration Tests, Module Design → Unit Tests, fino a Software Implementation.

```mermaid
graph TB
  RA[Requirement Analysis] --- AT[Acceptance Tests]
  SS[System Specification] --- ST[System Tests]
  AD[Architecture Design] --- IT[Integration Tests]
  MD[Module Design] --- UT[Unit Tests]
  RA --> SS --> AD --> MD --> SI[Software Implementation]
  SI --> UT --> IT --> ST --> AT
```

I livelli successivi riguardano la validazione: System Test (verifica tra global requirements e functioning system), **Acceptance Test** (test da parte del cliente, tra la comprensione dei requisiti del cliente e il verified system), Installation Test (sistema nell'ambiente d'uso), Usability Test (comprensione dell'utente).