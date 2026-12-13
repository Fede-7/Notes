# Lezione 26 Single Page Applications

## Da applicazioni multi-pagina a single-page

Le applicazioni web tradizionali generano le pagine dinamicamente sul server, con CGI, PHP o Node.js anche tramite framework come Express, e le inviano al browser per il rendering: una volta raggiunto il browser, la pagina è intrinsecamente statica.

Nelle app tradizionali ogni cambio di pagina, come un click su un link, invia una nuova richiesta al server, che restituisce la nuova pagina da visualizzare.

> [!def] Applicazione multi-pagina
> Nell'approccio multi-pagina ogni navigazione verso una pagina diversa causa un full-reload della pagina web.

![[Lezione 26-1797179331686.webp|200]]

Le funzionalità JavaScript nel browser, come manipolazione del DOM e fetching di dati, permettono però di fare di più, e portano a un approccio diverso.

> [!def] Single-Page Application
> Una SPA reagisce all'input dell'utente aggiornando dinamicamente il contenuto della pagina corrente, invece di caricare una nuova pagina dal server; l'intera applicazione è caricata nella richiesta iniziale e la pagina non viene mai ricaricata.

![[Lezione 26-1797179351650.webp|200]]

Nelle SPA la complessità del rendering delle viste si sposta dal server al codice lato client, passando da thin client a thick client, e si tratta di applicazioni JavaScript-intensive.

Quando l'utente naviga verso una vista diversa la pagina non viene ricaricata: i dati richiesti vengono fetchati da un backend, per esempio REST, e il JavaScript lato client crea dinamicamente la nuova pagina.

## Client-side routing

Le diverse pagine di una SPA sono tipicamente chiamate views, e la navigazione e gli aggiornamenti delle viste sono gestiti interamente lato client senza ricaricare l'intera pagina dal server: questa pratica si chiama client-side routing.

Il client-side routing coinvolge l'aggiornamento dell'URL del browser, il caricamento e il rendering del contenuto appropriato, e l'interazione con la History API per far funzionare i pulsanti back e forward.

I componenti chiave del client-side routing sono:

- **Router**: il modulo che gestisce la mappatura tra URL e views.
- **View rendering**: il meccanismo con cui rendere le diverse views.
- **History management**: il meccanismo che usa la History API per manipolare la cronologia di navigazione del browser.

L'obiettivo è che l'utente interagisca con le SPA come con qualsiasi applicazione multi-pagina, con i pulsanti back e forward che funzionano come previsto.

## Una SPA in JavaScript vanilla

### Struttura del documento

Una SPA minimale ha un unico documento HTML privo di contenuto, con solo un contenitore `<div>` vuoto per l'app, mentre uno script `main.js` fa il lavoro pesante.

```html
<body>
  <div id="app"></div>
  <script type="module" src="./src/js/main.js"></script>
</body>
```

Lo script crea nel contenitore tre elementi: una navbar, un contenitore per il contenuto principale e un footer; navbar e footer non cambiano quando si passa da una vista all'altra, mentre il contenuto cambia.

### Definizione delle rotte

Ogni rotta associa una view a un dato URL: è indicizzata per il suo path ed è associata a un titolo, che diventa il titolo della pagina quando quella vista è caricata, e a una funzione render, che restituisce una stringa HTML che rende la vista.

```js
const routes = {
  "/": { title: "Home", render: home },
  "/about": { title: "About", render: about },
};
```

Il rendering delle viste è mantenuto il più semplice possibile, con una funzione che restituisce una stringa HTML, ma può diventare molto più complesso, ad esempio usando un template engine.

### La funzione router

La funzione router cerca la rotta corrispondente al path corrente di `location.pathname` e, se esiste, aggiorna `document.title` e il contenuto della pagina con il risultato della funzione render.

```js
function router() {
  let view = routes[location.pathname];
  if (view) {
    document.title = view.title;
    content.innerHTML = view.render();
  }
}
```

Se nessuna rotta corrisponde al path, il router sostituisce l'entry corrente della cronologia con uno stato vuoto e path `/` tramite `history.replaceState()`, e richiama se stesso.

### Gestione della navigazione

