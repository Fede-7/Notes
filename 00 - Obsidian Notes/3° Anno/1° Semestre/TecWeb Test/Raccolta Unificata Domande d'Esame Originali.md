# Raccolta Unificata Domande d'Esame — Tecnologie Web

Questa raccolta riunisce tutte le domande tratte dalle prove facsimile e sample (`facsimile-prima-intercorso.pdf`, `4_5908776651604367175.pdf`, `prova-scritta-sample.pdf`), dalla prima prova intercorso (`MinerU_markdown_domande_risposte_web_aggiornato`) e dalle esercitazioni svolte a lezione, organizzate secondo la struttura della prima prova intercorso e prive di duplicati esatti.

## Domande a risposta multipla

I quesiti seguenti coprono analisi di frammenti di codice e domande teoriche a scelta multipla (ricordando che all'esame ogni domanda multipla può ammettere una o più risposte corrette).

**1.** Una risposta DNS ha codice `NXDOMAIN`. Che cosa indica?

Risposta: Indica che il nome di dominio non esiste.

**2.** Il nome di dominio `host.foo.org` esiste nel Domain Name System, ma non ha alcun record di tipo `AAAA` associato. Quale risposta viene restituita da una query DNS che richiede un record `AAAA`?

Risposta: Una risposta `NOERROR` senza record `AAAA` (nota anche come risposta `NODATA`).

**3.** Quale descrizione rappresenta correttamente una query DNS ricorsiva (e cosa la distingue da una query iterativa)?

Risposta: Nella query ricorsiva (tipicamente inviata dallo stub resolver al recursive resolver), il server interpellato si fa carico di ottenere e restituire la risposta finale (il record richiesto oppure un errore); nella query iterativa, invece, ciascun server DNS interpellato lungo la gerarchia restituisce la migliore risposta parziale di cui dispone (ad esempio il riferimento ai name server autorevoli del livello successivo).

**4.** Qual è il significato degli status code della famiglia 400 di HTTP?

- A) Errore nella trasmissione dei dati.
- B) Errore nella richiesta.
- C) Errore nella connessione.
- D) Errore nel processamento della richiesta.

Risposta: B) Errore nella richiesta (indica un errore lato client, ad esempio richiesta malformata o risorsa non trovata).

**5.** Qual è il significato degli status code HTTP della famiglia 300 e della famiglia 500?

Risposta: La famiglia 300 indica un reindirizzamento (`Redirect`); la famiglia 500 indica un errore nel processamento della richiesta lato server (ad esempio `500 Internal Server Error`).

**6.** Quali metodi HTTP sono definiti *safe*?

Risposta: I metodi che non modificano lo stato della risorsa sul server, principalmente `GET` e `HEAD` (oltre a `OPTIONS` e `TRACE`).

**7.** Qual è il significato della direttiva `Cache-Control: no-cache`?

Risposta: La risposta memorizzata nella cache non può essere riutilizzata per soddisfare richieste successive senza prima essere rivalidata con il server di origine.

**8.** Quale direttiva vieta a una cache di memorizzare qualsiasi parte della risposta (né richiesta né risposta)?

Risposta: `no-store`.

**9.** Quale coppia di header permette una validazione condizionale HTTP basata sulla data di ultima modifica?

Risposta: `Last-Modified` (nella risposta del server) e `If-Modified-Since` (nella richiesta condizionale successiva del client o della cache, a cui il server risponde `304 Not Modified` se la risorsa non è cambiata).

**10.** Qual è lo scopo principale dell'attributo `alt` in un'immagine HTML?

Risposta: Fornire un testo alternativo per l'immagine (fondamentale per l'accessibilità e mostrato quando l'immagine non può essere caricata).

**11.** Quale comportamento ha uno script esterno con attributo `defer`?

