# Lezione 34 - Web Accessibility

## Definizione e benefici

> [!def] Web Accessibility
> La **Web Accessibility** (accessibilità web) indica che siti, strumenti e tecnologie web sono progettati e sviluppati perché le persone con disabilità possano usarli: chiunque deve poter percepire, capire, navigare, interagire e contribuire al Web.

L'accessibilità web copre tutte le disabilità che condizionano l'accesso al web: **uditiva**, **cognitiva**, **neurologica**, **fisica**, **del parlato** e **visiva**.

I benefici riguardano anche le persone senza disabilità:

- **Dispositivi con schermi piccoli**: cellulari, smart watch, smart TV e altri dispositivi con schermi diversi o modalità di input differenti.
- **Disabilità temporanee**: per esempio un braccio rotto o gli occhiali smarriti.
- **Limitazioni situazionali**: leggere uno schermo alla luce intensa del sole o lavorare in un ambiente dove non si può ascoltare l'audio.

L'accessibilità è essenziale per sviluppatori e organizzazioni che vogliono creare siti e strumenti web di alta qualità senza escludere persone dall'uso dei loro prodotti e servizi, e non riguarda solo l'inclusione: esiste anche un caso di business.

- Il **design accessibile** migliora l'esperienza utente e la soddisfazione.
- L'accessibilità è **richiesta per legge** in molte situazioni: **Legge Stanca** (Italia), **Web Accessibility Directive (WAD)** ed **European Accessibility Act (EAA)**.

## Componenti essenziali

L'accessibilità è una catena che coinvolge più componenti, e il risultato dipende da tutti:

- **Contenuto**: l'informazione in una pagina web (testo, media, markup).
- **User agent**: browser, lettori multimediali e altri user agent.
- **Tecnologie assistive**: screen reader, tastiere alternative.
- **Authoring tools**: software e tecnologie per creare applicazioni web.
- **Strumenti di valutazione**: strumenti di valutazione dell'accessibilità web, validatori.

![[7efa0e50a6a03d76257f620b5b5b1e2dac63046f84c7508b9ec0b35a45042feb.jpg|400]]

## Linee guida e standard

Il **W3C Web Accessibility Initiative (WAI)** sviluppa gli standard di accessibilità per le diverse componenti:

- **ATAG** (Authoring Tool Accessibility Guidelines): linee guida per gli authoring tools.
- **WCAG 2** (Web Content Accessibility Guidelines): riguarda i contenuti web ed è usata da sviluppatori, authoring tools e strumenti di valutazione dell'accessibilità.
- **UAAG** (User Agent Accessibility Guidelines): riguarda browser e lettori multimediali, inclusi alcuni aspetti delle tecnologie assistive.

Il W3C sviluppa anche specifiche tecniche legate all'accessibilità, come **ARIA** (Accessible Rich Internet Applications), che definisce un modo per rendere le applicazioni web più accessibili alle persone con disabilità.

## I principi POUR

I principi **POUR** sono il fondamento delle WCAG:

- **Perceivable**: presentare l'informazione in modi che le persone possano riconoscere e usare, qualunque sensi usino e come consumino i contenuti.
- **Operable**: rendere controlli e informazioni facili da navigare e usare, indipendentemente da come si interagisce con loro.
- **Understandable**: rendere facile per le persone capire le informazioni e completare i compiti.
- **Robust**: creare applicazioni web che funzionino con browser, tecnologie assistive, sistemi operativi e versioni diversi.

### Perceivability

**Alternative testuali.** Le **text alternatives** sono equivalenti per i contenuti non testuali:

- equivalenti brevi per immagini, incluse icone, pulsanti e grafiche;
- descrizioni dei dati rappresentati in grafici, diagrammi e illustrazioni;
- descrizioni brevi di contenuti non testuali come file audio e video;
- etichette per i controlli dei form, gli input e altri componenti dell'interfaccia.

