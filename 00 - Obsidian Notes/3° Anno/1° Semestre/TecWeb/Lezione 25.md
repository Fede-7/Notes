# Lezione 25 Frontend Tooling

## Il percorso verso il frontend moderno

Le prime applicazioni web si basavano su HTML, CSS e JavaScript per costruire pagine statiche, mentre la programmazione server-side generava pagine dinamiche ma ancora semplici: un solo foglio di stile, poco JavaScript lato client e nessuna libreria esterna.

I frontend moderni sono molto più complessi: il codice JavaScript lato client cresce e usa molte librerie e moduli, il codice viene transpilato e downlevelato, i file serviti vanno ottimizzati e spesso si usano pre- e post-processori dei fogli di stile come Sass.

> [!info] Frontend tooling
> Il tooling è l'insieme di strumenti che supportano gli sviluppatori e automatizza le fasi di elaborazione del codice frontend, come pre- e post-processing del CSS, uso di framework CSS, bundling, minificazione, server di sviluppo e build.

## CSS pre- e post-processors

### Pre-processors

> [!def] CSS pre-processor
> Un pre-processor è un compilatore speciale che genera codice CSS a partire da file scritti in una sua sintassi propria, che estende il CSS base con nuove funzionalità come le variabili, per scrivere fogli di stile mantenibili con più efficienza.

I pre-processor più diffusi includono Sass, LESS e Stylus.

### Post-processors

> [!def] CSS post-processor
> Un post-processor elabora e trasforma automaticamente fogli di stile già esistenti.

I post-processor sono tipicamente usati per:

- **Downleveling**: conversione di sintassi CSS moderne in forme comprensibili ai browser più vecchi, come da `oklch()` a `rgb()`.
- **Autoprefixing**: aggiunta automatica dei prefissi dei vendor, come `-webkit-` e `-o-`, alle proprietà che li richiedono.
- **Ottimizzazioni**: minificazione e rimozione delle parti inutilizzate dei fogli di stile.
- **Convenzioni**: applicazione di convenzioni e rilevamento degli errori.

Uno dei post-processor più diffusi è PostCSS.

## Sass

### Caratteristiche e installazione

Sass si definisce «CSS with superpowers» ed è attualmente il pre-processor più diffuso, presente dal 2006; gli altri pre-processor offrono all'incirca le stesse funzionalità con sintassi leggermente diverse.

L'installazione più semplice avviene via npm con `npm install -g sass`, che rende disponibile il binario `sass` nel path di sistema; la compilazione usa il comando `sass <input.scss> [output.css]`.

### Le due sintassi

Sass supporta due sintassi: SCSS e la Indented Syntax.

- **SCSS**: usa l'estensione `.scss`, è un superset del CSS ed è la sintassi più popolare.
- **Indented Syntax**: usa l'estensione `.sass`, è basata sull'indentazione come Python ed era la sintassi originale.

### Variabili

> [!def] Variabile Sass
> Una variabile Sass è un modo per riusare valori in tutto il foglio di stile: alla compilazione, ogni occorrenza viene sostituita dal suo valore.

```css
$font-stack: Helvetica, sans-serif;
$primary-color: #333;
body {
  font: $font-stack;
  color: $primary-color;
}
```

### Nesting

Il CSS normale non ammette regole annidate, mentre Sass introduce il nesting, che può rendere il codice più leggibile perché rispecchia la gerarchia degli elementi HTML.

> [!warning] Nesting eccessivo
> Troppo nesting è una cattiva pratica, perché produce CSS troppo specifici.

```css
.elem {
  color: red;
  span { color: blue; }
}
```

### Mixins

> [!def] Mixin
> Un mixin è un gruppo di dichiarazioni CSS o Sass riutilizzabile, dichiarato con l'at-rule `@mixin` seguito da un identificatore e incluso con la regola `@include`.

I mixin possono accettare uno o più parametri, anche con valori predefiniti.

```css
@mixin theme($color: DarkBlue) {
  background: $color;
  color: #fff;
}
```

### Moduli e partials

- **Moduli**: un file Sass può importarne un altro con `@use 'nomefile'`, accedendo anche ai suoi membri come `base.$primary-color`.
- **Partials**: i file Sass il cui nome inizia con un underscore sono destinati a essere inclusi solo da altri file, e Sass non genera per loro un file CSS autonomo.

### Liste e mappe

- **Liste**: sequenze di valori separati da virgole, spazi o slash, purché il separatore sia coerente all'interno della lista.
- **Mappe**: sequenze di coppie chiave-valore nella forma `<key>:<value>`, con chiavi univoche all'interno della mappa.

### Regole di controllo del flusso

Sass offre regole per emettere stili condizionalmente o più volte con piccole variazioni, con la stessa idea delle strutture di controllo di un motore di template per generare file CSS.

- **@if e @else**: emettono stili condizionalmente in base a una condizione.
- **@each**: itera su tutti gli elementi di una lista o di una mappa.
- **@for e @while**: iterano con la semantica usuale dei cicli.

```css
@each $sizeName, $sizeMaxWidth in $sizes {
  .hidden-#{$sizeName} { display: none; }
}
```

## CSS frameworks

I framework CSS nascono perché scrivendo CSS ci si trova a risolvere sempre gli stessi problemi: creare un sistema di layout, una tipografia coerente, lo stile di tabelle, liste e componenti UI, e resettare gli stili dell'user agent per un aspetto omogeneo su ogni browser.

