# Lezione 32 Guidelines and Principles in HCI

## Linee guida e principi per le UI

> [!def] Linee guida e principi per la progettazione delle interfacce
> Raccomandazioni per la buona progettazione delle UI, valide per la maggior parte dei sistemi interattivi: derivano dall'esperienza e sono state raffinate nel corso di decenni.

- **Limiti**: non pretendono completezza o universalità e richiedono validazione e taratura per i domini di progetto specifici; restano però utili per studenti e professionisti.
- **Usi**: guidare la fase di progettazione e valutare una UI per individuare problemi di usabilità.
- **Sovrapposizione**: i diversi insiemi di linee guida si sovrappongono e condividono temi ricorrenti come prevenire gli errori e minimizzare il carico di memoria.
- **Insiemi noti**: regole d'oro di Shneiderman, euristiche di Nielsen-Molich, principi di Holcomb e Tharp, principi per il successful guessing di Polson e Lewis, domande di analisi di Carroll e Rosson.

### Le otto regole d'oro di Shneiderman

Le regole sono: **Strive for consistency**, **Seek universal usability**, **Offer informative feedback**, **Design dialogs to yield closure**, **Prevent errors**, **Permit easy reversal of actions**, **Keep users in control**, **Reduce short-term memory load**.

### Le dieci euristiche di usabilità di Nielsen e Molich

Le euristiche elencate sono: **Simple and natural dialogue**, **Speak the user's language**, **Minimize user memory load**, **Consistency**, **Feedback**, **Clearly marked exits**, **Shortcuts**, **Good error messages**, **Prevent errors**.

## Dialogo semplice e naturale

- L'interfaccia deve essere **più semplice possibile, ma non di più**.
- **Less is more**: ogni funzionalità o informazione aggiuntiva è una cosa in più da imparare, da fraintendere potenzialmente e in cui cercare quando si cerca ciò che serve.
- Gli **utenti principianti** possono restare sopraffatti da troppe informazioni (legge di Hick).
- L'interfaccia deve corrispondere al **compito dell'utente nel modo più naturale possibile**, tramite mappature e metafore: la versione digitale di un modulo è organizzata come quella cartacea, un'app bussola funziona come una bussola reale.

> [!warning] Meno è più, finché meno non diventa meno
> Anche la semplificazione eccessiva è dannosa: un unico controllo che esegue molte funzioni diverse costringe l'utente a sequenze di interazione complicate e difficili da ricordare.

## Parlare la lingua dell'utente

- Il dialogo deve essere espresso con **parole, frasi e concetti familiari all'utente**, non con termini orientati al sistema (human-centered design).
- Il dialogo dovrebbe essere nella **lingua madre dell'utente** (localizzazione) e riguarda anche gli elementi non verbali, come le icone.
- **Scelta delle parole**: per il pubblico generico si usano parole comprensibili a tutti, con il loro significato standard; per un gruppo di utenti con terminologia specializzata di dominio si usano i termini specializzati.
- Parlare la lingua dell'utente significa anche **osservare le interazioni dalla prospettiva dell'utente**.

## Minimizzare il carico di memoria

- La memoria dei computer ricorda le cose con precisione, la **memoria di lavoro umana** no: l'interfaccia deve sottrarre all'utente il peso della memoria il più possibile.
- **Riconoscere è meglio che richiamare** (recognition over recall).
- Quando si chiede un input, **descrivere il formato richiesto, fornire un esempio** e dichiarare esplicitamente gli intervalli degli input legali.
- Chiedere di reinserire a memoria un numero di conferma costringe l'utente a ricordarlo per intero: meglio fornire le informazioni necessarie al passaggio successivo.
- Per inserire il codice di due lettere di una provincia italiana, un **menu a tendina con nomi completi e codici** solleva l'utente dal dover ricordare i codici delle 110 province.

## Coerenza

Per essere utilizzabile, un sistema deve mostrare coerenza interna ed esterna.

- **Coerenza interna** (entro il prodotto o una famiglia di prodotti): situazioni simili richiedono sequenze di azioni coerenti, come eliminare un cliente ed eliminare un fornitore.
- **Coerenza interna delle informazioni**: la stessa informazione va presentata allo stesso modo e nella stessa posizione su tutte le schermate.
- **Coerenza esterna**: rispetto alle convenzioni consolidate.

## Feedback

Il sistema deve informare continuamente l'utente su cosa sta facendo e come sta interpretando il suo input.