Le alternative devono trasmettere lo scopo del media o della funzione, per dare un'esperienza utente equivalente: per un pulsante di ricerca `Search` è un buon testo alternativo, `Magnifying glass` non lo è. Le alternative testuali si impostano con l'attributo `alt` sulle immagini o con attributi ARIA:

- `aria-label` dà un nome agli elementi dell'interfaccia, che gli screen reader leggono ad alta voce.
- `aria-labelledby` dà a un elemento un nome testuale puntando ad altri elementi della pagina.

```html
<button aria-label="Close">
  <svg focusable="false" width="17" height="17"></svg>
</button>
```

**Alternative per i contenuti multimediali.** Chi non può sentire l'audio o vedere il video ha bisogno di alternative: trascrizioni testuali e **captions** per i contenuti audio/video, **audio description**, cioè narrazioni dei dettagli visivi importanti dei video, e interpretazione in lingua dei segni dei contenuti audio. Trascrizioni testuali ben scritte, con la sequenza corretta delle informazioni uditive o visive, offrono un livello base di accessibilità e facilitano la produzione di captions e audio description.

**Contenuto presentabile in modi diversi.** Gli utenti devono poter cambiare la presentazione del contenuto:

- titoli, elenchi, tabelle, campi di input e contenuti sono marcati correttamente, usando **tag HTML semantici** dove appropriato;
- le sequenze di informazioni o istruzioni sono indipendenti dalla presentazione, così il contenuto può essere letto ad alta voce, ingrandito e adattato ai bisogni;
- il contenuto si adatta a combinazioni di colori e dimensioni del testo personalizzate per facilitare la lettura, e questo facilita forme di adattamento come la generazione automatica di schemi e riassunti di pagina.

**Contenuto distinguibile.** Un contenuto distinguibile è più facile da vedere e sentire:

- il **colore** non è l'unico modo di veicolare informazioni o identificare contenuti;
- le combinazioni di colori predefinite forniscono contrasto sufficiente;
- ridimensionando il testo fino al 400% o cambiandone la spaziatura non si perde informazione, e il testo rifluisce nelle finestre piccole e quando lo si ingrandisce;
- le immagini di testo sono ridimensionabili, sostituite con testo reale o evitate dove possibile;
- l'utente può mettere in pausa, fermare o regolare il volume dell'audio riprodotto nella pagina, e l'audio di sottofondo è basso o disattivabile per evitare interferenze o distrazioni.

### Operability

**Accessibilità da tastiera.** Molte persone non usano il mouse e si affidano alla tastiera, quindi tutte le funzionalità devono essere accessibili da tastiera, inclusi controlli, input e altri componenti dell'interfaccia:

- tutte le funzionalità disponibili col mouse sono disponibili anche da tastiera;
- il focus della tastiera non resta intrappolato in nessuna parte del contenuto;
- browser, authoring tools e altri strumenti forniscono supporto da tastiera.

Questo aiuta anche chi usa tastiere alternative, come tastiere con layout ergonomici, tastiere a schermo o dispositivi switch.

**Bypass blocks.** I **bypass blocks** (skip links) permettono di saltare i contenuti ripetuti in più pagine web quando si naviga da tastiera, come la barra di navigazione che sarebbe noioso scorrere col TAB a ogni pagina: in genere sono un link, visibile solo quando riceve il focus, che punta al contenuto principale della pagina.

**Dare abbastanza tempo.** Alcune persone necessitano di più tempo per leggere, digitare, capire istruzioni, operare controlli o completare compiti; si forniscono meccanismi per:

- fermare, estendere o regolare i limiti di tempo, tranne dove necessario;
- mettere in pausa, fermare o nascondere contenuti in movimento, lampeggianti o a scorrimento;
- rimandare o sopprimere le interruzioni, tranne dove necessario;
- autenticarsi di nuovo alla scadenza della sessione senza perdere dati.

**Modalità di input diverse.** Le modalità di input oltre alla tastiera, come attivazione al tocco, riconoscimento vocale e gesti, rendono i contenuti più facili da usare, ma non tutti possono usare ogni modalità, quindi:

- i gesti che richiedono destrezza o movimenti fini hanno alternative che non le richiedono;
- le etichette presentate agli utenti corrispondono alle entità nel codice, per supportare l'attivazione vocale;
- pulsanti, link e altri elementi attivi sono abbastanza grandi da essere attivati facilmente col tocco.

### Understandability

**Testo leggibile e comprensibile.** Gli autori dei contenuti devono garantire che il testo sia leggibile e comprensibile al pubblico più ampio possibile, anche quando letto ad alta voce dalla sintesi vocale:

- identificare la **lingua principale** della pagina web e la lingua di passaggi, frasi o altre parti di testo;
- fornire definizioni per parole, frasi, idiomi e abbreviazioni inusuali;
- usare il linguaggio più chiaro e semplice possibile, o fornire versioni semplificate.

Questo aiuta i software, incluse le tecnologie assistive, a elaborare correttamente il contenuto testuale.

**Coerenza e prevedibilità.** Molte persone si affidano a interfacce prevedibili e vengono disorientate o distratte da aspetto o comportamento incoerenti:

- i meccanismi di navigazione ripetuti su più pagine compaiono nello stesso posto ogni volta;
- i componenti dell'interfaccia ripetuti nelle pagine hanno le stesse etichette ogni volta.

Questo aiuta le persone a imparare rapidamente le funzionalità e i meccanismi di navigazione di un sito e a operarli secondo i propri bisogni e preferenze.

**Errori.** Form e altre interazioni possono risultare confusi o difficili da usare per molte persone, che così commettono più facilmente errori; per aiutarle a evitarli e correggerli si usano istruzioni descrittive, messaggi di errore e suggerimenti di correzione, help sensibile al contesto per le funzionalità più complesse, e la possibilità di rivedere, correggere o annullare gli invii se necessario.

### Robustness

**Compatibilità con gli strumenti.** Il contenuto robusto è compatibile con browser, tecnologie assistive e altri user agent diversi:

- il markup è interpretabile in modo affidabile, per esempio assicurandosi che sia valido;
- il **markup semantico** è usato correttamente dove appropriato;
- si forniscono **name, role e value** per i componenti dell'interfaccia non standard.

Questo massimizza la compatibilità con gli user agent attuali e futuri, incluse le tecnologie assistive, che così possono elaborare il contenuto in modo affidabile e presentarlo o farlo operare in modi diversi.

## WCAG 2.2

> [!def] WCAG 2.2
> Le **Web Content Accessibility Guidelines (WCAG) 2.2** sono un insieme di 13 linee guida organizzate sotto i 4 principi POUR, con molti **success criteria** testabili definiti per ciascuna linea guida.

Ogni success criterion è assegnato a uno di tre **livelli di conformità**:

- **A**: standard minimo, il livello più basilare.
- **AA**: accessibilità forte; il nuovo software dovrebbe puntare a questo livello.
- **AAA**: standard più alto, difficile da raggiungere per qualunque tipo di contenuto.

I livelli di conformità superiori includono i precedenti. Esempi dalla linea guida 1.4 Distinguishable:

- **1.4.1 Use of Color** (livello A): il colore non è l'unico mezzo visivo per veicolare informazioni, indicare un'azione, sollecitare una risposta o distinguere un elemento visivo.
- **1.4.4 Resize Text** (livello AA): tranne captions e immagini di testo, il testo si può ridimensionare senza tecnologie assistive fino al 200% senza perdita di contenuto o funzionalità.
- **1.4.6 Contrast (Enhanced)** (livello AAA): la presentazione visiva di testo e immagini di testo ha un rapporto di contrasto di almeno 7:1, con eccezioni limitate specificate nel criterio.

## Testing dell'accessibilità

Esistono strumenti diversi per verificare i problemi di accessibilità e costruire applicazioni web accessibili:

- i **Dev Tools** dei browser includono un tab Accessibility con diverse funzionalità utili;
- i **contrast checker** aiutano a misurare il rapporto di contrasto, per esempio WebAIM;
- le estensioni del browser dedicate come **WAVE** aiutano ad analizzare le pagine web.