In una SPA alcuni link devono comportarsi normalmente, come i link verso siti esterni, e altri devono solo aggiornare la vista; questi ultimi si identificano con l'attributo custom `data-link`.

```js
window.addEventListener("click", e => {
  if (e.target.matches("[data-link]")) {
    e.preventDefault();
    history.pushState("", "", e.target.href);
    router();
}});
```

Il listener intercetta i click sui link con `data-link`, impedisce il comportamento predefinito che causerebbe il reload della pagina, aggiunge un nuovo stato allo stack della cronologia con `history.pushState()` e invoca il router per aggiornare la vista in base al path corrente.

Infine il router viene eseguito all'evento `popstate` dell'interfaccia Window, emesso ogni volta che l'utente preme il pulsante back del browser, e all'evento `DOMContentLoaded`, emesso ogni volta che la pagina principale viene completamente ricaricata, ad esempio al refresh.

## Componenti

Man mano che la complessità dei frontend cresce, gestire intere viste come monoliti diventa rapidamente impraticabile: la codebase diventa difficile da mantenere e riusare pezzi di funzionalità in viste diverse è complicato.

La strada è decomporre la UI in componenti modulari: ogni componente incapsula una specifica funzionalità, è l'unico responsabile del rendering della propria UI e della gestione del proprio stato interno, e le viste che lo usano non si occupano di questi dettagli.

I componenti hanno un ruolo centrale in tutti i frontend framework e presentano tre caratteristiche chiave:

- **Modularità**: sono self-contained e incapsulano uno specifico pezzo di funzionalità.
- **Incapsulamento**: racchiudono la propria business logic, il proprio stato, il proprio layout e i propri stili.
- **Riusabilità**: sono progettati per essere riusati in più parti dell'app.

### Un componente da zero

Un componente si può creare da zero con i Custom Elements, definendo una classe che estende `HTMLElement` e registrandola con `customElements.define("click-counter", Counter)`, per poi usarla nel markup come `<click-counter>`; il componente gestisce il proprio stato interno, come il contatore di click, e reagisce agli eventi sui propri elementi.

## Perché le SPA

Le SPA offrono alcuni vantaggi rispetto alle applicazioni multi-pagina tradizionali.

- **Esperienza utente**: più dinamica, simile alle applicazioni desktop; il caricamento iniziale è più lento perché serve a scaricare l'intera app, ma quelli successivi sono molto più veloci.
- **Carico del server ridotto**: viene fetchato solo il dato richiesto e solo quando serve, senza trasferire ripetutamente interi documenti HTML, riducendo carico del server e banda.

### Nota sul fetching dei dati

Prima dell'introduzione della Fetch API con ES6, le richieste di rete venivano inviate con AJAX, acronimo di Asynchronous JavaScript And XML, implementato tramite l'interfaccia `XMLHttpRequest`.

Il flusso tipico consisteva nel creare un oggetto `XMLHttpRequest`, impostare una callback da eseguire al completamento della richiesta, inizializzare la richiesta con metodo HTTP, URL e modalità e inviarla al server.

Oggi `XMLHttpRequest` viene sostituito dalla Fetch API, ma resta ancora piuttosto comune e si può trovare in alcuni pacchetti.

## Le sfide delle SPA e i frontend framework

Implementare una To-do List come SPA da zero, usando JavaScript puro e una REST API esistente, è istruttivo, ma nonostante la semplicità dell'app emergono alcune sfide.

- **State management**: tenere stato e UI sempre aggiornati e assicurarsi di aggiornare correttamente le viste dopo ogni cambio di stato.
- **DOM manipulation**: manipolare il DOM con la document API richiede molto codice boilerplate.
- **Client-side routing**: un router elementare non basta per supportare rotte parametriche, redirect e altre funzionalità.
- **Rendering efficiente**: ridisegnare l'intera lista a ogni aggiornamento è inefficiente.

> [!def] Frontend framework
> Un frontend framework, come Angular, React, Vue.js, Ember o Svelte, fornisce soluzioni pronte a queste sfide, include tipicamente tooling per la generazione di codice boilerplate e l'automazione di build e deployment, e offre un modo standardizzato di costruire i frontend, che facilita il passaggio tra progetti che usano lo stesso framework.