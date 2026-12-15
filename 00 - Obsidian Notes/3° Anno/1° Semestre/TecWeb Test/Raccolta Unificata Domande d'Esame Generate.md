Mappando gli argomenti di `Appunti.pdf` (Lezioni 1–33) rispetto ai 65 quesiti già raccolti, risultavano già coperti: record `NXDOMAIN`/`NODATA` e query ricorsive/iterative, status code HTTP, metodi *safe*, `Cache-Control: no-cache`/`no-store`, `Last-Modified`/`If-Modified-Since`, `alt`, `async`/`defer`, *successful controls*, selettori/Cascade (`:is()`, `:where()`, container queries), `let`/hoisting/TDZ, tipi primitivi JS, `try/catch/finally`, `this`, closure, prototipi/`instanceof`, `document.head.children`, bubbling/capturing, `Promise`/`async`/`await`, `package.json`/`node_modules`, multi-threading vs Node.js, framework opinionati e middleware, logout globale, firma JWT, CSRF, SQL injection, minification, fragilità E2E e 2 quesiti base su TypeScript (`tsc`) e Angular (`@Component`) [1, 3, 413–423].

Di seguito trovi i **nuovi quesiti** per tutti gli argomenti e sotto-argomenti finora non trattati, nello stesso stile sintattico, struttura e livello di difficoltà dei 65 quesiti.

---

## Domande a risposta multipla

*(All'esame ogni domanda multipla può ammettere una o più risposte corrette.)*

### Parte I–III: DNS, HTTP e HTML

**1.** Quale tipo di record DNS associa un nome di dominio a un indirizzo IPv6 e quale definisce un alias verso un altro nome di dominio?
- A) `A` e `MX`
- B) `AAAA` e `CNAME`
- C) `NS` e `CNAME`
- D) `AAAA` e `PTR`

**Risposta:** B) `AAAA` e `CNAME` (`A` mappa a IPv4, `AAAA` a IPv6, `CNAME` definisce un alias canonico, `MX` indica i server di posta e `NS` i name server autorevoli).

**2.** Quale coppia di affermazioni descrive correttamente la differenza tra dominio e zona nel DNS?
- A) Un dominio è un sottoalbero dello spazio dei nomi; una zona è la porzione amministrativa gestita da un server autorevole (escluse le eventuali sotto-zone delegate).
- B) Dominio e zona sono sempre sinonimi esatti.
- C) Una zona contiene esclusivamente record di tipo `A`, mentre un dominio contiene solo record `NS`.
- D) La delega permette di affidare la gestione di un sottodominio a un altro server autorevole, creando una nuova zona.

**Risposta:** A) e D).

**3.** Quale insieme di metodi HTTP è garantito essere **idempotente** (al netto di implementazioni non conformi)?
- A) `GET`, `HEAD`, `PUT`, `DELETE`
- B) `GET`, `POST`, `PUT`
- C) `POST`, `PATCH`, `DELETE`
- D) `GET`, `OPTIONS`, `POST`

**Risposta:** A) `GET`, `HEAD`, `PUT`, `DELETE` (ripetere più volte la stessa richiesta produce sul server lo stesso stato finale di una singola richiesta; `POST` e `PATCH` non sono in generale idempotenti).

**4.** Perché in una richiesta HTTP/1.1 è presente l'header `Host` anche se il client ha già risolto l'indirizzo IP del server?
- A) Per cifrare il percorso della risorsa richiesta.
- B) Per permettere a un singolo server HTTP di ospitare più virtual host sullo stesso indirizzo IP e porta.
- C) Per indicare al browser quale codifica caratteri utilizzare.
- D) Per forzare il bypass della cache del browser.

**Risposta:** B) Per permettere a un singolo server HTTP di ospitare più virtual host sullo stesso indirizzo IP e porta (selezionando la `document root` corretta).

**5.** Una risposta HTTP include gli header `ETag: "abc-1"` e `Cache-Control: max-age=0, must-revalidate`. Alla richiesta successiva il client invia `If-None-Match: "abc-1"`. Se la risorsa non è cambiata, cosa risponde il server?
- A) `200 OK` con il corpo completo della risorsa.
- B) `304 Not Modified` con corpo vuoto.
- C) `412 Precondition Failed`.
- D) `406 Not Acceptable`.

**Risposta:** B) `304 Not Modified` con corpo vuoto (la cache può riutilizzare il body memorizzato in precedenza).

**6.** Quale header di risposta HTTP indica alle cache quali header di richiesta influenzano la rappresentazione restituita (ad esempio in caso di content negotiation su lingua o compressione)?
- A) `Content-Negotiation`
- B) `Accept-Vary`
- C) `Vary`
- D) `Cache-Control: vary`

**Risposta:** C) `Vary` (es. `Vary: Accept-Language, Accept-Encoding`).

**7.** Quali proprietà di sicurezza garantisce HTTPS (HTTP su TLS) rispetto a HTTP in chiaro?
- A) Confidenzialità, integrità e autenticazione dell'identità del server.
- B) Solo confidenzialità, ma non integrità dei messaggi.
- C) Protezione automatica da vulnerabilità SQL Injection e XSS.
- D) Eliminazione della necessità di validare gli input lato server.

