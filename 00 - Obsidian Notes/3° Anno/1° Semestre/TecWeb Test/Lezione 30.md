# Lezione 30 Color, Typography and Gestalt

## Percezione visiva umana

Il cervello umano percepisce continuamente significato, anche quando non è intenzionale: per questo colori, tipografia e design vanno usati con cura, per comunicare il significato previsto e garantire una buona esperienza utente.

### Bastoncini e coni

La retina è coperta da due tipi di recettori sensibili alla luce.

- **Bastoncini (rods)**: circa 120 milioni; sensibili a un ampio spettro e a piccole quantità di luce; non discriminano i colori, ma l'intensità e i toni di grigio; deputati a visione notturna e movimento.
- **Coni (cones)**: circa 6 milioni; usati per percepire i colori.

La distribuzione dei recettori condiziona la percezione.

- Il **centro della retina** contiene la maggior parte dei coni e garantisce alta acuità per gli oggetti messi a fuoco al centro.
- Il **bordo della retina** è dominato dai bastoncini e consente di rilevare il movimento di minacce nella visione periferica.

Per i progettisti questo significa che gli utenti si concentrano pienamente su una sola parte dell'interfaccia alla volta, mentre un movimento periferico distrae facilmente.

### Coni e percezione del colore

- **Tipi di coni**: ne esistono tre, con fotopigmenti specializzati per il blu, il verde e il rosso; ogni tipo è sensibile a una banda diversa dello spettro.
- **Percezione continua**: il rapporto di stimolazione neurale dei tre tipi di coni produce una percezione continua dei colori.

I coni non sono distribuiti in modo uniforme al centro della retina.

- Prevale la sensibilità per il rosso, con pochissimi coni per il blu: sensibilità limitata alle lunghezze d'onda corte e alta a quelle lunghe.
- La scarsità di coni blu al centro rende **più difficile mettere a fuoco piccoli oggetti blu**.
- Con l'età il cristallino assorbe più lunghezze d'onda corte, riducendo ulteriormente la sensibilità al blu.

### Rilevamento delle forme e messa a fuoco

- **Forme**: sono rilevate individuando i bordi, che si trovano attraverso differenze di luminosità e di colore.
- **Bordi blu**: risultano più difficili da rilevare.
- **Fatica**: lunghezze d'onda diverse si focalizzano a distanze diverse dietro il cristallino, quindi il continuo riadattamento della messa a fuoco causa affaticamento.
- **Colori saturi**: i colori puri richiedono più messa a fuoco di quelli desaturati (pastello).

## Modelli di colore

> [!def] Modello di colore
> Un modello di colore è un modello matematico astratto che descrive come i colori possono essere rappresentati da tuple di numeri. Due schemi molto diffusi sono CMYK e RGB.

> [!colonne]
> **Modello CMYK**
> - **CMYK** è un modello **sottrattivo** basato su Cyan, Magenta, Yellow e Key (nero).
> - È usato in generale per il materiale stampato: impiega pigmenti di inchiostro e i colori derivano dalla luce riflessa.
>
> ---
>
> **Modello RGB**
> - **RGB** è un modello **additivo** basato su Red, Green e Blu.
> - È progettato per i display dei computer: usa la luce e i colori derivano dalla luce emessa.

Un display non può produrre canali di colore diversi nella stessa posizione: la griglia di pixel è divisa in regioni monocromatiche (**subpixel**) che contribuiscono al colore visualizzato quando sono osservate a distanza.

### Rappresentazione HSL

**HSL** (Hue, Saturation, Lightness) è una delle rappresentazioni più comuni dei colori nel modello RGB ed è un modello a coordinate cilindriche: fissare i tre valori identifica un punto nello spazio cilindrico.

- **Hue**: la lunghezza d'onda dominante del colore; in HSL è un valore da 0 a 360, con 0 (e 360) rosso, 60 giallo, 120 verde, 180 ciano, 240 blu e 300 magenta.
- **Saturation**: indica quanto il colore è «forte»; è tipicamente una percentuale da 0 a 100, dove 100% è colore puro e brillante, 80% è mescolato con il 20% di grigio e 0% produce solo grigio.
- **Lightness**: indica quanta luce contiene il colore; 0% è molto scuro (nero), 50% è intermedio e 100% è molto chiaro (bianco).

### Tinte, ombre e toni