- Il feedback va dato **non solo in caso di errore**: il feedback positivo è importante quanto quello negativo.
- Quando possibile, dare feedback **anche in caso di guasto del sistema**; il feedback peggiore è l'assenza di feedback.
- Il feedback **non deve essere troppo astratto e generico**: un avviso di sovrascrittura file dovrebbe indicare nome, dimensione e data dei file coinvolti.

### Persistenza del feedback

Tipi diversi di feedback possono richiedere livelli di persistenza diversi.

- Alcuni feedback valgono solo per la durata di un fenomeno o sono conferme di un'operazione: possono **sparire automaticamente** (es. messaggi toast).
- Altri, specialmente avvertimenti ed errori, richiedono un **riconoscimento esplicito** da parte dell'utente.
- Altri richiedono **alta persistenza** e diventano parte permanente dell'interfaccia.

### Feedback e tempi di risposta

| Tempo di risposta | Implicazioni per il feedback |
|---|---|
| Meno di 0,1 s | Le reazioni sono percepite come istantanee: serve solo mostrare il risultato o confermare l'esito |
| Meno di 1 s | Il flusso di pensiero resta ininterrotto: nessun feedback speciale, ma nessuna sensazione di reazione istantanea |
| 10 s | Limite per mantenere l'attenzione dell'utente concentrata |
| Oltre 10 s | Il feedback è cruciale: fornire una stima del completamento e aggiornare frequentemente l'indicatore di avanzamento |

### Labor Perception Bias

> [!def] Labor Perception Bias
> Le persone si fidano e apprezzano di più le cose quando percepiscono il lavoro sottostante.

- Tutti odiano attendere, ma per compiti con alte aspettative (es. operazioni su denaro, backup o migrazione di dati importanti, analisi e report) gli utenti diventano scettici se l'attesa è troppo breve.
- Inserire una **schermata di lavoro** subito dopo un'azione chiave può migliorare l'esperienza utente; a volte i designer aggiungono «inganni benevoli», come tempi di caricamento finti.

## Uscite chiare e annullamento delle azioni

- Gli utenti vogliono **sentirsi al controllo** dell'interazione e continueranno comunque a commettere errori: il sistema deve offrire una via d'uscita facile dalla maggior parte delle situazioni.
- Se il sistema non può completare l'azione entro **10 secondi**, l'utente dovrebbe poter interrompere l'operazione e annullare l'azione.
- Per le operazioni con **effetti collaterali**, le uscite si offrono con una funzionalità **Undo** che riporta il sistema allo stato precedente.

## Scorciatoie

- In generale, usare un'interfaccia dovrebbe richiedere la conoscenza di **poche regole**.
- Gli utenti esperti dovrebbero poter eseguire le azioni frequenti con **scorciatoie e acceleratori**.
- **Tasti funzione o di comando**: racchiudono un intero comando in una combinazione di tasti.
- **Doppio clic**: esegue l'azione più comune su un oggetto.
- **Altri acceleratori**: pulsanti dedicati dove le funzioni servono più spesso, riutilizzo della cronologia delle interazioni, valori predefiniti nei form.
- Le scorciatoie devono essere **imparabili e memorizzabili**: se l'utente deve consultare il riferimento ogni volta, non è una scorciatoia.

## Messaggi di errore

I messaggi di errore sono critici per l'usabilità.

- Rappresentano situazioni in cui l'utente è in difficoltà e potrebbe non riuscire a usare il sistema per raggiungere i suoi obiettivi.
- Sono **opportunità** per aiutare l'utente a capire meglio il sistema; gli utenti sono in generale più motivati a prestare attenzione al loro contenuto.

Secondo Shneiderman, i messaggi di errore dovrebbero seguire quattro regole.

1. Devono essere formulati in un **linguaggio chiaro**, evitando codici oscuri.
2. Devono essere **precisi**, non vaghi o generici.
3. Devono **aiutare costruttivamente** l'utente a risolvere il problema.
4. Devono essere **educati**, senza intimidire o incolpare l'utente.

- Bisogna evitare termini offensivi come «ILLEGAL USER ACTION», «JOB ABORTED», «PROCESS KILLED», «FATAL ISSUE».
- Conviene formulare il messaggio in modo da suggerire che il problema è colpa del sistema: in un certo senso lo è, perché una buona progettazione dell'interfaccia avrebbe potuto prevenire quell'errore.

### Più livelli di messaggio