**Risposta:** A) Confidenzialità, integrità e autenticazione dell'identità del server.

**8.** Quale problema di HTTP/2 viene superato da HTTP/3 grazie all'uso di QUIC su UDP?
- A) L'assenza di compressione dei file statici.
- B) Il TCP Head-of-Line blocking (un pacchetto TCP perso blocca tutti gli stream multiplexati sulla stessa connessione).
- C) L'impossibilità di usare l'header `Host`.
- D) L'impossibilità di trasmettere frame binari.

**Risposta:** B) Il TCP Head-of-Line blocking (QUIC su UDP gestisce stream indipendenti senza che la perdita di un pacchetto su uno stream blocchi gli altri).

**9.** Un documento HTML contiene errori di annidamento e un tag `<p>` non chiuso. Cosa fa tipicamente un browser moderno?
- A) Rifiuta di renderizzare la pagina mostrando un errore di sintassi XML.
- B) Applica il recupero degli errori (*tag soup*), chiudendo o correggendo automaticamente i tag per costruire comunque un DOM.
- C) Ignora l'intero contenuto del `<body>`.
- D) Invia una segnalazione al validatore W3C bloccando gli script.

**Risposta:** B) Applica il recupero degli errori (*tag soup*), motivo per cui una pagina visualizzata correttamente non garantisce HTML sintatticamente valido.

---

### Parte IV: CSS (Layout, Responsive e CSS Moderno)

**10.** Qual è la differenza tra le unità CSS `em` e `rem`?
- A) `em` è relativa al `font-size` dell'elemento corrente (o ereditato dal genitore), mentre `rem` è sempre relativa al `font-size` dell'elemento radice (`<html>`).
- B) `rem` è un'unità assoluta equivalente a 16 pixel fissi.
- C) `em` si riferisce alla larghezza della viewport, `rem` all'altezza.
- D) Non esiste alcuna differenza, sono sinonimi.

**Risposta:** A) `em` è relativa al `font-size` dell'elemento corrente/genitore, `rem` a quello di `<html>`.

**11.** Quale valore della proprietà `position` mantiene l'elemento nel flusso normale fino a una soglia di scorrimento (es. `top: 0px`), per poi comportarsi come fissato rispetto alla viewport?
- A) `relative`
- B) `absolute`
- C) `fixed`
- D) `sticky`

**Risposta:** D) `sticky`.

**12.** In un layout Flexbox con `flex-direction: row` (valore di default), quali proprietà controllano rispettivamente la distribuzione dello spazio lungo l'asse principale (orizzontale) e l'allineamento lungo l'asse trasversale (verticale)?
- A) `align-items` e `justify-content`
- B) `justify-content` e `align-items`
- C) `grid-template-columns` e `gap`
- D) `flex-grow` e `flex-shrink`

**Risposta:** B) `justify-content` (asse principale) e `align-items` (asse trasversale).

**13.** Cosa significa la dichiarazione shorthand `flex: 1 0 100px;` su un flex item?
- A) `flex-grow: 1`, `flex-shrink: 0`, `flex-basis: 100px`.
- B) `flex-basis: 1`, `flex-grow: 0`, `flex-shrink: 100px`.
- C) L'elemento non può crescere ma può restringersi fino a `100px`.
- D) Imposta `gap: 100px` tra gli item del contenitore.

**Risposta:** A) `flex-grow: 1`, `flex-shrink: 0`, `flex-basis: 100px` (l'item può crescere per occupare spazio libero e non si restringe sotto la base).

**14.** Si consideri il seguente CSS e HTML. A quali elementi si applica il colore rosso?

```css
ol > li:not(.selected, .disabled) { color: red; }
```
```html
<ol>
  <li class="selected">Uno</li>
  <li>Due</li>
  <li class="disabled">Tre</li>
</ol>
```
- A) A tutti e tre gli `<li>`.
- B) Solo al secondo `<li>` ("Due").
- C) Al primo e al terzo `<li>`.
- D) A nessuno, perché `:not()` accetta un solo selettore.

**Risposta:** B) Solo al secondo `<li>` ("Due"), perché `:not()` esclude gli elementi che soddisfano almeno uno dei selettori passati come argomento.

**15.** Cosa permette di fare la pseudo-classe funzionale `:has()`, ad esempio in `section:has(h2.warning)`?
- A) Selezionare gli elementi `h2.warning` contenuti in una `section`.
- B) Selezionare gli elementi `section` che contengono al loro interno almeno un `h2.warning` (selezione "verso l'alto" basata su elementi correlati).
- C) Verificare se il browser supporta una proprietà CSS.
- D) Azzerare la specificità della regola.

**Risposta:** B) Selezionare l'elemento genitore/antenato (`section`) in base alla presenza di un elemento correlato (`h2.warning`).

**16.** Quale regola CSS permette di dichiarare una custom property specificandone sintassi, valore iniziale ed ereditarietà esplicita (`inherits: false`)?
- A) `@var`
- B) `@supports`
- C) `@property`
- D) `:root`