Risposta: Viene scaricato in parallelo senza bloccare il parsing HTML ed eseguito soltanto dopo il completamento del parsing del documento (prima dell'evento `DOMContentLoaded`), rispettando l'ordine di apparizione.

**12.** Quale affermazione è corretta per uno `<script>` esterno con attributo `async`?

Risposta: Viene scaricato in parallelo senza bloccare il parsing HTML ed eseguito immediatamente appena completato il download (interrompendo temporaneamente il parsing), senza garantire l'ordine di esecuzione rispetto ad altri script.

**13.** Dato un `<form>` contenente più `<input>` — uno con `name="x" value="n"`, uno senza attributo `name`, due checkbox con lo stesso `name` di cui una sola `checked`, e un input con `name` e attributo `disabled` — quali controlli risultano *successful* alla sottomissione?

Risposta: Risultano *successful* soltanto il primo `<input>` (`name="x"`) e la checkbox selezionata (`checked`). L'input privo di `name`, la checkbox non selezionata e l'input con attributo `disabled` non vengono inviati.

**14.** Quale dei seguenti selettori CSS seleziona tutti i link contenuti in `<li>` di posto *pari* in una lista non ordinata con classe `lst`?

- A) `a li:even-child ul .lst`
- B) `ol.lst li:even-child a`
- C) `ol.lst li:nth-child(even) a`
- D) `ul.lst li:nth-child(even) a`
- E) `ul.lst::nth-child(even) a`
- F) `ul.lst::nth-child(2) a`

Risposta: D) `ul.lst li:nth-child(even) a`.

**15.** Si consideri il seguente insieme di regole CSS incluse in un singolo foglio di stile importato nella pagina web il cui `<body>` è riportato di seguito. Qual è il colore finale dell’elemento `h1`?

```css
.f { color: yellow; }
#g { color: blue; }
div h1 { color: pink !important; }
h1 .f { color: green !important; }
#cont h1.f { color: black; }
```

```html
<body><div id="cont">
<h1 class="f" id="g" style="color: red;">
Hi!
</h1>
</div></body>
```

- A) Green
- B) Red
- C) Black
- D) Blue
- E) Yellow
- F) Pink

Risposta: F) Pink, perché la regola `div h1` si applica all'elemento e ha dichiarazione `!important` (mentre `h1 .f` cerca un discendente di `h1` con classe `.f` e quindi non si applica), prevalendo sullo stile inline `style="color: red;"` privo di `!important`.

**16.** Dato il seguente foglio di stile CSS con la pseudo-classe `:where()`, qual è il colore applicato al testo e quali regole si applicano?

```css
#target {
    color: blue;
}
:where(#container #target) {
    color: red;
}
```

Risposta: Si applicano entrambe le regole, ma poiché `:where()` azzera la specificità del suo contenuto `(0,0,0)`, vince la prima regola `(1,0,0)` e il colore applicato è blu.

**17.** Variante CSS (`:is()` al posto di `:where()`): dato lo stesso foglio di stile con la pseudo-classe `:is()`, qual è il colore applicato al testo?

```css
#target {
    color: blue;
}
:is(#container #target) {
    color: red;
}
```

Risposta: Rosso, perché `:is()` assume la specificità massima del suo argomento `(2,0,0)`, superando la prima regola `(1,0,0)`.

**18.** Dato un paragrafo `<p id="notice" class="alert">` con una regola su `:is(.alert, #other)` e una su `#notice`, oppure un `<p>` contenuto in `<div class="panel">` con `:is(.panel, :where(#ghost)) p` e `.panel p`, come si risolvono specificità e colore finale?

Risposta: Nel primo caso `:is(.alert, #other)` assume la specificità massima tra i suoi argomenti (`#other`, cioè `(1,0,0)`), pareggiando con `#notice` `(1,0,0)` e lasciando vincere la regola che appare per ultima nell'ordine del foglio di stile. Nel secondo caso `:where(#ghost)` vale `(0,0,0)`, quindi `:is(.panel, :where(#ghost)) p` ha specificità `(0,1,1)`, pareggia con `.panel p` `(0,1,1)` e vince la regola che appare per ultima.

**19.** Negli esercizi di Cascade su `<h1>` (con selettori `#x .w`, `.y #z`, `div.y`, `h1.w`) e su `<a>` (con combinatori `>` vs `+` per fratelli adiacenti, attributo `href^="..."` / `href$="..."` e classe `.k`), come si individua il colore finale?