- **Tint**: miscela di un colore con il bianco, che ne aumenta la lightness.
- **Shade**: miscela con il nero, che ne diminuisce la lightness.
- **Tone**: miscela con il grigio.

## Uso dei colori nella UI

Il colore è uno strumento potente per il progettista di interfacce.

- Può far **risaltare** alcuni elementi e può **trasmettere significato**, attenzione però alle differenze regionali.
- Un'interfaccia dovrebbe includere in generale **al massimo 6 colori** diversi: la regola è scegliere una palette ed essere coerenti.
- La regola pratica **60-30-10** suggerisce il 60% di colore primario, il 30% di colore secondario e il 10% di colore di accento per le parti che devono risaltare.

### Armonie cromatiche

Non tutti i colori si abbinano bene (ad esempio testo rosso su sfondo blu): le **armonie cromatiche** servono a costruire palette di colori che non si scontrano.

- **Monocromatica**: si sceglie un colore principale e si generano gli altri come tinte, toni o ombre di quella sola tonalità.
- **Analoga**: si scelgono colori adiacenti sulla ruota dei colori e si ottengono schemi a contrasto ridotto.
- **Complementare**: si scelgono colori opposti sulla ruota e si ottengono schemi a contrasto più alto.
- **Complementare divisa**: si sceglie un colore e lo si combina con quelli ai lati del suo complementare, attenuando il contrasto rispetto all'armonia complementare.
- **Triadica**: si scelgono tre colori equidistanti sulla ruota (a 120 gradi), attenuando il contrasto rispetto all'armonia complementare.

### Psicologia del colore

La mente umana può reagire in modo inconscio ai colori.

- **Nero**: associato a eleganza, potere e autorevolezza.
- **Blu**: percepito come autorevole, affidabile e degno di fiducia.
- **Rosso**: associato a passione, desiderio, amore, energia e pericolo.
- **Verde**: associato a natura, freschezza, serenità, salute e denaro.

Le ricerche che dimostrano l'effetto reale di un colore sulle emozioni sono poche, ed esistono differenze regionali: in Cina il colore associato al denaro è il rosso, negli Stati Uniti è il verde.

## Tipografia

### Caratteri con e senza grazie

- **Font serif**: presentano transizioni spesse/sottili nei tratti; esempi sono Times, Alegreya, Baskerville, Palatino e Libertine.
- **Font sans serif**: privi di serif ovunque, senza stress diagonale e senza transizioni spesse/sottili; esempi sono Aptos, Comic Sans, Gill Sans, Alegreya Sans e Futura.

### L'ipotesi del serif

Secondo l'**ipotesi del serif** i caratteri serif sarebbero più facili da leggere, e quindi preferibili per lunghi testi, perché le grazie offrono ancoraggi che guidano l'occhio del lettore; i sans serif ne sarebbero privi e inadatti ai lunghi testi. In pratica le differenze individuali tra lettori (alcuni leggono più in fretta di altri) annullano l'effetto della presenza o assenza delle grazie.

### Tipografia e UI

- La lettura è più che il riconoscimento di sequenze di lettere: la **tipografia trasmette messaggi aggiuntivi**, come «è pensato per essere facile da leggere», «è un messaggio giocoso» o «può essere percepito come codice sorgente».
- La **leggibilità** (readability) è un aspetto importante dell'usabilità: gli utenti devono leggere etichette e informazioni e la tipografia determina quanto ciò risulta facile.
- Alcuni caratteri sono più difficili da leggere per le persone con **dislessia**, ad esempio Papyrus, Chiller e ONYX.

### Word superiority effect

- A volte il lettore riconosce una **parola dalla sua forma** prima ancora di riconoscere le lettere che la compongono: in psicologia cognitiva è il **Word Superiority Effect**.
- Il testo latino in **minuscolo** si legge generalmente più in fretta del maiuscolo, perché le parole in maiuscolo hanno una forma meno distintiva: non usare il maiuscolo per lunghi testi.

### Combinazione di caratteri

- **Concordante**: si usa la stessa famiglia di caratteri, con variazioni di peso e corpo (es. Aptos grassetto 40pt con Aptos 24pt).
- **Conflittuale**: si combinano caratteri simili ma diversi, che competono tra loro (es. Alegreya Sans con Gill Sans).
- **Contrastante**: si combinano caratteri nettamente distinti (es. Libertine grassetto con Aptos).

## Psicologia della Gestalt