- I messaggi di errore servono agli utenti ma anche al **personale tecnico**: gli utenti in genere non comprendono i dettagli tecnici (codici di errore specifici, stack trace), che invece servono al personale per il troubleshooting.
- Spesso conviene **separare le viste dei diversi livelli**: gli utenti non vengono intimiditi da messaggi strani e il personale tecnico accede alle informazioni diagnostiche.
- I dialoghi di errore possono includere **collegamenti a un sito di supporto**.

## Prevenire gli errori

- Meglio dei buoni messaggi di errore è **evitare gli errori**: non mettere gli utenti in situazioni prone all'errore.
- Esempi di situazioni rischiose: chiedere di digitare il nome di una città (errori di ortografia) oppure inserire un intervallo di date futuro in un formato specifico (formato sbagliato o data non futura).
- Progettare la UI per evitare o minimizzare questi errori non è buono solo per l'usabilità: significa anche meno lavoro per formalizzare i casi d'uso e meno codice per gestire gli errori.

### Tipi di errore secondo Norman

> [!def] Slip e mistake
> Per Don Norman esistono due categorie di errori: gli **slip**, quando l'utente intende eseguire un'azione ma ne esegue un'altra, e i **mistake**, quando l'utente forma un obiettivo inappropriato per il problema o compito corrente.

#### Slip

- Gli slip nascono quando l'utente forma obiettivi appropriati ma sbaglia l'**esecuzione**.
- Derivano tipicamente dal **comportamento automatico** e sono più frequenti nel comportamento esperto (quando si sta ancora imparando a usare un sistema l'attenzione è maggiore).
- Sono spesso **capture errors**: quando due sequenze di azioni hanno un prefisso comune e una è usata molto più spesso, l'utente segue inconsciamente la sequenza più frequente anche se voleva l'altra.
- Gli slip sono la ragione per cui l'**annullamento facile** delle azioni è in generale preferibile al solo dialogo di conferma.
- Per abitudine, infatti, l'utente può cliccare «continue»: nella maggior parte dei casi l'operazione era quella voluta.

#### Mistake

- I mistake sono **molto più critici**.
- Derivano spesso da un **modello mentale errato** del sistema da parte dell'utente.
- Sono più difficili da rilevare, e quindi più pericolosi: il gestore che elimina una categoria credendo che elimini anche gli articoli, spostati invece implicitamente in un'altra categoria, potrebbe accorgersene solo molto tempo dopo.

## Aiuto e documentazione

- L'obiettivo ideale è un sistema così facile da usare da **non richiedere aiuto o documentazione**, ma non è sempre raggiungibile.
- La maggior parte delle UI ha abbastanza funzioni da giustificare un manuale ed eventualmente un sistema di aiuto.
- Il manuale può servire agli utenti abituali per acquisire livelli di competenza superiori e aumentare la produttività.
- Un buon manuale e un buon sistema di aiuto **non riducono i requisiti di usabilità**: «è tutto spiegato nel manuale» non è una buona scusa per un design scadente.

> [!info] La verità fondamentale sui manuali utente
> Gli utenti non leggono i manuali.

- Preferiscono dedicare tempo ad attività che li fanno sentire produttivi e iniziano tipicamente a usare il sistema senza aver letto le istruzioni.
- **Corollario**: se gli utenti vogliono leggere il manuale, probabilmente sono in preda al panico e hanno bisogno di aiuto immediato.
- In questi casi i manuali online con consultazione orientata al compito e funzioni di ricerca personalizzate sono particolarmente utili.

## Usabilità universale

- Cercare l'usabilità per tutti, tenendo conto di **differenze tra utenti principianti ed esperti, fasce di età, disabilità, variazioni internazionali**.
- Progettare per tutti non significa ottenere un prodotto complessivamente meno efficace.
- Spesso **molte categorie di utenti** traggono beneficio dalle considerazioni di design fatte per una categoria specifica: è l'effetto **curb cut** (si pensi ai raccordi per sedie a rotelle sui marciapiedi).

## Dialoghi che producono chiusura

- Le sequenze di azioni dovrebbero essere organizzate in **gruppi con inizio, svolgimento e fine**.
- Un feedback informativo al completamento di un gruppo dà all'utente la **soddisfazione del compito compiuto**, un senso di sollievo e un'indicazione per prepararsi al gruppo di azioni successivo.
- Ad esempio, i siti e-commerce muovono i clienti attraverso una serie di passi chiari: aggiungere articoli al carrello, indicare metodo di pagamento e indirizzo di consegna, pagamento.