Risposta: Si verifica prima quali selettori corrispondono all'elemento target (scartando quelli con combinatori non soddisfatti, come `+` per un fratello inesistente), poi si confrontano origine-importanza, layer, specificità `(A,B,C)` e infine l'ordine di apparizione a parità di specificità.

**20.** Si consideri il seguente frammento di codice JavaScript (si assuma la presenza di `"use strict;"`).

```javascript
console.log(x);
if (true) {
    console.log(x);
    let x;
    console.log(x);
}
```

Con riferimento al ciclo di vita di una variabile dichiarata con `let`, indicare quali delle seguenti affermazioni sono **vere**:

- A) In Linea 5, `x` ha valore `null`.
- B) In Linea 3, `x` è inizializzata a `undefined`.
- C) In Linea 3, `x` è dichiarata ma non inizializzata.
- D) In Linea 5, `x` ha valore `undefined`.
- E) Il codice esegue senza sollevare errori.
- F) In Linea 1, `x` è inizializzata ma non dichiarata.

Risposta: C) In Linea 3, `x` è dichiarata ma non inizializzata (a causa dell'hoisting della sola dichiarazione nel blocco e della Temporal Dead Zone) e D) In Linea 5, `x` ha valore `undefined` (ipotizzando l'esecuzione della sola sezione interna al blocco). In realtà, eseguendo dall'inizio, la Linea 1 solleva un `ReferenceError` perché `x` non è definita nello scope esterno.

**21.** Quali dei seguenti **non** sono tipi di dato primitivi in JavaScript?

- A) `array`
- B) `string`
- C) `Promise`
- D) `boolean`
- E) `float`
- F) `number`

Risposta: A) `array`, C) `Promise`, E) `float` (`array` e `Promise` sono oggetti, mentre `float` non esiste come tipo in JavaScript, dove i numeri sono rappresentati da `number`).

**22.** Qual è il risultato dell’esecuzione del seguente frammento? Si assuma la presenza di `"use strict;"`.

```javascript
try { console.log("A"); x = 1; console.log(x); }
catch(e) { console.log("X"); } finally { console.log("Z"); }
```

- A) `A, X, Z.`
- B) `A, 1, Z.`
- C) Il codice lancia un `ReferenceError`, senza altro output.
- D) `X, Z.`

Risposta: A) `A, X, Z.` (stampa `"A"`, poi l'assegnamento a `x` non dichiarata in strict mode solleva `ReferenceError` catturato dal blocco `catch` che stampa `"X"`, infine `finally` stampa `"Z"`).

**23.** Qual è il risultato dell’esecuzione di un frammento di codice JavaScript con hoisting di funzione (`function f()`) rispetto alla variante con `let f = () => ...`?

Risposta: Con una `function f() { ... }` dichiarata dopo la chiamata `f()`, il codice funziona perché sia la dichiarazione sia l'inizializzazione vengono spostate all'inizio dello scope (hoisting completo). Se invece si usa `let f = () => { ... }`, la chiamata precedente alla dichiarazione solleva un `ReferenceError` perché la variabile è in Temporal Dead Zone.

**24.** Qual è il risultato dell’esecuzione di un frammento in `"use strict;"` con `const person = { ... }` e l'invocazione di una proprietà `greet` non ancora definita prima della sua assegnazione?

Risposta: Solleva un `TypeError`, perché si sta tentando di invocare come funzione una proprietà che al momento della chiamata vale `undefined`.

**25.** Qual è l'output del seguente codice JavaScript (con arrow function)?

```javascript
"use strict";

const obj = {
    x: "a",
    f() {
        return () => {
            console.log(this.x);
        };
    }
};

obj.f()();
```

Risposta: `"a"`, perché l'arrow function eredita lessicalmente il `this` di `f()` (che è `obj`).

**26.** Variante `this` (funzione anonima tradizionale): qual è l'output se si sostituisce l'arrow function con una funzione anonima tradizionale?

```javascript
"use strict";

const obj = {
    x: "a",
    f() {
        return function () {
            console.log(this?.x); // Senza "?." genera TypeError
        };
    }
};

obj.f()();
```

Risposta: Genera un `TypeError` (o stampa `undefined` se è presente l'operatore `?.`), perché invocando la funzione senza contesto in strict mode il suo `this` è `undefined`.

**27.** Qual è il comportamento di un frammento JavaScript con closure `counter` (`const c = counter()` con variabile interna `n = 0`)?

Risposta: Creando una closure `const c = counter()` con variabile interna `n = 0` incrementata a ogni invocazione di `c()`, ogni chiamata mantiene e aggiorna lo stato privato `n` conservato nello scope lessicale della closure.

**28.** Qual è il risultato dell’esecuzione del seguente frammento? Si assuma la presenza di `"use strict;"`.

```javascript
let x = { a: "A", b: "B" }; let y = { c: "C" };
y.__proto__ = x; y.a = "Y";
console.log(y.a + " - " + x.a + " - " + y.b);
```

- A) Viene stampata la stringa `Y - A - B`;
- B) Viene stampata la stringa `Y - A - undefined`;
- C) Viene stampata la stringa `Y - Y - B`;
- D) Viene stampata la stringa `Y - Y - undefined`;

