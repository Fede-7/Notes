# Lezione 30-33 Test Case Definition: Black Box and White Box Testing

## I limiti del testing di una unità

Con strumenti di automated unit testing, la sfida principale è trovare il giusto compromesso sul numero di casi di test. È impossibile testare completamente un modulo non trivial: per limitazioni teoriche (il problema della fermata) e pratiche (tempi e costi proibitivi). Come ricorda Dijkstra, *«il Testing può solo dimostrare la presenza di bugs, non la loro assenza»*.

Non è possibile ottenere la complete coverage nemmeno per un singolo componente: per testare un compilatore Java servirebbero tutti i programmi validi, tutti i non validi, tutte le permutazioni di stringhe. Servono strategie più furbe per limitare il numero di casi di test.

Misura della qualità del testing: il **code coverage**, metrica che valuta quanta parte del codice è «coperta» (stressata) da una test suite. Esempi:

- **Line coverage**: quante righe di codice sono state eseguite dai test.
- **Function coverage**: proporzione di funzioni o metodi eseguiti dai test.
- **Branch coverage**: quante branch (punti in cui il programma sceglie, come `if` o cicli) sono stati testate.

## Input domain e strategie

> [!def] Input domain
> **L'insieme di tutti i possibili input di un programma.** Anche per programmi piccoli è così grande da essere praticamente infinito: testare significa scegliere insiemi finiti di valori da domini potenzialmente infiniti.

Le due macro-strategie di testing:

- **Black-box testing**: i casi di test sono definiti esclusivamente sui requisiti funzionali dell'unità da testare (la unit è una black box).
- **White-box testing**: i casi di test sono definiti su particolari aspetti della struttura interna del codice dell'unità (structural testing).

Il black-box testing è scalabile (usabile a tutti i livelli di testing) ma non può rilevare difetti dovuti a funzionalità extra rispetto alle specifiche.

## Definizione dei casi di test (ISP): i 5 passi

1. **Identify testable functions**: identificare le funzioni testabili; i metodi di una classe hanno spesso caratteristiche comuni, per i programmi si possono usare documenti di modellazione (UML), per i sistemi integrati anche dispositivi, OS, piattaforme, browser.
2. **Find all the parameters**: trovare tutti i parametri (e identificareporte di input per componenti e sistemi); importante essere completi.
3. **Partition the input domain**: partizionare il dominio di input in **characteristics**, ognuna divisa in **blocks**; è il passo di design più creativo.
4. **Apply a test criterion**: applicare un criterio di copertura per scegliere le combinazioni di blocchi (sceglierle tutte è di solito infeasible).
5. **Refine combinations of blocks into test inputs**: raffinare le combinazioni in test input concreti scegliendo valori appropriati da ogni blocco.

> [!def] Input Space Partitioning (ISP)
> **Strategia di testing che divide i parametri di input di una unità software in partizioni o classi di equivalenza**, da cui derivare i test case. I parametri definiscono lo scope del dominio di input: parametri di metodo, dati letti da file, variabili globali, input a livello utente.

### Equivalence partitioning

> [!def] Equivalence partitioning
> **Partizione del dominio di ingresso in classi di equivale**, assumendo che se un caso di test non rileva failure per un valore della classe, probabilmente non le rileva per ogni altro elemento della classe.

Non serve un test per ogni valore, ma solo per uno o alcuni rappresentanti; la validità dell'assunto dipende da una ragionevole progettazione della partizione. Una partizione di `D` in blocchi `b1…bQ` deve soddisfare due proprietà: i blocchi devono essere **pairwise disjoint** (`bi ∩ bj = ∅` per ogni i ≠ j) e **complete** (la Union dei blocchi copre `D`). Le classi possono distinguere test case validi da invalid, seguendo il modello dei valid vs. invalid test cases.

Regole per identificare le classi di equivalenza:

- **Enumerazione** (insieme discreto): una classe valida per ogni elemento dell'insieme, una non valida per valori fuori insieme, includendo i casi di valori specifici e booleani (es. i colori del semaforo: tre classi valide e due invalide, la stringa fuori insieme e `null`).
- **Intervallo di valori** (dominio ordinato): almeno una classe valida per i valori interni, una non valida sotto il minimo, una non valida sopra il massimo (es. il voto d'esame in `[0..30]`: classe valida ≥ 18 e ≤ 30, classe valida ≥ 0 e ≤ 17, classi invalide < 0 e > 30).

Due approcci per identificare le partizioni:

- **Signature-based**: deriva le characteristics direttamente dai singoli parametri, meccanicamente e quasi solo dalla sintassi; semplicemente automatizzabile, ma può produrre un IDM incompleto perché ignora le relazioni tra parametri e informazioni semantiche.
- **Functionality-based**: deriva le characteristics da una vista comportamentale dell'unità; richiede più design effort ma incorpora dominio e semantica, usa le relazioni tra parametri e può dare test migliori o meno test ugualmente efficaci; modella da requisiti, non dall'implementazione. Lo stesso parametro può comparire in più characteristics, ed è più difficile tradurre i valori in test case.

Per il metodo `CheckTriangle(int s1, int s2, int s3)` (che distingue triangoli validi scaleni, isosceli, equilateri e non validi): con l'approccio signature-based si caratterizza ogni lato rispetto a 0 (massimo 27 combinazioni di test, di cui solo alcune valide); con l'approccio functionality-based una sola characteristic «tipo di triangolo» con quattro classi (scaleno, equilatero, isoscele, non valido).

> [!info] IDM
> L'**Input Domain Model** (IDM) è il modello delle characteristics e delle loro classi di equivalenza costruito nello step 3.

### Euristiche di progettazione

Le classi di equivalenza vanno usate per identificare test che minimizzino il numero complessivo di test e siano significativi (asseribili). Euristiche di base:

- Si individuano test che coprano tutte le classi di equivalenza **valide**, con il vincolo che ciascun test copra il maggior numero possibile di classi valide ancora non coperte.
- Si individuano test che coprano tutte le classi di equivalenza **non valide**, con il vincolo che ciascun test copra **una e una sola** delle classi non valide.

Con più di un parametro si combinano le classi seguentendo criteri di copertura, con impatto diverso sul numero di test generati.

## Criteri di scelta delle combinazioni (Input Space Partitioning)

### All Combinations (ACoC, Strong Normal Equivalence Class Testing, N-SECT)

> [!def] All Combinations coverage (ACoC)
> **Devono essere usate tutte le combinazioni di blocchi di tutte le characteristics**: il numero di test è il prodotto cartesiano del numero di classi di equivalenza.

Per il metodo `triang` con tre characteristics di 5 blocchi: 5×5×5 = 125 test, quasi certamente più del necessario (solo 18 sono combinazioni valide con tutti i lati > 0).

### Weak Normal Equivalence Class Testing (N-WECT, Each Choice Coverage)

> [!def] Each Choice Coverage (ECC / N-WECT)
> **Per ogni classe di equivalenza esiste un test case che usa un valore di quella classe** (se possibile il valore nominale o medio della classe, per classi ordinate e limitate). Il numero di test è quello delle classi della partizione più grande.

È la minima copertura considerabile e non garantisce un livello adeguato di test nella maggior parte delle situazioni: non considera la correlazione tra parametri di input (single fault assumption).

### Weak Robust Equivalence Class Testing (R-WECT)

Estensione del N-WECT, dal nome controintuitivo (weak e robust insieme):

1. Per le classi valide, si usa un valore da ciascuna come nel N-WECT.
2. Per le classi non valide: un test con un valore della classe non valida, e tutti gli altri parametri validi.

Il numero di test è: (massimo numero di classi valide di un singolo parametro, come in N-WECT) + (numero di classi non valide su tutti i parametri).

### Pair-Wise Coverage (PWC)

> [!def] Pair-wise coverage
> **Un valore di ogni blocco di ogni characteristic deve essere combinato con un valore di ogni blocco delle altre characteristics**; il numero di test è almeno il prodotto delle due partizioni più grandi. Si basa sull'evidenza empirica che la maggior parte dei difetti è innescata dall'interazione di due parametri.

Per `triang` con partizioni da 3 classi: la SECT richiederebbe 27 test, la pair-wise coverage solo 9. Alcune interazioni a tre non sono rappresentate, ma lo sarebbero con la N-SECT.

### T-Wise Coverage (TWC)

Estensione naturale: invece di coppie, combinazioni di *t* valori. Il numero di test è almeno il prodotto delle *t* partizioni più grandi; con tutte le partizioni della stessa dimensione è `n^t`; se *t* è il numero di characteristics, si torna all'All Combinations.

> [!info] Riepilogo ISP
> L'Input Space Partitioning è abbastanza facile da applicare anche senza automazione, offre un modo comodo di aggiungere o togliere test, si applica a tutti i livelli (unit, class, integration, system) e si basa solo sullo spazio di input del programma, non sull'implementazione.

## Esempio: NextDate

`NextDate(month, day, year)` restituisce la data del giorno successivo tra il 1840 e il 2040: incrementa semplicemente il giorno se non è l'ultimo del mese; a fine mese imposta giorno 1 e incrementa il mese; a fine anno imposta giorno e mese a 1 e incrementa l'anno, tenendo conto del numero variabile di giorni del mese e dell'anno bisestile.

````text
M1 = {mese: 30 giorni}   M2 = {mese: 31 giorni}   M3 = {mese: Febbraio}
D1 = {giorno: 1<=g<=28}  D2 = {giorno = 29}       D3 = {giorno = 30}  D4 = {giorno = 31}
Y1 = {anno = 1900}       Y2 = {anno ≠ 1900 e anno mod 4 = 0}  Y3 = {anno mod 4 ≠ 0}
````

Con **WECT** bastano 4 test case (WE1: 6/14/1900 → 6/15/1900; WE2: 7/29/1912 → 7/30/1912; WE3: 2/30/1913 → error; WE4: 6/31/1900 → error). Con **SECT** (Strong Equivalence Class Testing, tutte le combinazioni delle classi di una per characteristic) servono 36 test case, che coprono esplicitamente le combinazioni problema come il 29 febbraio di un anno bisestile non appartenente al secolo XX o di un anno non bisestile.

## Boundary value testing

Le classi di equivalenza assumono comportamento simile per input della stessa classe, ma i test con WECT e SECT colpiscono tipicamente i valori medi di ogni classe. Tipici errori di programmazione capitano però frequentemente al limite tra classi diverse: il **boundary value testing** si focalizza su questo aspetto ed estende la tecnica precedente.

L'analisi dei valori limite si focalizza sui contorni dello spazio di input: studiate empiricamente, gli errori tendono ad essere vicini ai valori limite delle variabili di input.

**Idee di base**: per ogni classe di equivalenza della variabile verificare min, min+, nom (valore nominale), max-, max. La variabile di input spazia su questi cinque valori mentre tutte le altre si mantengono al loro valore nominale. Una funzione con n variabili richiede così **4n + 1** test case.

> [!warning] Limiti del boundary value testing
> Funziona bene con variabili che rappresentano quantità fisiche limitate, ma non considera la natura della funzione e il significato delle variabili: è una tecnica rudimentale che tende al test di robustezza.

### Robustness testing

Il **test di robustezza** estende il boundary value testing aggiungendo a ogni variabile i valori min- e max+ (appena fuori dal range): per n variabili richiede **6n + 1** test case.

### Worst Case Testing (WCT)

Il boundary value testing non prova mai più variabili contemporaneamente ai valori limite. Il **WCT** estende il boundary testing provando il prodotto cartesiano di `{min, min+, nom, max-, max}` per tutte le variabili di input, per l'insieme delle classi di equivalenza: **5ⁿ** test. Più profondo del boundary testing ma molto più costoso; buona strategia quando le variabili fisiche hanno numerose interazioni e quando le failure sono costose.

Il **Robust Worst Case Testing** combina entrambi gli approcci.

### Gerarchia dei criteri

Per n parametri di input:

- Boundary value testing: 4n + 1 test.
- Robustness testing: 6n + 1 test.
- Worst case (boundary): 5ⁿ test.
- Robust worst case: 7ⁿ test.

Boundary value è un subset di Robustness; worst case for boundary è un subset di worst case of robustness.

## Testing white box (structural)

> [!def] Testing strutturale
> **Strategia in cui definizione di casi di test e oracolo si basa su caratteristiche particolari della struttura interna dell'unità**: si selezionano test che esercitano tutte le strutture interne del codice, e in base a cosa si intende per «struttura» si hanno diverse strategie.

Non è scalabile (usato soprattutto a livello di unità o sottosistema) ed è attività complementare al testing black-box: non può rilevare difetti che dipendono dalla mancata implementazione di parti della specifica.

### Il Control Flow Graph

> [!def] Grafo del Flusso di Controllo (GFC)
> **Modello di rappresentazione di un programma P** come quadrupla `GFC(P) = (N, E, ni, nf)` dove (N, E) è un grafo diretto con archi etichettati, ni è il nodo iniziale, nf il nodo finale, e i nodi si dividono in istruzioni (Ns) e predicati (Np).

- Un nodo istruzione ha un solo successore immediato, con arco etichettato `uncond`.
- Un nodo predicato ha due successori immediati, con archi uscenti etichettati `true` e `false`.
- Un GFC è **ben formato** se esiste un cammino dal nodo iniziale verso ogni nodo e da ogni nodo verso il nodo finale; un **cammino totale** è un cammino da ni a nf.

Per i programmi strutturati il CFG si costruisce per composizione: sequenza, selezione, iterazione. Nodi in sequenza possono essere collassati in un solo nodo, purché si mantengano tutti i branch (punti di decisione); il nodo collassato è etichettato con i numeri dei nodi ridotti.

### Criteri di copertura strutturale

Le tecniche si fondano su criteri di copertura degli elementi della struttura: definire un insieme di test in modo che gli oggetti di una classe definita (istruzioni, archi del GFC, predicati…) siano attivati almeno una volta. La metrica è il **Test Effectiveness Ratio**:

$$TER = \# \text{ elementi coperti} / \# \text{ elementi totali}$$

Ciascun caso di test corrisponde all'esecuzione di un particolar cammino sul GFC di P: individuare i cammini che garantiscono il livello di copertura desiderato.

#### Copertura dei nodi (statement)

Un insieme di test case la cui esecuzione attraversa tutti i nodi del GFC, cioè esegue tutte le istruzioni di P:

$$TER = \frac{\text{n.ro di statement eseguiti}}{\text{n.ro di statement totale}}$$

Per la funzione `statement(x, y)` con `if (x != 0)`: basta il cammino 1, 2, 3, 4, 5 (con qualunque `x != 0`) per copertura del 100%, ma questo tipo di test **non garantisce di aver percorso tutte le strade (rami)** almeno una volta: la scelta va nel branch coverage.

#### Copertura delle decisioni (branch)

Un insieme di test case la cui esecuzione attraversa tutti i rami del GFC, cioè esegue tutte le decisioni di P:

$$TER = \frac{\text{n.ro di branch eseguiti}}{\text{n.ro di branch totali}}$$

La copertura delle decisioni **implica la copertura dei nodi**. I cammini hanno **path conditions** (condizioni sui valori di input che li attivano): ad esempio per `if (x == 0 || y > 0) … else …` i due cammini hanno conditions `x == 0 || y > 0` e `x != 0 && y <= 0`. Nemmeno il branch coverage scopre tutte le failure: per casi come la divisione per zero servono criteri più fini (condition coverage).

#### Copertura di decisioni e condizioni

- **Condition coverage**: per ogni decisione vengono considerate tutte le combinazioni di condizioni.
- **Modified condition/decision coverage (MC/DC)**: richiesto per applicazioni safety-critical (es. software avionico). Estende condition/decision richiedendo che **ogni condizione influenzi l'esito della decisione in modo indipendente**: per ogni condizione si considerano solo le combinazioni in cui essa determina il valore di verità della decisione. Riduce i casi di test; è usato nello standard DO-178B, accettato dalla FAA per certificare software avionico.

Per la decisione `A ∧ (B ∨ C)` le 8 combinazioni di valori hanno ciascuna una «corr. false case» che dice quale condizione determina l'esito; scegliendo una coppia per ogni condizione (A: (1,5) o (2,6) o (3,7); B: (2,4); C: (3,4)) bastano due insiemi minimi di test, come (2,3,4,6) o (2,3,4,7): **4 test invece di 8**.

#### Copertura dei cammini

Un insieme di test case la cui esecuzione attraversa **tutti i cammini** del GFC:

$$TER = \frac{\text{n.ro di cammini eseguiti}}{\text{n.ro di cammini totali}}$$

Problemi: il numero di cammini è infinito o comunque elevato, ed esistono **infeasible path** (cammini non realizzabili con nessun input). I cicli portano a cammini infiniti (nel GCD: `1, 2, 3, 4, 5, 6, 7, 5, 6, 7, …`).

Soluzioni, dato che i cammini elementari (senza circuiti) sono finiti:

- **Criterio di n-copertura dei cicli**: selezionare test che eseguono cammini con un numero di iterazioni di ogni ciclo non superiore ad n (ogni ciclo da 0 a n volte). Al crescere di n diventa molto costoso; caso pratico n = 2 (cicli eseguiti 0, 1 o 2 volte). Il criterio di 1-copertura dei cicli implica il criterio di branch coverage.
- **Metodo dei cammini linearmente indipendenti (McCabe)**.

 esempio di 2-copertura dei cicli per `gcd`: i cammini con 0, 1 e 2 iterazioni del ciclo includono gli eseguiti `while` una volta (cammino 1,2,3,4,5,6,7,5,9) e due volte (quattro cammini possibili a seconda dei rami presi in ciascuna iterazione).

## White-box vs Black-box

- **White-box testing**: un numero potenzialmente infinito di path da testare; testa *cosa è stato fatto*, non *cosa doveva essere fatto*; non può scoprire use case mancanti.
- **Black-box testing**: potenziale esplosione combinatoria di test case; non permette di scoprire use case estranei (feature extra).

Entrambi sono necessari: stanno agli estremi di un ipotetico *testing continuum*, e qualunque test case cade tra loro in base a numero di path logici possibili, natura dei dati di input, complessità di algoritmi e strutture dati.

## Livelli successivi: integration e system testing

Una volta testate le componenti in isolamento, si integrano in sottosistemi più grandi. L'**integration testing** mira a rilevare errori non rilevati durante lo unit testing, focalizzandosi su insiemi di componenti integrate: due o più componenti sono integrate e analizzate, e quando emergono bug nuove componenti si aggiungono per risolverli. Sviluppare stub e driver per un test di integrazione sistematico è time-consuming, e l'ordine di integrazione influenza lo sforzo richiesto.

L'ordine in cui i sottosistemi sono selezionati determina la **strategia di integration testing**:

- **Big bang integration** (non incrementale).
- **Bottom up integration**.
- **Top down integration**.

Tutte concepite originariamente per una decomposizione gerarchica del sistema, dove ogni componente appartiene a un layer della gerarchia ordinata per associazione «call».

## Functional testing

> [!def] Functional testing
> **Verifica che tutti i requisiti funzionali siano stati implementati, trattando il sistema come black box**: trova le differenze tra requisiti funzionali e funzionalità realmente offerte. I test case sono progettati dal documento dei requisiti e si focalizzano su richieste e funzioni chiave; i test case delle unit si possono riusare scegliendo quelli rilevanti per l'utente finale e con buona probabilità di rilevare fallimenti.

L'impatto dei requisiti sul testing del sistema: più i requisiti sono espliciti, più sono facili da testare; la qualità degli use case influenza il functional testing.

## System testing

Unit e integration testing si concentrano su componenti individuali e interfacce; il **system testing** assicura che il sistema completo sia conforme ai requisiti funzionali e non funzionali. Attività: Performance, Pilot, Acceptance, Installation testing.

- **Performance testing**: spingere il sistema oltre i suoi limiti, testandolo sovraccarico; identifica colli di bottiglia (primi candidati alla riprogettazione), prova ordini di esecuzione non usuali (es. invocare `receive()` prima di `send()`) e volumi di dati superiori alle ipotesi (1001 item invece di 1000). Strumento: jMeter.
- **Pilot testing**: primo test sul campo, senza linee guida o scenari. **Alpha test**: test pilota con utenti che esercitano il sistema nell'ambiente di sviluppo. **Beta test**: test di accettazione realizzato da un numero limitato di utenti nell'ambiente di utilizzo; paradigma ormai diffuso con la distribuzione via Internet (offrirlo a chiunque voglia testarlo).
- **Acceptance testing**: il cliente può valutare il sistema in tre modi: **benchmark test** (test case che rappresentano le condizioni tipiche operative), **competitor testing** (confronto con un sistema esistente o un prodotto concorrente) e **shadow testing** (sistema nuovo e legacy girano in parallelo e gli output sono confrontati). Se il cliente è soddisfatto il sistema è accettato, eventualmente con una lista di cambiamenti.
- **Installation testing**: dopo l'accettazione il sistema è installato nell'ambiente d'uso e deve soddisfare le richieste del cliente; in molti casi ripete i test case di function e performance testing nell'ambiente di utilizzo; quando il cliente è soddisfatto, il sistema è formalmente rilasciato.
- **Usability testing**: testa la comprensibilità del sistema da parte dell'utente, con rappresentanti dei potenziali utenti che «usano» le interfacce (o una loro simulazione) su look and feel, layout geometrico delle schermate, sequenza delle interazioni. Si basa su esperimenti controllati: gli sviluppatori selezionano obiettivi, i partecipanti eseguono task, e si raccolgono informazioni oggettive (time-to-complete, numero di errori) e soggettive (questionari di gradimento, think aloud).

## Gestione del testing

### I 4 passi del testing

1. Scegliere **cosa** testare (completezza dei requisiti, affidabilità del codice).
2. Decidere **come** testare (code inspection, black-box, white-box…).
3. Definire i **test case**: insieme di test e/o situazioni che stressano il componente o sistema.
4. Creare il **test oracle**, necessario per svolgere i test.

### Piano di testing

Il piano di testing è un documento con questi elementi:

1. **Introduzione**: descrizione degli obiettivi.
2. **Relazioni con altri documenti**: dove sono specificati requisiti funzionali e non funzionali, eventuale glossario.
3. **System overview**: dettagli sul sistema e sul livello di granularità da testare.
4. **Caratteristiche da testare/escludere**: elenco delle funzionalità che saranno testate e di quelle escluse.
5. **Criteri di pass/fail**: eventuali criteri di successo/fallimento (es. errore inferiore allo 0,0001%).
6. **Approcci**: le strategie di testing che saranno usate.
7. **Risorse**: requisiti hardware/software/ambientali per effettuare i test.
8. **Test cases**: il cuore del documento, l'elenco dei casi di test.
9. **Testing schedule**: scheduling temporale e di risorse per il testing.

> [!def] Test case
> **Insieme di input e di risultati attesi che stressano una componente con lo scopo di causare fallimenti e rilevare fault.** Ha 5 attributi:

**Name** (per distinguere dagli altri test case, con l'euristica di derivarlo dalla componente o dal requisito testato), **Location** (dove trovare il test: un path o un URL al programma e al suo input), **Input** (insieme di dati o comandi da inserire), **Oracle** (comportamento atteso, cioè la sequenza di output o comandi della corretta esecuzione), **Log** (correlazioni tra comportamento osservato e atteso per varie esecuzioni).

Ogni test nella sezione dei test case si documenta in forma tabellare con: TEST ID, TEST NAME, TEST DESCRIPTION, coppie INPUT / RISULTATO DESIDERATO / RISULTATO OTTENUTO, LOCATION (caratteristiche della configurazione di test) e NOTE.