**Risposta:** C) `@property`.

**17.** A cosa serve la funzione CSS `clamp(1rem, 2.5vw, 2rem)`?
- A) A vincolare un valore calcolato tra un minimo (`1rem`) e un massimo (`2rem`), usando il valore preferito (`2.5vw`) quando rientra nell'intervallo.
- B) A sommare i tre valori in pixel.
- C) A impostare un fallback in caso di proprietà non supportata.
- D) A definire una griglia a tre colonne.

**Risposta:** A).

**18.** Qual è la differenza principale tra l'uso dell'attributo `srcset` su `<img>` e l'elemento `<picture>` in HTML/CSS responsive?
- A) `srcset` permette al browser di scegliere tra candidati della stessa immagine a risoluzioni/dimensioni diverse; `<picture>` abilita anche l'*art direction* (immagini o ritagli diversi per diverse media query).
- B) `<picture>` funziona solo per immagini SVG.
- C) `srcset` disabilita il caching delle immagini.
- D) Non c'è differenza funzionale.

**Risposta:** A).

**19.** Nel nesting nativo CSS, cosa rappresenta il selettore `&` all'interno di `.card { & > h2 { ... } }`?
- A) L'elemento radice `:root`.
- B) Un riferimento esplicito al selettore della regola genitore (`.card`), equivalente a `.card > h2`.
- C) Un combinatore di fratelli generali.
- D) Una variabile Sass non compilata.

**Risposta:** B).

---

### Parte V: JavaScript (Linguaggio, DOM, Storage e Asincronismo)

**20.** Qual è l'output del seguente frammento JavaScript?

```javascript
"use strict";
let y = "100" - 1 + "42";
console.log(y, typeof y);
```
- A) `141 "number"`
- B) `"9942" "string"`
- C) `9942 "number"`
- D) `"100142" "string"`

**Risposta:** B) `"9942" "string"` (`"100" - 1` converte `"100"` in numero dando `99`; poi `99 + "42"` esegue concatenazione di stringhe producendo `"9942"`).

**21.** Quale delle seguenti affermazioni sulla copia di oggetti in JavaScript è **vera**?
- A) L'operatore spread `{ ...obj }` esegue una deep copy ricorsiva di tutti gli oggetti annidati.
- B) `structuredClone(obj)` esegue una deep copy (ma non clona funzioni né la catena personalizzata dei prototipi).
- C) Assegnare `let b = a` su un oggetto crea automaticamente una shallow copy indipendente.
- D) `Object.assign({}, obj)` clona in profondità anche gli array annidati.

**Risposta:** B) (`structuredClone` clona in profondità le proprietà proprie clonabili, senza duplicare la catena personalizzata dei prototipi).

**22.** Qual è la differenza tra `document.querySelectorAll("a")` e `document.getElementsByTagName("a")`?
- A) `querySelectorAll` restituisce una `NodeList` statica (snapshot), mentre `getElementsByTagName` restituisce una `HTMLCollection` *live* che si aggiorna automaticamente al mutare del DOM.
- B) `getElementsByTagName` accetta qualsiasi selettore CSS complesso.
- C) `querySelectorAll` restituisce una `HTMLCollection` *live*.
- D) Nessuna differenza, restituiscono entrambe un `Array` nativo.

**Risposta:** A).

**23.** Cosa accade eseguendo il seguente codice JavaScript?

```javascript
async function load() {
  const res = await fetch("/data.json");
  const text = await res.text();
  const obj = await res.json();
  return obj;
}
```
- A) Restituisce correttamente l'oggetto JSON deserializzato.
- B) Solleva un errore (`TypeError`), perché il corpo della `Response` è consumabile una sola volta e viene già consumato da `res.text()`.
- C) Esegue due richieste HTTP distinte.
- D) Restituisce `undefined` senza errori.

**Risposta:** B).

**24.** Quale metodo statico dell'API `Promise` restituisce una Promise che si risolve non appena **tutte** le Promise nell'array si sono concluse (sia *fulfilled* sia *rejected*), restituendo gli esiti di ciascuna?
- A) `Promise.all()`
- B) `Promise.race()`
- C) `Promise.allSettled()`
- D) `Promise.any()`

**Risposta:** C) `Promise.allSettled()`.

**25.** Quale confronto tra `cookie`, `localStorage` e `sessionStorage` è corretto?
- A) I cookie vengono inviati automaticamente al server a ogni richiesta HTTP verso il dominio; `localStorage` e `sessionStorage` restano solo lato client.
- B) `sessionStorage` sopravvive alla chiusura e riapertura del browser.
- C) `localStorage` viene svuotato automaticamente a ogni ricaricamento della pagina.
- D) Tutti e tre condividono lo stesso spazio tra `http://` e `https://` sullo stesso dominio.

**Risposta:** A) (`localStorage` persiste al riavvio ed è isolato per origine protocollo+host+porta; `sessionStorage` dura solo per la scheda corrente) [772–774].

---

### Parte VI–VIII: Node.js, Express, REST API, CMS e GraphQL