Risposta: A) Viene stampata la stringa `Y - A - B` (`y.a` legge la proprietà propria `"Y"` su `y`, `x.a` resta `"A"`, e `y.b` risale la catena dei prototipi trovando `"B"` su `x`).

**29.** Dato un costruttore `A`, un oggetto `b` creato alla riga successiva con proprietà `b` e un'istanza `a = new A()` creata dopo la riga 3 (in `"use strict;"`), quale istruzione inserire alla riga 3 affinché `a.b` stampi il valore di `b`?

Risposta: `A.prototype = b;`, così da far puntare il prototipo del costruttore `A` all'oggetto `b` prima che venga eseguita l'istanziazione `new A()`.

**30.** Qual è l'output del seguente codice JavaScript?

```javascript
function A() {}
function B() {}

const x = new B();
B.prototype = A.prototype;
const y = new B();
console.log(x instanceof A);
console.log(x instanceof B);
console.log(y instanceof A);
console.log(y instanceof B);
```

Risposta: `false`, `false`, `true`, `true` (perché `x` punta al vecchio `B.prototype` precedente alla riassegnazione).

**31.** Variante Prototipi (`instanceof`): qual è l'output del seguente codice JavaScript?

```javascript
function A() {}
function B() {}

B.prototype = A.prototype;
const x = new B();
const y = new A();

console.log(x instanceof A);
console.log(x instanceof B);
console.log(y instanceof A);
console.log(y instanceof B);
```

Risposta: `true`, `true`, `true`, `true` (perché `B.prototype` e `A.prototype` coincidono prima della creazione di entrambe le istanze).

**32.** Variante Prototipi (catena con oggetto intermedio `o`): dati `function A() {}`, `function B() {}`, `const o = {}`, con il prototipo di `o` impostato ad `A.prototype`, `B.prototype = o`, `b = new B()` e `a = new A()`, quali sono i risultati di `b instanceof A`, `b instanceof B` e `a instanceof B`?

Risposta: `true` per `b instanceof A` (risalendo da `b` a `o` e poi ad `A.prototype`), `true` per `b instanceof B`, e `false` per `a instanceof B` (perché risalendo da `a` si incontra `A.prototype` e `Object.prototype`, ma non `o`).

**33.** Qual è l'output del seguente codice JavaScript?

```javascript
function F() {}
const x = new F();
F.prototype = { b: 1 };
F.prototype.p = "i";
console.log(F.prototype.p);
console.log(x.p);
```

Risposta: `"i"` e `undefined` (perché `x` punta ancora al vecchio `F.prototype` precedente alla riassegnazione).