I framework più diffusi includono Bootstrap, il più popolare e nato in Twitter, Tailwind, noto per l'approccio utility-first, oltre a Materialize, Foundation, Bulma e PureCSS.

### Utilizzo

I framework sono un insieme di uno o più file CSS da importare nelle pagine per usare le classi fornite, come descritto dalla documentazione.

- **Servizio proprio**: i file CSS possono essere scaricati e serviti dal proprio server.
- **CDN**: si possono usare Content Delivery Network che ospitano i file, soluzione rapida e comoda per il prototyping ma con alcune implicazioni sulla privacy.

### Personalizzazione

Non si vuole sempre che il proprio sito assomigli a molti altri costruiti con lo stesso framework, e gli stili predefiniti potrebbero non soddisfare esigenze specifiche.

- **Ricompilazione**: molti framework sono costruiti con Sass o strumenti simili, quindi si possono modificare le variabili di build come colori, font e dimensioni e ricompilare il framework.
- **Override**: si possono definire stili CSS custom che sovrascrivono gli stili del framework.

## Bundling e minificazione

### Bundling

> [!def] Bundling
> Il bundling combina più file CSS o JS in un unico file, così il browser esegue meno richieste HTTP per caricare una pagina.

Le richieste HTTP aggiuntive introducono latenza, e le strategie di caching aiutano solo sui caricamenti successivi, lasciando impattato il primo caricamento della pagina; il bundling è una strategia di ottimizzazione delle prestazioni molto adottata.

> [!warning] Ordine dei file
> L'ordine in cui i singoli file vengono concatenati nel bundle conta.

Prima dell'introduzione degli ES modules nei browser non esisteva un modo di scrivere codice JS modulare, e i bundler come Webpack, Rollup e Parcel si occupavano di concatenare tutti i moduli sorgente in una forma comprensibile ai browser.

### Tree shaking

> [!def] Tree shaking
> Il tree shaking è l'eliminazione del codice morto: il bundler analizza import ed export per potare dal bundle finale tutto il codice non usato.

Spesso di un modulo importato servono solo alcune funzionalità, e includere interamente un modulo grande quando se ne usa una sola funzione è inefficiente; potare il codice inutilizzato ha un impatto significativo sulla dimensione del bundle e quindi sulle prestazioni di caricamento.

### Minificazione

> [!def] Minificazione
> La minificazione rimuove spazi superflui e accorcia il codice sorgente senza impattarne la funzionalità, producendo file compressi detti minified.

Per gli umani indentazione e nomi di variabili espliciti sono cruciali per leggibilità e manutenibilità, ma i browser non hanno bisogno di codice leggibile, e gli effetti della minificazione sono maggiori quanto più grandi sono i file sorgente.

> [!info] Compressione tipica
> La React 18.2.0 pesa circa 85 kB e minificata circa 25 kB, con circa il 70% di compressione; la Moment.js 2.29.4 passa da circa 151 kB a circa 75 kB, con circa il 50% di compressione.

## Vite

### Che cos'è

Vite, pronunciato «veet», è uno strumento che supporta gli sviluppatori nello sviluppo e nel deployment dei progetti, ed è composto da due componenti chiave:

- **Development server**: un server di sviluppo con funzionalità avanzate che snelliscono il lavoro, come il live reload quando i sorgenti cambiano.
- **Build tool**: uno strumento di build che crea asset statici altamente ottimizzati, pronti per la produzione.

### Creare ed eseguire un progetto

Un progetto Vite si crea con `npm create vite@latest`, che chiede nome del progetto, framework e variante; i comandi principali sono definiti negli script del `package.json`.

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview"
  }
}
```

- **dev**: avvia il dev server, che osserva le modifiche ai file sorgente e ricarica automaticamente la web app quando necessario.
- **build**: genera un bundle ottimizzato, pronto per la produzione.
- **preview**: un semplice server statico che serve i file generati durante la build.

### Aggiungere Sass

Per includere un foglio di stile Sass si installa `sass` nelle dev dependencies del progetto e si importa il file nel file principale, ad esempio `main.ts`; Vite rileva automaticamente il file Sass, lo compila e lo mette in bundle dopo il CSS originale.

### La fase di build

Durante la build Vite svolge gran parte del lavoro automaticamente:

- **Analisi**: capisce quali risorse statiche sono effettivamente usate nell'app.
- **Compilazione**: compila i file Sass in file CSS e i file TypeScript in file JavaScript.
- **Bundling**: unisce i file Sass e CSS in un unico file e i file JavaScript in un unico file.
- **Minificazione**: minifica i file di bundle generati.
- **Fingerprinting**: esegue il filename fingerprinting sui bundle finali.
- **Distribuzione**: sposta tutte le risorse nella directory `/dist` e aggiorna `index.html` con gli import corretti dei bundle.

### Filename fingerprinting

I bundle prodotti da Vite hanno nomi come `index-v5kLGx6_.css`, dove l'ultima parte del nome è un hash del contenuto corrente del file, così il nome cambia quando si builda una nuova versione con modifiche ai file CSS o JS.

> [!info] Problemi di cache
> Questa tecnica evita i problemi di cache staleness: se i file si chiamassero semplicemente `index.css` e `index.js`, un browser che ha visitato la pagina poco prima del rilascio continuerebbe a usare per un certo tempo le vecchie versioni presenti nella sua cache.