**26.** In Express, cosa distingue un **error-handling middleware** dai middleware ordinari?
- A) Deve essere registrato prima di tutte le rotte.
- B) È una funzione con **quattro parametri** `(err, req, res, next)`.
- C) Non può mai inviare una risposta JSON.
- D) Richiede obbligatoriamente l'uso di `cookie-parser`.

**Risposta:** B).

**27.** Quali middleware di Express sono necessari rispettivamente per servire file statici da una cartella `public` e per popolare `req.body` a partire da un payload JSON?
- A) `express.static("public")` ed `express.json()`
- B) `express.urlencoded()` ed `express.json()`
- C) `cookie-parser` ed `express.static("public")`
- D) `express-session` ed `express.urlencoded()`

**Risposta:** A).

**28.** Secondo le linee guida di design REST viste a lezione, quale coppia di endpoint HTTP è più conforme per ottenere le recensioni di un venditore specifico e per creare un nuovo task?
- A) `GET /getReviewsBySeller?id=5` e `POST /createTask`
- B) `GET /sellers/5/reviews` e `POST /tasks`
- C) `POST /sellers/5/reviews/list` e `PUT /tasks/create`
- D) `GET /seller_reviews/5` e `GET /tasks/new`

**Risposta:** B) `GET /sellers/5/reviews` (risorsa nidificata con nomi plurali per collection) e `POST /tasks` (senza verbi nell'URI).

**29.** Nella specifica OpenAPI, quali sono i tre campi principali di livello radice di una specifica minima?
- A) `swagger`, `routes`, `schemas`
- B) `openapi`, `info`, `paths`
- C) `version`, `endpoints`, `controllers`
- D) `api`, `host`, `methods`

**Risposta:** B) `openapi`, `info`, `paths`.

**30.** Quale modifica a una REST API esistente rappresenta un **breaking change** che richiede strategie di versionamento?
- A) Aggiungere un nuovo campo opzionale nel JSON di risposta.
- B) Aggiungere un nuovo endpoint `GET /v1/stats`.
- C) Rinominare un campo esistente nel JSON di risposta o cambiare lo status code atteso da `200` a `201`.
- D) Aggiungere l'header `Deprecation: true` alla risposta.

**Risposta:** C).

**31.** Nella OWASP API Security Top 10, cosa indica la vulnerabilità **BOLA** (*Broken Object Level Authorization*)?
- A) Un utente autenticato può accedere o modificare/eliminare risorse appartenenti a un altro utente semplicemente cambiando l'ID nell'URL (es. `DELETE /todos/42`), perché l'endpoint non verifica la proprietà della risorsa.
- B) Il server non utilizza HTTPS.
- C) La password viene salvata nel `localStorage`.
- D) L'API non espone una documentazione OpenAPI.

**Risposta:** A).

**32.** Quali header HTTP si usano per comunicare ai client che una versione di API sta per essere dismessa e la data esatta di rimozione?
- A) `Cache-Control` e `Vary`
- B) `Deprecation` e `Sunset`
- C) `Authorization` e `Origin`
- D) `X-RateLimit` e `Retry-After`

**Risposta:** B) `Deprecation` e `Sunset` (accompagnati tipicamente da un header `Link` verso la guida di migrazione).

---

### Parte IX–X: TypeScript, Frontend Tooling e SPA

**33.** Qual è l'output in console compilando ed eseguendo (in JS) il seguente codice TypeScript?

```typescript
let x: any = "Hello";
console.log(typeof x);
```
- A) `"any"`
- B) `"string"`
- C) `"undefined"`
- D) Non compila con `tsc`.

**Risposta:** B) `"string"` (`typeof` viene valutato a runtime dal motore JavaScript, quando le annotazioni di tipo TypeScript sono già state rimosse).

**34.** Qual è la differenza tra `any` e `unknown` in TypeScript?
- A) Su `any` il compilatore disabilita qualsiasi controllo di tipo; su `unknown` non è possibile eseguire operazioni o accedere a proprietà finché il tipo non viene ristretto (*narrowing*) o forzato con una type assertion.
- B) `unknown` non può mai ricevere valori primitivi.
- C) `any` genera sempre un errore a runtime, `unknown` mai.
- D) Sono identici in `strict` mode.

**Risposta:** A).

**35.** Si consideri il seguente codice TypeScript. Cosa succede in fase di compilazione?

```typescript
interface Person { name: string; age: number; }
type Pet = { name: string; age: number; };

function greet(p: Person) { console.log(p.name); }
const dog: Pet = { name: "Rex", age: 4 };
greet(dog);
```
- A) Errore di compilazione perché `Pet` non implementa `Person`.
- B) Compila senza errori grazie al **typing strutturale** di TypeScript.
- C) Compila ma lancia un `TypeError` a runtime.
- D) Errore di compilazione perché `type` e `interface` non sono compatibili.

**Risposta:** B) Compila senza errori perché TypeScript usa il typing strutturale (conta la forma delle proprietà, non il nome del tipo).

**36.** Qual è la differenza strutturale principale tra `type` alias e `interface` per definire un object type?
- A) Solo i `type` possono definire proprietà opzionali.
- B) Le `interface` possono essere riaperte ed estese con successive dichiarazioni aventi lo stesso nome, mentre i `type` alias non possono essere ridichiarati.
- C) Le `interface` esistono anche a runtime in JavaScript.
- D) I `type` non supportano i generics.