**34.** Variante Prototipi (senza l'assegnazione `F.prototype.p = "i"`): qual è l'output del seguente codice?

Risposta: `undefined` (la proprietà `p` non è presente in nessun punto della catena dei prototipi).

**35.** Qual è l’output in console dopo il caricamento completo del documento HTML riportato di seguito?

```html
<!DOCTYPE html>
<html lang="en">
<head>
<title>Web</title>
<meta charset="UTF-8"/> </head>
<body>
<script>
let h = document.head?.children;
console.log(h[1]?.outerHTML);
</script> </body> </html>
```

- A) Stringa contenente whitespace.
- B) `undefined.`
- C) `null.`
- D) Viene lanciato un `TypeError`.
- E) `<meta charset="UTF-8"/>.`
- F) `<title>Web</title>.`

Risposta: E) `<meta charset="UTF-8"/>.` (`document.head.children` contiene solo i nodi elemento: in posizione `0` c'è `<title>Web</title>` e in posizione `1` c'è `<meta charset="UTF-8"/>`).

**36.** Dato un `<div id="d">` contenente un `<button id="b">`, cosa viene stampato al click sul pulsante se entrambi hanno un listener `click` senza `capture: true`, oppure se il listener su `div` usa il terzo argomento `true` (capturing)?

Risposta: Senza capturing, l'evento propaga nella fase di bubbling dal basso verso l'alto, stampando prima il listener di `button` e poi quello di `div`. Se il listener su `div` è registrato con `true` (capturing), viene eseguito in discesa prima di `button`, stampando prima `div` e poi `button`.

**37.** Qual è il risultato dell’esecuzione del seguente frammento? Si assuma la presenza di `"use strict;"`.

```javascript
let prom = new Promise(function(resolve, reject) { setTimeout(() => { resolve("A"); }, 1000); });
prom.finally(value => console.log("B")).then(val => console.log(val))
.catch(value => console.log("X"));
console.log("Done");
```

- A) `Done, X.`
- B) `Done, A, B.`
- C) `A, B, Done.`
- D) `Done, B, A.`
- E) `X, B, Done.`
- F) `B, A, Done.`

Risposta: D) `Done, B, A.` (`console.log("Done")` è sincrono e viene stampato subito; dopo 1 secondo la Promise si risolve con `"A"`, viene eseguito `finally` che stampa `"B"` propagando il valore `"A"` al `then` successivo che stampa `"A"`).

**38.** Qual è l'output del seguente codice JavaScript (con `reject`)?

```javascript
async function f() {
    try {
        const res = await new Promise((resolve, reject) => {
            setTimeout(() => {
                reject("x");
            }, 1000);
        });
        console.log("awaited", res);
    } catch (e) {
        console.log("awaited error", e);
    }
}

f();
console.log("done");
```

Risposta: Stampa prima `done` (in modo sincrono) e dopo 1 secondo `awaited error x`.

**39.** Variante `async`/`await` (con `resolve`): qual è l'output del seguente codice?

```javascript
async function f() {
    try {
        const res = await new Promise((resolve, reject) => {
            setTimeout(() => {
                resolve("x");
            }, 1000);
        });
        console.log("awaited", res);
    } catch (e) {
        console.log("awaited error", e);
    }
}

f();
console.log("done");
```

Risposta: Stampa prima `done` e dopo 1 secondo `awaited x`.

**40.** Che cosa restituisce nell'immediato la chiamata `const x = f();` a una funzione dichiarata `async` che esegue un `await` su un'operazione asincrona?

Risposta: Una `Promise` nello stato `pending` (che verrà risolta o rigettata al completamento del corpo della funzione `async`).

**41.** Quale delle seguenti non è una funzionalità tipicamente inclusa in framework web back-end?

- A) Gestione dei fogli di stile
- B) ORM
- C) Template Rendering
- D) Routing

Risposta: A) Gestione dei fogli di stile.

**42.** Quale protocollo è utilizzato in API RESTful?

- A) HTTP/HTTPS oppure REST
- B) REST
- C) HTTP/HTTPS
- D) JSON

Risposta: C) HTTP/HTTPS.

**43.** Quale delle seguenti è una caratteristica fondamentale di un’architettura RESTful?

- A) Comunicazione stateful (sessioni server-side)
- B) Comunicazione stateless (assenza di sessioni server-side)
- C) Uso di protocolli binari
- D) Presenza di meccanismi di *caching*