> [!def] Gestalt
> «Gestalt» è un termine tedesco che si traduce letteralmente «forma»: la psicologia della Gestalt studia come la mente umana elabora le informazioni visive e si riferisce all'idea di tutto unitario.

- In genere percepiamo qualcosa di diverso dalla mera somma dei singoli elementi: traiamo significato dalla somma di tutte le parti, non dagli elementi isolati.
- La mente tende a **completare gli oggetti incompleti** e a **vedere connessioni** tra elementi in base al loro aspetto o alla loro posizione relativa.
- Queste tendenze sono talvolta chiamate «leggi della percezione», ma non sono vere leggi: sono **principi o euristiche** importanti.
- Comprenderle permette di rendere le UI più intuitive, facendo sì che lavorino con l'elaborazione visiva del cervello e non contro di essa.

I principi della Gestalt utilizzabili nelle interfacce sono Similarity, Proximity, Connectedness e Common Region.

### Principio di similarità

- Gli elementi che **condividono un tratto visivo** sono percepiti come più correlati di quelli dissimili; i tratti possono essere forme, dimensioni, colori, font, movimento, orientamento.
- La **similarità di colore spesso prevale** sugli altri tratti visivi: aggiungendo il colore a un pattern, la percezione del raggruppamento può cambiare.
- Nelle UI serve a **raggruppare elementi correlati**, comunicare funzionalità comuni (es. colori coerenti per i link) ed enfatizzare le differenze.

### Principio di prossimità

- Gli elementi **spazialmente vicini** sono percepiti come raggruppati, anche quando le loro forme sono diverse.
- Il **whitespace** è uno strumento potente per far apparire gli elementi correlati o non correlati: la spaziatura tra gli elementi deve aiutare gli utenti a raggiungere i loro obiettivi, non disorientarli.
- Il principio è **particolarmente utile nei form**: etichette equidistanti da più campi rendono ambiguo il riferimento, mentre una spaziatura ben usata rende il form più intuitivo.
- Nei **form lunghi**, raggruppare i campi correlati aiuta gli utenti a dare senso alle informazioni da inserire; la spaziatura è un modo per farlo.
- **Etichette**: l'approccio più sicuro è posizionarle sopra il campo di input; per form più compatti si possono mettere a sinistra del campo.
- **Etichette a sinistra**: devono avere lunghezze simili tra loro e non trovarsi troppo lontane dal campo; quelle allineate a destra ostacolano la scannabilità.
- La prossimità può **ritorcersi contro**: raggruppare elementi non correlati li camuffa e li rende meno evidenti, perché l'utente giudica un elemento dal gruppo percepito a cui appartiene.

### Principio di connessità

- Gli elementi **connessi, o che condividono un bordo**, sono percepiti come correlati o come parte dello stesso gruppo.
- La connessità **prevale su prossimità e similarità**.
- **Esempio di ricerca**: la casella di ricerca connessa (che condivide il bordo) a richieste recenti e posizioni salvate suggerisce che le funzionalità sono correlate.
- **Esempio di form multi-step**: i passi connessi nell'indicatore comunicano che appartengono allo stesso processo più ampio.

### Principio di regione comune

- Gli elementi **entro un confine** sono percepiti come un gruppo e si assume che condividano caratteristiche o funzionalità comuni.

## Gerarchia visiva

> [!def] Gerarchia visiva
> La gerarchia visiva di un layout 2D è l'organizzazione degli elementi di design sullo schermo o sulla pagina tale che l'occhio sia guidato a consumare ogni elemento nell'ordine di importanza previsto.

Se una schermata piena di informazioni non dice da dove iniziare a guardare, probabilmente il layout manca di una chiara gerarchia visiva.

- La gerarchia si costruisce con quanto appreso su **colori, tipografia e principi della Gestalt**, guidando gli utenti a consumare i contenuti nell'ordine desiderato.
- Gli utenti occidentali scandiscono tipicamente una UI secondo un **F-pattern o uno Z-pattern**, che si può rinforzare.
- **Scala**: gli utenti prestano più attenzione alle cose grandi; gli elementi più importanti dovrebbero essere più grandi dei meno importanti, così vengono notati per primi.
- **Colore e contrasto**: permettono di far avanzare alcuni elementi e di farne rientrare altri.
- **Raggruppamento**: i raggruppamenti impliciti ed espliciti mostrano la struttura di un layout e dirigono l'attenzione verso le aree rilevanti.
- I principi di **prossimità, similarità e regione comune** aiutano a comunicare il raggruppamento.