**Risposta:** B).

**37.** Cosa fa il seguente codice TypeScript in fase di compilazione (`tsc` in strict mode)?

```typescript
function printUpper(x: number | string) {
  return x.toUpperCase();
}
```
- A) Compila correttamente.
- B) Non compila perché `toUpperCase` non esiste su `number` (manca il type narrowing, es. `if (typeof x === "string")`).
- C) Compila ma restituisce `undefined` se `x` è un numero.
- D) Converte automaticamente `number` in `string`.

**Risposta:** B).

**38.** A cosa serve la tecnica del **tree shaking** eseguita da bundler moderni come Vite/Rollup?
- A) A comprimere le immagini PNG nella cartella `public`.
- B) A eliminare dal bundle finale il codice esportato dai moduli che non viene mai importato/utilizzato dall'applicazione (*dead code elimination*).
- C) A rinominare i file CSS con un hash casuale.
- D) A trasformare Sass in CSS.

**Risposta:** B).

**39.** A cosa serve il **filename fingerprinting** (es. `index-v5kLGx6_.js`) prodotto da `vite build`?
- A) A cifrare il codice JavaScript affinché non sia leggibile nei DevTools.
- B) A evitare problemi di *cache staleness*: cambiando l'hash nel nome del file a ogni modifica, i browser scaricano sempre la nuova versione anziché riusare una vecchia copia in cache.
- C) A ridurre la dimensione del bundle tramite tree shaking.
- D) A permettere il client-side routing senza server.

**Risposta:** B).

**40.** In una Single Page Application implementata in JavaScript vanilla, quali API/eventi del browser permettono di aggiornare l'URL senza ricaricare la pagina e di reagire alla pressione del tasto "Indietro"?
- A) `location.reload()` e `DOMContentLoaded`
- B) `history.pushState()` e l'evento `popstate` su `window`
- C) `localStorage.setItem()` e `hashchange`
- D) `fetch()` e `click`

**Risposta:** B) `history.pushState()` e l'evento `popstate`.

---

### Parte XI: Angular

**41.** Quali comandi della CLI di Angular avviano il server di sviluppo locale e generano un nuovo componente?
- A) `ng run` e `ng add component`
- B) `ng serve` e `ng generate component <nome>` (o `ng g c <nome>`)
- C) `ng build` e `ng new component <nome>`
- D) `ng start` e `ng create component <nome>`

**Risposta:** B).

**42.** Dato `const count = signal(0);` in un componente Angular, quale espressione legge il valore corrente del signal e quale lo incrementa di 1?
- A) `count.value` e `count++`
- B) `count()` e `count.update(n => n + 1)` (oppure `count.set(count() + 1)`)
- C) `count.get()` e `count = count + 1`
- D) `count()` e `computed(() => count() + 1)`

**Risposta:** B) (`computed()` crea un signal derivato read-only, non modifica `count`).

**43.** In Angular 22, come si dichiara un input di un componente padre-figlio basato su signal e come lo si lega nel template del padre passando un oggetto (non una stringa)?
- A) `@Input() item` e `item="{{obj}}"`
- B) `item = input<Todo>()` e `[item]="obj"` (property binding con parentesi quadre)
- C) `item = output<Todo>()` e `(item)="obj"`
- D) `item = signal()` e `[(item)]="obj"`

**Risposta:** B) (`{{...}}` converte sempre in stringa; per passare oggetti/array o signal serve il property binding `[...]`).

**44.** Nel template Angular, a cosa serve la clausola `track` dentro il blocco `@for (item of items(); track item.id)`?
- A) A ordinare alfabeticamente gli elementi della lista.
- B) A identificare univocamente ciascun elemento della collezione così che Angular aggiorni solo i nodi DOM effettivamente modificati.
- C) A filtrare gli elementi nulli dall'array.
- D) A gestire il caso di lista vuota (compito invece di `@empty`).

**Risposta:** B).

**45.** In un template Angular di una SPA, perché sui link di navigazione interna si usa la direttiva `routerLink` invece del classico attributo `href`?
- A) Perché `href` non è supportato nei browser moderni dentro i componenti.
- B) Perché `href` scatenerebbe una nuova richiesta HTTP con ricaricamento completo dell'intera pagina, perdendo lo stato della SPA; `routerLink` intercetta il click e delega il cambio vista al Router Angular.
- C) Perché `routerLink` applica automaticamente stili CSS al link.
- D) Perché `href` funziona solo per link esterni con `target="_blank"`.

**Risposta:** B).

**46.** Quale differenza intercorre tra il nuovo decoratore `@Service()` introdotto in Angular 22 e `@Injectable()`?
- A) `@Service()` fornisce automaticamente il servizio nel root injector come singleton di default (e supporta `inject()`), mentre `@Injectable()` richiede `providedIn: 'root'` o la registrazione manuale in `providers` (ed è generato con `--injectable`).
- B) `@Injectable()` è stato rimosso in Angular 22.
- C) `@Service()` non supporta il tree-shaking.
- D) `@Service()` può essere usato solo con template HTML propri.