Risposta: B) Comunicazione stateless (assenza di sessioni server-side) e D) Presenza di meccanismi di *caching*.

**44.** Si consideri il seguente frammento di codice TypeScript. Quali delle seguenti affermazioni sul codice sono vere?

```typescript
let x = (a: string, b: number) => { return `${a} ${b}`; };
console.log(x("Hello", 42));
x = (a: number, b: number) => { return a + b; };
```

- A) Non compila con `tsc`.
- B) Compila, ma solleva un errore a tempo di esecuzione.
- C) Il JavaScript ottenuto compilando stampa “Hello, 42”.
- D) Compila ma non è eseguibile.

Risposta: A) Non compila con `tsc` (il tipo inferito per `x` alla prima riga è `(a: string, b: number) => string`, quindi la riassegnazione alla riga 3 a una funzione `(a: number, b: number) => number` non è compatibile).

**45.** Che cos’è TypeScript?

- A) Un ambiente di esecuzione per JavaScript
- B) Un framework per lo sviluppo di applicazioni web
- C) Un superset di JavaScript, con supporto a sintassi per tipi
- D) Un subset type-safe di JavaScript

Risposta: C) Un superset di JavaScript, con supporto a sintassi per tipi.

**46.** Cosa si intende per *minification* nello sviluppo front-end?

- A) La combinazione di più file in uno
- B) Compressione dei file statici
- C) Riduzione delle dimensioni di codice CSS/JS a discapito della leggibilità
- D) Split di file in più file di dimensioni minori

Risposta: C) Riduzione delle dimensioni di codice CSS/JS a discapito della leggibilità.

**47.** Quali delle seguenti affermazioni su una Single Page Application è **vera**?

- A) Carica una singola pagina e ne aggiorna il contenuto
- B) Carica nuove pagine web ogni volta che l’utente naviga
- C) Funziona solo su dispositivi mobili
- D) Semplifica il supporto per browser meno recenti

Risposta: A) Carica una singola pagina e ne aggiorna il contenuto.

**48.** Quale decoratore viene utilizzato per definire un componente in Angular?

- A) `@Input` oppure `@Output`
- B) `@Component`
- C) `@Directive`
- D) `@Class`

Risposta: B) `@Component`.

---

## Domande a risposta aperta

I quesiti seguenti richiedono risposte sintetiche (circa 5 righe all'esame) formulate con linguaggio tecnico preciso e motivazione esplicita.

**49.** Quali sono le possibili origini di regole CSS nello step di analisi dei bucket di origine-importanza nell’algoritmo cascade di risoluzione dei conflitti?

Risposta: Nell'algoritmo Cascade le regole possono provenire da tre origini principali: User-Agent (stili di default del browser), User (preferenze o fogli di stile locali dell'utente) e Author (stili definiti dallo sviluppatore della pagina). Ciascuna origine è suddivisa in dichiarazioni normali e dichiarazioni `!important` (con ordine di precedenza crescente per le normali da User-Agent a User fino ad Author, e ordine inverso per le `!important`, oltre alle regole di animazioni e transizioni).

**50.** Come le pseudo-classi `:is()` e `:where()` contribuiscono alla specificità di un selettore CSS?

Risposta: Entrambe accettano una lista di selettori come argomento, ma gestiscono la specificità in modo opposto: `:is()` assume la specificità del selettore più specifico presente nella sua lista di argomenti, mentre `:where()` ha sempre specificità pari a zero `(0,0,0)`, indipendentemente dai selettori passati al suo interno.

**51.** Un componente appare in più parti della pagina, ma con larghezze diverse. Perché una container query può essere più adatta di una media query e quale configurazione deve avere un contenitore per farla funzionare?

Risposta: Perché una media query valuta esclusivamente le dimensioni dell'intera viewport (la finestra del browser), applicando lo stesso stile a tutte le istanze del componente. Una container query (`@container`), invece, permette al componente di adattare il proprio layout in base alle dimensioni effettive del suo contenitore padre specifico. Affinché funzioni, l'elemento contenitore deve essere dichiarato esplicitamente come containment context impostando la proprietà `container-type` (ad esempio `inline-size` o `size`) ed eventualmente `container-name`.