**Risposta:** A).

**47.** Cosa contraddistingue i **Signal Forms** (stabili in Angular 22) rispetto ai Template-driven forms (`[(ngModel)]`) e ai Reactive forms (`FormGroup`)?
- A) Non supportano la validazione dei campi.
- B) Sono costruiti attorno a un modello dati basato su signal scrivibili tramite la funzione `form()` e collegati al DOM con la direttiva `FormField`, sincronizzando reattivamente valori e stato.
- C) Richiedono l'uso obbligatorio di `Zone.js`.
- D) Funzionano solo con richieste `XMLHttpRequest`.

**Risposta:** B).

**48.** In Angular 22, qual è la strategia di *change detection* di default e su cosa si basa il modello **zoneless**?
- A) Strategia `Eager` basata su `Zone.js` che controlla tutto l'albero a ogni evento asincrono.
- B) Strategia `OnPush` senza `Zone.js`: Angular schedula il controllo solo su notifiche esplicite (aggiornamenti di signal letti nel template, eventi del template, modifiche agli input o richieste esplicite).
- C) Controllo periodico tramite `setInterval`.
- D) Ricaricamento completo del componente radice.

**Risposta:** B).

---

### Parte XII–XIII: UI/UX, Sicurezza e Testing

**49.** Nella teoria della percezione visiva e dei colori per UI, quale affermazione è corretta?
- A) I bastoncini (*rods*) sono responsabili della percezione dettagliata dei colori ad alta luminosità.
- B) I bordi blu sono i più facili da mettere a fuoco per l'occhio umano.
- C) La regola pratica **60-30-10** suggerisce il 60% di colore primario, il 30% di secondario e il 10% di colore di accento; in generale un'interfaccia dovrebbe usare al massimo 6 colori.
- D) Il modello CMYK è il modello additivo usato dagli schermi.

**Risposta:** C) (i coni percepiscono i colori, i bastoncini intensità/movimento; i bordi blu e i colori molto saturi affaticano la messa a fuoco; RGB è additivo per schermi, CMYK sottrattivo per stampa) [397–400].

**50.** Che cos'è il **Word Superiority Effect** e quale implicazione pratica ha nella tipografia delle UI?
- A) Gli utenti leggono più velocemente le parole in MAIUSCOLO perché ogni lettera è più grande.
- B) I lettori riconoscono spesso una parola dalla sua forma complessiva prima delle singole lettere; per testi lunghi conviene evitare il tutto maiuscolo perché rende le forme delle parole meno distintive.
- C) I font *serif* sono sempre più leggibili dei *sans-serif* sugli schermi a bassa risoluzione.
- D) I font decorativi come Papyrus migliorano la leggibilità per utenti dislessici.

**Risposta:** B).

**51.** Secondo la psicologia della Gestalt, cosa accade quando elementi dello stesso colore o vicini tra loro vengono collegati visivamente da una linea (*connectedness*)?
- A) La *connectedness* è il principio più debole e viene sempre sovrascritta dalla prossimità.
- B) La *connectedness* tende a prevalere su prossimità e similarità, facendo percepire gli elementi collegati come appartenenti allo stesso gruppo.
- C) L'utente percepisce unicamente gli elementi racchiusi in una regione con sfondo colorato.
- D) Genera automaticamente uno Z-pattern di lettura.

**Risposta:** B).

**52.** Quali principi dell'HCI corrispondono rispettivamente al **Labor Perception Bias** e al **Curb-Cut Effect**?
- A) Il primo indica che gli utenti rifiutano interfacce con animazioni; il secondo indica che l'accessibilità peggiora l'usabilità per gli utenti normodotati.
- B) Il *Labor Perception Bias* indica che per operazioni critiche (es. pagamenti, backup) una schermata di attesa esplicita può aumentare la fiducia e il valore percepito rispetto a una risposta istantanea; il *Curb-Cut Effect* indica che accorgimenti progettati per l'accessibilità (es. alto contrasto) migliorano l'esperienza per tutti gli utenti.
- C) Entrambi riguardano esclusivamente i messaggi di errore a più livelli.
- D) Sono due regole della specifica CSS Grid.

**Risposta:** B) [114, 115, 513–519].

**53.** Secondo la classificazione di Norman, qual è la differenza tra uno **slip** e un **mistake**?
- A) Uno *slip* è un errore di esecuzione (l'intenzione è corretta ma si compie un'azione sbagliata, es. misclick o svista automatica); un *mistake* deriva da un modello mentale errato o da una pianificazione sbagliata dell'obiettivo.
- B) Un *mistake* si previene solo con il tasto Annulla, uno *slip* non è prevenibile.
- C) Sono sinonimi esatti.
- D) Gli *slip* riguardano solo gli sviluppatori, i *mistake* solo gli utenti finali.

**Risposta:** A).

**54.** Rispetto alla pagina `http://store.webtech.com/cat/index.html`, quale dei seguenti URL appartiene alla **stessa origine** secondo la *Same-Origin Policy* (SOP)?
- A) `https://store.webtech.com/cat/index.html`
- B) `[suspicious link removed]`
- C) `[suspicious link removed]`
- D) `http://course.webtech.com/cat/index.html`

**Risposta:** B) `[suspicious link removed]` (stesso protocollo `http`, stesso host `store.webtech.com`, stessa porta di default `80`; cambia solo il path).

**55.** Cosa comporta usare `DomSanitizer.bypassSecurityTrustHtml(value)` in Angular su un parametro proveniente da input utente non fidato?
- A) Attiva una doppia sanificazione automatica.
- B) Disattiva le contromisure predefinite di Angular contro XSS per quel valore, esponendo l'applicazione all'esecuzione di codice JavaScript malevolo.
- C) Risolve automaticamente gli errori CORS.
- D) Impedisce gli attacchi SQL Injection.

**Risposta:** B).

**56.** Nello unit testing di Angular con Jasmine, a cosa servono `TestBed` e uno `Spy` (es. `jasmine.createSpyObj`)?
- A) `TestBed` avvia un browser reale per test E2E; `Spy` registra le azioni dell'utente (Capture & Replay).
- B) `TestBed` configura l'ambiente di testing e il sistema di Dependency Injection per l'unità sotto test; uno `Spy` sostituisce una dipendenza reale (es. un servizio REST) restituendo valori controllati per isolare l'unità.
- C) `Spy` calcola le metriche di code coverage nella cartella `/coverage`.
- D) `TestBed` sostituisce il compilatore TypeScript `tsc`.

**Risposta:** B) [847–850].

**57.** Come garantisce **isolamento** tra i test End-to-End il framework Playwright?
- A) Riutilizzando sempre gli stessi cookie e `localStorage` tra un test e il successivo.
- B) Eseguendo ogni test in un nuovo `BrowserContext` pulito (analogo a un profilo in incognito indipendente) tramite le *Test Fixtures*.
- C) Disabilitando l'esecuzione asincrona di JavaScript.
- D) Usando esclusivamente locator basati su coordinate assolute `(x, y)`.

**Risposta:** B).

---

## Domande a risposta aperta

*(Risposte sintetiche di ~5 righe con linguaggio tecnico preciso e motivazione esplicita.)*

**58.** Che cos'è la *content negotiation* in HTTP, come influisce sul caching condiviso e quale ruolo svolge l'header `Vary`?

**Risposta:** La *content negotiation* consente al client di esprimere preferenze sulla rappresentazione di una risorsa (lingua, formato, compressione) tramite header come `Accept`, `Accept-Language` e `Accept-Encoding` (con eventuali fattori di qualità `q`). Poiché per lo stesso URL e metodo possono esistere varianti diverse (es. risposta compressa vs non compressa, o `it` vs `en`), una cache condivisa rischierebbe di servire la variante errata a un client successivo. Per evitarlo, il server include nella risposta l'header `Vary` elencando gli header di richiesta che influenzano il risultato: la cache potrà riutilizzare la risposta memorizzata solo se la nuova richiesta combacia anche sui valori di tali header.

**59.** Quali sono le differenze principali tra HTTP/1.1, HTTP/2 e HTTP/3 in termini di efficienza e gestione delle connessioni?

**Risposta:** In HTTP/1.1 una singola connessione TCP gestisce le richieste in modo seriale (costringendo i browser ad aprire più connessioni parallele per caricare tutti gli asset di una pagina). HTTP/2 risolve questo limite introducendo frame binari e *multiplexing* di più stream indipendenti su un'unica connessione TCP, ma eredita il problema del *TCP Head-of-Line blocking*: la perdita di un pacchetto TCP blocca la consegna di tutti gli stream. HTTP/3 supera anche questo collo di bottiglia trasportando HTTP su QUIC (basato su UDP), che offre stream realmente indipendenti a livello di trasporto, controllo della congestione e handshake TLS 1.3 integrato.

**60.** Come funziona il meccanismo CGI (*Common Gateway Interface*) per la generazione dinamica di pagine web e quali sono i suoi limiti principali rispetto agli approcci server-side moderni?

**Risposta:** Nel modello CGI il web server riceve la richiesta HTTP e avvia un nuovo processo per eseguire uno script o programma esterno, passandogli i metadati (metodo, path, query string, header) tramite variabili d'ambiente e l'eventuale body tramite `stdin`; il programma produce su `stdout` gli header e il corpo della risposta HTTP. Il limite principale è prestazionale e di scalabilità: creare e terminare un processo separato per ogni singola richiesta introduce un elevato overhead di memoria e CPU sotto carico.

**61.** Spiegare cos'è un CMS, la differenza tra CMS tradizionali, headless e decoupled, e indicare quando l'uso di un CMS risulta inefficiente.