**52.** Si spieghino brevemente analogie e differenze tra gli attributi `async` e `defer` in un elemento `<script>`.

Risposta: L'analogia principale è che entrambi consentono al browser di scaricare lo script esterno in parallelo senza bloccare il parsing del documento HTML. La differenza riguarda il momento e l'ordine di esecuzione: `async` esegue lo script non appena il download termina (mettendo temporaneamente in pausa il parsing se ancora in corso) e non garantisce l'ordine di esecuzione tra più script; `defer`, invece, rimanda l'esecuzione al completamento del parsing HTML (subito prima dell'evento `DOMContentLoaded`) e mantiene l'ordine in cui gli script compaiono nel documento.

**53.** Descrivere il funzionamento dell'ereditarietà in JavaScript.

Risposta: In JavaScript l'ereditarietà è basata sui prototipi (prototypal inheritance) e non sulle classi tradizionali. Ogni oggetto possiede un riferimento interno al proprio prototipo (`[[Prototype]]`, accessibile tramite `Object.getPrototypeOf` o `__proto__`): quando si accede a una proprietà o a un metodo non presente direttamente sull'oggetto, il motore risale la catena dei prototipi fino a trovare il membro cercato oppure fino a raggiungere `null`. La sintassi `class` ed `extends` introdotta in ES6 costituisce zucchero sintattico costruito sopra questo meccanismo di catena dei prototipi.

**54.** Che cos'è `package.json` in un progetto Node.js e quali tipi di informazioni contiene?

Risposta: È il file manifesto che descrive un progetto o pacchetto Node.js. Contiene metadati e configurazioni come: nome e versione del package, dipendenze (`dependencies` e `devDependencies`), script/comandi eseguibili, autore, licenza, repository Git e tag.

**55.** Qual è lo scopo della directory `node_modules` e quali sono i vantaggi e gli svantaggi del versionarla su Git?

Risposta: È la cartella in cui npm scarica e installa localmente tutte le dipendenze del progetto. Non vi sono vantaggi nel versionarla in un flusso di lavoro standard; gli svantaggi includono un enorme spreco di spazio nel repository, il rallentamento delle operazioni Git, il mancato aggiornamento automatico alle patch delle dipendenze e possibili incompatibilità tra sistemi operativi diversi per i pacchetti compilati nativamente.

**56.** Quali sono gli svantaggi (se ve ne sono) dell’utilizzo di un approccio *multi-threaded request handling* per un’applicazione web che effettua frequenti accessi in lettura/scrittura a un database? Motivare la risposta.

Risposta: In un approccio multi-threaded (un thread/processo dedicato per ogni richiesta), i singoli thread rimangono bloccati in attesa del completamento delle operazioni di I/O bloccanti, come gli accessi in lettura e scrittura al database. Poiché questi accessi sono frequenti, i thread trascorrono gran parte del tempo in stato di attesa consumando memoria e introducendo overhead di context switching, riducendo l'efficienza complessiva e la scalabilità rispetto a un modello event-driven non bloccante come Node.js.

**57.** Qual è la differenza tra una libreria e un framework?

Risposta: La differenza principale risiede nell'Inversione del Controllo (la cosiddetta Legge di Hollywood: «Non chiamarci, ti chiameremo noi»). Quando si usa una libreria, è il codice dello sviluppatore a mantenere il controllo del flusso e a chiamare le funzioni della libreria quando necessario. Quando si usa un framework, invece, è il framework stesso a definire l'architettura dell'applicazione e a chiamare il codice scritto dallo sviluppatore nei punti prestabiliti.

**58.** Quali sono i vantaggi e gli svantaggi di utilizzare un framework fortemente opinionato?

Risposta: Tra i vantaggi principali vi sono la rapidità di avvio e sviluppo grazie alle convenzioni predefinite ("convention over configuration"), una struttura del progetto coerente tra team diversi e l'integrazione nativa di funzionalità ricorrenti (routing, form, DI). Tra gli svantaggi rientrano una minore flessibilità architetturale per casi d'uso fuori standard, il rischio di lock-in tecnologico e una curva di apprendimento iniziale più ripida dovuta alla necessità di assimilare le convenzioni del framework.

**59.** Che cosa si intende per *middleware*? Spiegare brevemente il suo ruolo e fornire un paio di esempi di casi d'uso.

Risposta: È un componente software (o una funzione) che interviene nella pipeline di elaborazione tra la ricezione di una richiesta HTTP e l'invio della risposta. Può eseguire operazioni, modificare gli oggetti richiesta/risposta, terminare il ciclo inviando una risposta o passare il controllo al middleware successivo. Esempi d'uso tipici sono autenticazione e autorizzazione, logging delle richieste, gestione centralizzata degli errori, parsing del body (es. JSON o form URL-encoded) e gestione delle sessioni.

**60.** In un sistema di autenticazione basato sulle sessioni lato server, è possibile implementare una funzionalità per disconnettere un utente da tutti i dispositivi contemporaneamente ("slogga da tutto")? Se sì, come?

Risposta: Sì, è possibile invalidando lato server tutte le sessioni associate all'identificativo di quell'utente (cancellando o marcando come scaduti i relativi record nello store delle sessioni). Anche se i browser sui vari dispositivi conservano ancora il proprio cookie di sessione, alla richiesta successiva il server non troverà più una sessione valida e rifiuterà l'accesso richiedendo una nuova autenticazione (mentre non è possibile cancellare attivamente i cookie da un dispositivo remoto disconnesso senza che questo invii una richiesta).

**61.** A che cosa serve la firma in un JSON Web Token (JWT)?

Risposta: La firma serve a garantire l'integrità e l'autenticità del token: consente al server di verificare che l'header e il payload (i claim) non siano stati alterati o manomessi dal client o da terzi dopo l'emissione del token stesso, poiché solo chi possiede la chiave segreta (o la chiave privata nel caso di algoritmi asimmetrici) può generare una firma valida.

**62.** Come funziona la vulnerabilità Cross-Site Request Forgery (CSRF) in un'applicazione che usa web session e perché avviene anche se l'attaccante non ha accesso diretto al cookie di sessione?

Risposta: Nella CSRF un sito malevolo induce il browser della vittima autenticata a inviare una richiesta indesiderata verso l'applicazione target. L'attacco riesce anche se l'attaccante non può leggere o rubare il cookie di sessione perché il browser allega automaticamente i cookie associati al dominio di destinazione a ogni richiesta verso quel dominio; il server, vedendo il cookie di sessione valido, ritiene la richiesta legittima ed esegue l'azione.

**63.** Come è possibile prevenire vulnerabilità di tipo SQL Injection?

Risposta: Utilizzando query parametrizzate (prepared statements) o ORM che le adottano internamente (come Sequelize), in modo da separare nettamente la struttura della query SQL dai dati forniti dall'utente impedendo che questi vengano interpretati come comandi. A supporto si affiancano la validazione rigorosa degli input lato server e il principio del minimo privilegio sull'account del database.

**64.** Descrivere brevemente il processo di *minification* di file JavaScript in fase di build di un front-end, evidenziandone i vantaggi (se ve ne sono).

Risposta: La minification trasforma il codice sorgente rimuovendo caratteri non necessari all'esecuzione (spazi bianchi, ritorni a capo, commenti) e rinominando identificatori locali in nomi più brevi senza alterare la semantica del programma. Il vantaggio principale è la riduzione significativa della dimensione dei file scaricati dal browser, che riduce il traffico di rete e migliora i tempi di caricamento della pagina.

**65.** Che cosa si intende per *fragilità* in Test Web End-to-End?

Risposta: La fragilità (o *flakiness* / sensibilità eccessiva ai cambiamenti) indica la tendenza dei test E2E a fallire pur non essendoci un reale difetto funzionale nell'applicazione, a causa di piccole modifiche all'interfaccia utente (come variazioni di classi CSS, struttura del DOM o testi) quando si usano locator rigidi, oppure per problemi di sincronizzazione con operazioni asincrone.