**Risposta:** Un CMS (*Content Management System*) è una piattaforma che permette di creare, gestire e pubblicare contenuti senza sviluppare l'applicazione da zero. Un CMS tradizionale (es. WordPress) accoppia backend, gestione dati e rendering HTML in un unico sistema; un CMS *headless* (es. Strapi) espone i soli contenuti tramite API (REST o GraphQL) lasciando la presentazione a frontend indipendenti; un CMS *decoupled* separa la gestione dal frontend offrendo comunque un livello di presentazione opzionale. Un CMS diventa inefficiente quando l'applicazione ha requisiti o modelli di dominio complessi e non standard (non riconducibili a semplici articoli/CRUD), poiché richiede pesanti personalizzazioni e plugin risultando più costoso di uno sviluppo ad hoc.

**62.** Quali limiti delle API REST risolve GraphQL e che cos'è un generatore automatico di siti statici?

**Risposta:** Nelle API REST ogni endpoint restituisce una struttura fissa di dati, causando spesso *over-fetching* (il server invia campi non necessari alla vista) o *under-fetching* (il client deve effettuare più richieste ad endpoint diversi per raccogliere dati correlati). GraphQL risolve entrambi i problemi consentendo al client di specificare in un'unica query esattamente i campi e le relazioni desiderate. Un generatore automatico di siti statici (es. Hugo) trasforma a build-time sorgenti testuali (come file Markdown) e template in un insieme di file HTML/CSS/JS puramente statici, pronti per essere serviti direttamente da un web server senza esecuzione di codice o query a runtime.

**63.** Perché Angular utilizza gli `Observable` (RxJS) in `HttpClient` invece delle `Promise`, e qual è la differenza principale tra i due costrutti?

**Risposta:** Una `Promise` rappresenta un singolo valore (o errore) asincrono futuro e si risolve o rigetta una sola volta; un `Observable` modella invece uno stream asincrono capace di emettere zero, uno o più valori nel tempo fino al completamento (`complete`) o a un errore (`error`), gestiti iscrivendosi tramite `subscribe({ next, error, complete })`. Inoltre gli Observable sono lazy (non partono finché non avviene la `subscribe`) e offrono maggiore flessibilità per gestire retry di richieste HTTP, emissioni parziali e flussi di eventi rispetto alle Promise.

**64.** Come funziona il change detection *zoneless* con i `signal` in Angular 22 e quale vantaggio offre rispetto all'approccio tradizionale?

**Risposta:** Nel modello tradizionale Angular usava `Zone.js` per intercettare qualunque operazione asincrona e attraversare l'albero dei componenti verificando possibili modifiche allo stato. Da Angular 21/22 il change detection *zoneless* (abbinato alla strategia `OnPush` di default) elimina `Zone.js` e schedula l'aggiornamento della vista solo a fronte di notifiche esplicite: lettura di `signal` aggiornati nel template, eventi del DOM, variazione di `input()` o richieste esplicite. Poiché i signal tracciano con precisione quali template dipendono da ciascun dato, Angular può saltare interi sottoalberi invariati e aggiornare in modo puntuale solo le parti del DOM interessate.

**65.** Che differenza c'è tra **Same-Origin Policy (SOP)** e **CORS**, e come collaborano lato browser e server?

**Risposta:** La *Same-Origin Policy* è il meccanismo di sicurezza predefinito dei browser che impedisce a script eseguiti su un'origine (combinazione di protocollo, host e porta) di leggere risposte provenienti da un'origine diversa tramite `fetch()` o `XMLHttpRequest`. Il *CORS* (*Cross-Origin Resource Sharing*) è il meccanismo header-based con cui un server può derogare esplicitamente alla SOP: il browser allega l'header `Origin` alla richiesta cross-origin e consente l'accesso ai dati al codice client solo se il server risponde con `Access-Control-Allow-Origin` compatibile con quell'origine (o `*`).

**66.** Nel contesto del testing Web, spiegare la differenza tra **verifica statica e dinamica**, e tra **flakiness** e **fragilità** nei test End-to-End.

**Risposta:** La verifica statica analizza il codice senza eseguirlo (es. code review, taint analysis, model checking), mentre la verifica dinamica richiede l'esecuzione del programma su casi di test (testing). Nei test E2E, la *fragilità* indica il fallimento dei test a seguito di piccole modifiche legittime alla UI (ad esempio cambio di classi CSS o struttura del DOM) quando si usano locator troppo rigidi; la *flakiness* indica invece un comportamento non deterministico per cui lo stesso test passa o fallisce a parità di codice e applicazione, tipicamente a causa di tempi variabili di caricamento o richieste asincrone non gestite con opportune strategie di attesa.

**67.** Che cos'è la **consistenza interna ed esterna** nella progettazione delle interfacce utente e perché riduce il carico cognitivo dell'utente?

**Risposta:** La *consistenza interna* richiede che all'interno dello stesso prodotto elementi, colori, etichette e sequenze d'azione analoghe abbiano aspetto, posizione e comportamento uniformi in tutte le schermate (es. tutti i pulsanti di annullamento rossi e nella stessa posizione) [128–130]. La *consistenza esterna* richiede di rispettare le convenzioni consolidate del dominio o della piattaforma (es. barra di ricerca in alto in un e-commerce). Entrambe riducono il carico sulla memoria a breve termine perché consentono all'utente di **riconoscere** i controlli e trasferire conoscenze già acquisite anziché dover **ricordare** ogni volta dove si trovano e come funzionano le azioni.

