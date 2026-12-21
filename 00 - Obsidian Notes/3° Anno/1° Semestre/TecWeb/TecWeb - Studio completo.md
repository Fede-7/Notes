# TecWeb — Studio completo (scritto)

> Copre il 100% del programma: Lezioni 1–35 (14, 22, 24 = esercitazione/orientamento, senza contenuto). Denso per ripasso rapido in 2 giorni.

---

# PARTE 1 — RETI, HTTP, HTML, CSS

## 1. DNS: Domain Name System (L1)

**Scopo**: tradurre nomi di dominio leggibili (es. `polito.it`) in indirizzi IP[^IP]. Il sistema è distribuito, gerarchico e decentralizzato.

**I nomi**: gerarchia da destra a sinistra: root (`.`) → TLD[^TLD] (`.it`, `.com`, `.org`…) → dominio di secondo livello (`polito`) → sottodomini (`www`, `mail`). FQDN[^FQDN] = nome completo con punto finale. Le **label sono case-insensitive** (es. `WWW` = `www`); il **root è la label vuota** (il punto finale rappresenta il nodo root vuoto).

**Domini, zone e delega**:

- **Dominio** = albero logico di nomi sotto un nodo.
- **Zona** = porzione dell'albero gestita da un singolo server (delega). Un dominio può contenere più zone; la zona è l'unità amministrativa.
- La **delega**: il genitore conserva i record NS[^NS] dei figli e indica i server autoritativi.

**Tipi di record DNS**[^DNS] (record = nome, classe IN, TTL[^TTL], tipo, valore):

- **A**: nome → IPv4. **AAAA**: nome → IPv6.
- **CNAME**[^CNAME]: alias di un altro nome (non può essere al root della zona).
- **NS**: server autoritativo per la zona (delega).
- **MX**[^MX]: server di posta del dominio, con preferenza (numero più basso = preferita).
- **TXT**[^TXT]: testi arbitrari (SPF[^SPF], DKIM[^DKIM], verifica proprietà).
- **SOA**[^SOA]: dati della zona (server primario, email admin, serial, timing).
- **PTR**[^PTR]: risoluzione inversa IP→nome (zona `in-addr.arpa`).

**Attori**:

- **Server radice** (13 cluster, letterali A–M root-servers.net): rispondono alle query sui TLD.
- **Server TLD** (.it, .com…): indicano i server autoritativi del dominio.
- **Server autoritativo**: detiene la zona vera; risponde per conto proprio, nonCached.
- **Resolver** (local DNS server): fa la query per conto del client e memorizza in cache. Esistono **stub resolver** (solo client DNS nel sistema operativo, senza cache propria) e **resolver ricorsivi completi** (processo dedicato che fa le query iterative e cachea), tipicamente forniti da ISP o provider pubblici (Google `8.8.8.8`, Cloudflare `1.1.1.1`).

**Query ricorsive vs iterative**:

- **Ricorsiva**: chi interrogato deve dare la risposta finale (client→resolver; il resolver poi fa query iterative).
- **Iterativa**: chi interrogato risponde «non lo so, chiedi a quest'altro» (referral). Il resolver fa questo verso radice→TLD→autoritativo.

**Interazione**: client manda query UDP[^UDP]/TCP[^TCP] porta 53 al resolver; risposta con flag (QR, opcode, AA autoritativa, TC troncata→ripetere su TCP).

**Sezioni di un messaggio DNS**: **Question** (la query), **Answer** (risorse della risposta), **Authority** (record NS dei server autoritativi/deleghe), **Additional** (record extra utili, es. glue record A dei NS).

**Risposte**: NOERROR con risposta, NOERROR senza dati (es. CNAME vuoto), NXDOMAIN (nome inesistente), NOERROR+NODATA (nome esiste ma non quel tipo di record). **Differenza NODATA vs NXDOMAIN**: NXDOMAIN = il nome non esiste proprio; NODATA = il nome esiste ma non ha quel tipo di record. Errori: **SERVFAIL** (server failure), **REFUSED** (rifiuto), **FORMERR** (formato errato).

**Esempio cold-cache**: browser → cache OS[^OS] → cache resolver → radice (referral .it) → TLD .it (referral ns.polito.it) → autoritativo (risposta A). Poi tutto in cache fino a TTL.

**Cache**: ogni nodo cachea secondo TTL; riduce latenza e traffico. TTL breve = aggiornamenti rapidi ma più query.

**Pratica**: `dig`, `nslookup`, `host`; `dig +trace` mostra il percorso iterativo.

---

## 2. HTTP: Hypertext Transfer Protocol (L2)

**Contesto**: il web è fatto di ipertesti (documenti linkati) scambiati client-server. HTTP[^HTTP] è il protocollo dell'applicazione per lo scambio di risorse ipertestuali. Antefatto: Internet nasce dalla **ARPANET** (anni '60-'70); il **web** (world wide web) è proposto da **Tim Berners-Lee** al CERN[^CERN] (1989-90) per condividere documentazione tra ricercatori. **Ipertesto** = testo con nodi (documenti) collegati da **link** (hyperlink) che permettento salti non lineari tra nodi correlati.

**Caratteristiche**:

- **Request/response**: il client apre la connessione e manda una richiesta; il server risponde.
- **Stateless**: ogni richiesta è indipendente; il server non conserva stato tra richieste (lo stato va gestito a livello applicativo: cookie, sessioni, token).
- **Supporta qualsiasi payload** (HTML[^HTML], immagini, JSON[^JSON], video) tramite Content-Type.
- **Pipelining** (HTTP/1.1, poco usato) e multiplexing (HTTP/2).

**URL**[^URL] = scheme `://` host `:` porta `/percorso` `?query` `#fragment`. Scheme: http, https, ftp, mailto… Porta di default 80 (http) / 443 (https). Il fragment non arriva al server.

**Richiesta HTTP**: riga di richiesta (metodo, URI[^URI], versione) + header + **riga vuota** + corpo vuoto opzionale. I **nomi degli header sono case-insensitive** (`Host` = `host`).
Metodi principali:

- **GET**: legge una risorsa; il corpo non è previsto; idempotente e sicura.
- **POST**: invia dati che cambiano stato; non idempotente.
- **PUT**: sostituisce la risorsa all'URI indicato; idempotente.
- **DELETE**: elimina la risorsa; idempotente.
- **HEAD**: come GET ma senza corpo. **OPTIONS**: quali metodi supporta. **PATCH**: modifica parziale.

**Header di richiesta comuni**: `Host` (obbligatorio in HTTP/1.1: host e porta, perché un server può ospitare più siti virtuali), `User-Agent`, `Accept`, `Accept-Language`, `Accept-Encoding` (gzip, br…), `Authorization`, `Cookie`, `Referer`, `If-Modified-Since`, `If-None-Match`, `Content-Type`, `Content-Length`.

**Risposta HTTP**: riga di stato (versione, codice, reason) + header + corpo.
Header di risposta comuni: `Content-Type`, `Content-Length`, `Location` (redirect), `Set-Cookie`, `Cache-Control`, `ETag`, `Last-Modified`, `Server`, `Access-Control-Allow-Origin`.

**Codici di stato**:

- **1xx informativo** (101 Switching Protocols).
- **2xx successo**: 200 OK, 201 Created, 204 No Content.
- **3xx redirect**: 301 Moved Permanently, 302 Found, 304 Not Modified (cache), 307/308.
- **4xx errore client**: 400 Bad Request, 401 Unauthorized (autenticazione mancante), 403 Forbidden (autorizzazione), 404 Not Found, 405 Method Not Allowed, 406 Not Acceptable, 412 Precondition Failed, 429 Too Many Requests (con header `Retry-After`).
- **5xx errore server**: 500 Internal Server Error, 502 Bad Gateway, 503 Unavailable, 504 Gateway Timeout.

**Stateless e conseguenze**: ogni richiesta deve portare tutto il contesto (cookie/header); facilita scalabilità (qualsiasi server può rispondere) ma rende necessario session tracking applicativo.

**Server HTTP**: il termine «server» ha tre significati: (1) la **macchina** che ospita il sito, (2) il **software** che accetta connessioni e risponde alle richieste, (3) la **risorsa** stessa. Ruoli del software: servire risorse statiche, eseguire codice applicativo, fare proxy/gateway. Modalità: process-per-request vs event-driven. **Server statici** (es. nginx) servono file a partire dalla **document root** (cartella radice del filesystem da cui vengono serviti i file); per dinamica serve scripting/fastcgi. Un server può servire più siti virtuali distinguendoli dall'header `Host`.

**DNS per siti locali**: `/etc/hosts` (mappa nome→IP senza DNS) oppure server DNS locale. Attenzione: **`.local` non è un TLD** delegato (è riservato a mDNS); per siti locali si usa il file hosts o un dominio interno.

---

## 3. HTTP: rappresentazioni, efficienza, sicurezza (L3)

### Content negotiation
Il client dichiara preferenze, il server sceglie la migliore rappresentazione della stessa risorsa:

- **Lingua**: `Accept-Language: it,en;q=0.9`.
- **Codifica**: `Accept-Encoding: gzip, br`. Le codifiche di corpo supportate: **identity** (nessuna), **gzip**, **br** (Brotli), **deflate**; il server scegle e dichiara con `Content-Encoding`.
- **Tipo**: `Accept: text/html,application/xhtml+xml`. Altri header di negoziazione: `Accept-Charset` (codifica caratteri), `Accept-Language`.

**q-values** = pesi 0..1 (default 1.0); `q=0` = non accettata. Fallback: se nulla è accettabile, il server manda la default o 406 Not Acceptable.

### Caching
**Benefici**: riduce latenza, banda, carico del server; migliora **resilienza** (il sito resta raggiungibile anche se l'origin è irraggiungibile), **consistenza** percettiva e **freschezza** dei dati serviti.
**Cache private** (browser) vs **condivise** (proxy, CDN[^CDN]). **Livelli**: browser → proxy → CDN → origin.
**Dilemma della consistenza**: dati freschi vs copie veloci.
**Tre decisioni della cache**:

1. **Cosa conservare** (risposte cacheabili: GET con Cache-Control che lo consente; POST no di default).
2. **Per quanto** (freschezza: `max-age`, `s-maxage` per cache condivise, `expires` vecchio).
3. **Quando convalidare** (validatori).

**Cache-Control** (direttive):

- `public` / `private` (solo browser) / `no-store` (mai salvare) / `no-cache` (salva ma sempre rvalidare) / `max-age=N` / `s-maxage=N` / `must-revalidate` / `stale-while-revalidate`.

**Freschezza**: risposta fresca se `Date + max-age > ora`. Scaduta → must-revalidate o convalida.

**Validatori**:

- **ETag**: identificatore del contenuto (forte `"` o debole `W/`). Client rimanda `If-None-Match: "etag"`; se coincide → **304 Not Modified** senza corpo.
- **Last-Modified**: data; client manda `If-Modified-Since`; se non modificato → 304.
- ETag è più preciso (cambiamenti interni, orologio del server).

**Caching + content negotiation**: risposte diverse per stessa URL devono essere differenziate: header **`Vary: Accept-Encoding, Accept-Language`** dice alla cache che la chiave include quegli header.

**Flusso decisionale cache**: cache hit fresco → servi; scaduto → convalida (304 → riupdate freschezza; 200 → nuovo corpo); miss → fetch origin.

### HTTPS e TLS

- **HTTPS[^HTTPS] = HTTP su TLS**[^TLS]. TLS (prima SSL[^SSL]) garantisce **confidenzialità** (cifra), **integrità** (MAC[^MAC]), **autenticazione** (certificati).
- Handshake TLS: client hello (cipher suite) → server hello + certificato → verifica CA[^CA]/firma → chiave di sessione → cifratura simmetrica. TLS 1.3: 1-RTT[^RTT].
- **Certificato X.509**: dominio, chiave pubblica, CA emittente, scadenza; verificato contro store di CA fidate.
- **Limiti**: TLS protegge il canale, non il server (un server compromesso rivela i dati); non nasconde metadati (SNI[^SNI], IP); certificati scaduti/compromessi = rischio. Il **lucchetto** del browser garantisce solo che il canale è cifrato e il dominio è autenticato: **non** dice che il sito sia affidabile/buono.

### HTTP/2
Problemi HTTP/1.1: una richiesta alla volta per connessione; parallelismo con più connessioni TCP (costose, slow start).

- **Multiplexing**: più stream su una sola connessione TCP, ogni messaggio in frame con ID stream; interlacciati.
- **Header compression (HPACK[^HPACK])**.
- **Server push** (deprecato).
- **Head-of-Line blocking a livello TCP**: un packet perso blocca tutti gli stream → limite ereditato da TCP.

### HTTP/3 e QUIC

- **QUIC[^QUIC] su UDP**: elimina HoL di TCP; ogni stream indipendente.
- Handshake TLS integrato (0-RTT/1-RTT), connessione con ID (migrazione di indirizzo/IP senza rinegoziare), backoff e congestione per-stream.

---

## 4. HTML: Hypertext Markup Language (L4)

**Struttura documento**:
```html
<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8">
  <title>Titolo</title>
</head>
<body> contenuto </body>
</html>
```
`<!DOCTYPE html>` = HTML5. `lang` aiuta-screen reader e traduttori. Meta charset, viewport.

**Elementi fondamentali**:

- Titoli `<h1>`–`<h6>` (gerarchia, non dimensione).
- Paragrafi `<p>`, `<br>`, `<hr>`, `<pre>` (testo preformattato).
- **Semantica testo**: `<strong>`/`<b>`, `<em>`/`<i>`, `<mark>`, `<code>`, `<small>`, `<abbr title>`, `<time datetime>`, `<cite>`, `<q>`, `<sub>/<sup>`.
- **Ancore**: `<a href="...">`; assoluti vs relativi (`./`, `../`, `/`); `target="_blank"`, `download`. Anchor interni `#id`.
- **Tabelle**: `<table>`, `<caption>`, `<thead>/<tbody>/<tfoot>`, `<tr>`, `<th>`, `<td>`, `colspan`, `rowspan`. `<thead>` intestazioni, `<tbody>` righe di dati, `<tfoot>` righe di riepilogo.
- **Liste**: `<ul>`, `<ol>`, `<li>`, `<dl>/<dt>/<dd>`.
- **Immagini**: `<img src alt width height loading="lazy">`; `alt` obbligatorio per accessibilità/SEO[^SEO]; per immagini puramente **decorative** usare `alt=""` (vuoto, non mancante).

**Form**:
```html
<form action="/login" method="post">
  <label for="u">User</label><input id="u" name="u" type="text" required>
  <input type="password" name="p">
  <input type="submit">
</form>
```

- Controlli: text, password, email, number, date, time, datetime-local, month, week, checkbox, radio (stesso `name`), file, hidden, submit, button, color, range, tel, url, search; **`<textarea>`** per testo multilinea, `<select>/<option>` per menu.
- **Label** `for`↔`id` (click etichetta = focus campo); `<fieldset>`+`<legend>` per raggruppare.
- **Submission**: GET → il **form data set** (coppie nome-valore dei campi) va nella **query string** dell'URL; POST → nel corpo. I **query parameters** sono coppie `chiave=valore` nell'URI, separati da `&`.
- **URL encoding**: spazi → `%20`/`+`, caratteri reserved percent-escaped. Entità HTML: `&nbsp;` (spazio non breaking), `&lt;`, `&gt;`, `&amp;`.
- **Validazione nativa**: `required`, `pattern`, `min/max`, `type=email`, `:invalid`, `reportValidity()`.

**Organizzazione contenuto**: elementi di blocco vs inline; `<div>` vs elementi semantici (`header, nav, main, section, article, aside, footer, figure`).

**Errori e recupero**: i browser sono tolleranti; markup non valido viene aggiustato (tag non chiusi, annidamenti errati) → mai fidarsi, validare. Markup scritto male con tag non bilanciati è detto **tag soup**; per validarlo si usano validator (W3C[^W3C]) o linter come **HTMLHint**.

**DevTools**: pannello **Inspector** per ispezione DOM[^DOM], console, network.

---

## 5. CSS: Cascading Style Sheets (L5)

**Ruolo**: separa presentazione (stile) da struttura (HTML). **User agent styles**: ogni browser ha stili default (margini h1, ecc.) che il CSS[^CSS] sovrascrive.

**Includere stili**:

1. `<link rel="stylesheet" href="...">` in `<head>` (esterno, raccomandato).
2. `<style>` nel documento.
3. Attributo `style=` (inline, da evitare).
4. `@import` ( dentro CSS, più lento).

**Selettori**:

- Semplici: `*`, `element`, `.class`, `#id`.
- Attributi: `[attr]`, `[attr="v"]`, `[attr~="v"]` (parole), `[attr^="v"]` (inizia), `[attr$="v"]` (finisce), `[attr*="v"]` (contiene).
- **Composti**: `.btn.primary`, `a.ext`.
- **Combinatori**: discendente `A B`, figlio diretto `A > B`, adiacente `A + B`, fratelli `A ~ B`.
- **Pseudo-classi**: `:hover`, `:focus`, `:active`, `:visited`, `:first-child`, `:last-child`, `:nth-child(n)` (indicizzazione **1-based**: il primo figlio è 1), `:nth-of-type()`, `:not()`, `:checked`, `:disabled`, `:empty`.
- **Pseudo-elementi**: `::before`, `::after`, `::first-line`, `::first-letter`, `::selection`, `::placeholder`.

**Cascata**: quando due regole confliggono sullo stesso elemento/proprietà, vince per:

1. **Origine/importanza**: user agent < user < autore; `!important` inverte l'ordine tra origini (da usare con cura).
2. **Specificità**.
3. **Ordine**: la regola ultima vince.

**Layers** (`@layer`): i layer dichiarano priorità; layer successivi hanno priorità maggiore; `!important` inverte tra layer.

**Specificità**: tupla (inline, id, classi/attributi/pseudo-classi, elementi/pseudo-elementi). `#id` = (1,0,0); `.c` = (0,1,0); `div p` = (0,0,2). Confronto colonna per colonna da sinistra.

**Ereditarietà**: alcune proprietà si ereditano (color, font-*, line-height, visibility); altre no (margin, border, background, display). `inherit`, `initial`, `unset`, `revert`.

---

## 6. CSS: layout, responsive (L6)

**Unità**:

- Assolute: `px` (riferimento 1/96 inch), `pt`, `cm`, `mm`, `in`.
- Relative al font: `em` (font-size dell'elemento), `rem` (font-size root/html), `%` (relativo al genitore), `ex`, `ch`.
- Viewport: `vw` (1% larghezza viewport), `vh`, `vmin`, `vmax`.

**Box model**: ogni elemento è un rettangolo: **content** → **padding** → **border** → **margin**. `box-sizing: border-box` fa includere padding/border nella width (pratica standard: `* { box-sizing: border-box }`). Margini collassanti tra fratelli verticali. Se il contenuto non entra nel box, la parte in eccesso è l'**overflow** (controllabile con `overflow: visible|hidden|scroll|auto`).

**Flow layout (normal flow)**: blocchi uno sotto l'altro; inline uno accanto. **display**: `block`, `inline`, `inline-block`, `none`, `flex`, `grid`, `contents`. **Visibility**: `hidden` ( Occupa spazio) vs `display:none`.

**Floats**: `float: left/right` sposta l'elemento, il testo circonda; `clear: both` ferma il galleggiare; storicamente per layout, oggi raramente.

**Positioning**:

- `static` (default).
- `relative`: spostato rispetto alla propria posizione, occupa comunque spazio.
- `absolute`: rispetto al primo antenato positioned (non static), fuori dal flow.
- `fixed`: rispetto al viewport, non scrolla.
- `sticky`: si comporta come relative finché non raggiunge la soglia (es. `top: 0`) nella scroll container, poi si «appiccica».
- `z-index` ordina elementi positioned.

**Flexbox** (unidimensionale):

- Container: `display: flex`; `flex-direction: row|column|row-reverse|column-reverse`; `flex-wrap`; `justify-content` (main axis: flex-start, center, space-between, space-around, space-evenly); `align-items` (cross axis: stretch, center, flex-start…); `align-content` (più righe); `gap`.
- Item: `flex-grow` (quanto cresce), `flex-shrink` (quanto si riduce), `flex-basis` (dimensione base), shorthand `flex: 1 1 auto`; `align-self`.

**Grid** (bidimensionale):

- Container: `display: grid`; `grid-template-columns/rows` (con `fr`, lunghezze, `repeat()`, `auto-fill/auto-fit`, `minmax()`); `gap`; `justify-items/align-items`; `grid-template-areas` con nomi e `grid-area` negli item.
- `fr` = frazione dello spazio libero.

**Media queries**:
```css
@media (max-width: 600px) { ... }
@media print { ... }
```

- Tipi/output: `screen`, `print`, all.
- Feature: `width`, `height`, `orientation`, `resolution`, `prefers-color-scheme`, `prefers-reduced-motion`, `pointer`, `hover`.
- Sintassi `and`, `,` (or), `not`.

**Responsive design — strategie**:

- **Fixed-width**: larghezza fissa, scroll su mobile (bad).
- **Liquid/fluid**: larghezze in %, si adattano ma possono spezzarsi.
- **Siti separati**: dominio/path dedicato mobile (mantiene due codebase).
- **Adaptive**: layout discreti per breakpoint (non continui); storicamente basati su **UA[^UA] sniffing** (il server rileva il browser dal User-Agent e serve una versione diversa).
- **Responsive**: fluido + media queries, un'unica codebase (approccio standard). Coniò il termine **Ethan Marcotte** (2010). Prima del viewport meta tag i mobile mostravano il **virtual viewport** di ~**980px** (desktop) rimpicciolito.
- **Viewport meta tag**: `<meta name="viewport" content="width=device-width, initial-scale=1">` essenziale su mobile.

---

## 7. Modern CSS (L7)

**Pseudo-classi funzionali**:

- `:is(a, b, c)` = matches-any; specificità = la più alta tra gli argomenti.
- `:where(a, b)` = come `:is` ma specificità 0 (utile per base stili).
- `:not(b)` = negazione; specificità dell'argomento.
- `:has(sel)` = «se contiene» (parent selector): `div:has(p)` seleziona div con un p dentro.

**Custom properties (variabili CSS)**: `--nome: valore;` e uso `var(--nome, fallback)`.

- Dinamiche (cambiano con JS/medie), ereditano (risolvono sull'elemento d'uso), cascata le rispetta.
- **Fallback**: `var(--x, 10px)`.
- **@property**: registra la proprietà con sintassi/tipo/iniziale → abilita transizioni/animazioni su di essa.

**Valori calcolati**: `calc(100% - 2rem)`; `min()`, `max()`; `clamp(min, pref, max)` = responsive senza media query.

**Unità viewport mobili**: `100vh` problematico su mobile (barre browser) → `dvh/svh/lvh`, `100dvh`.

**Pattern layout**: `gap` anche in flex; shorthand `flex: <grow> <shrink> <basis>`.

**Container queries**:
```css
.card-container { container-type: inline-size; container-name: card; }
@container card (min-width: 400px) { ... }
```
Lo stile dipende dalla dimensione del **contenitore**, non del viewport → componenti davvero riutilizzabili.

**Immagini responsive**:

- `srcset="img-480.jpg 480w, img-960.jpg 960w"` + `sizes` → il browser sceglie per larghezza/DPR[^DPR].
- `<picture>` + `<source media>` = **art direction** (immagini diverse per breakpoint, non solo risoluzione).

**Media query preferenze utente**: `prefers-color-scheme: dark`, `prefers-reduced-motion`, `prefers-contrast`.

**@supports**: feature query condizionale: `@supports (display: grid) { ... }` per fallback progressivi.

**Nesting nativo**:
```css
.card {
  color: red;
  & .title { color: blue; }   /* & = elemento stesso */
  &:hover { ... }
}
```
`&` riferisce il selettore genitore; utile per stati/modificatori.---

# PARTE 2 — JAVASCRIPT, SERVER-SIDE, EXPRESS, REST

## 8. JavaScript: basi (L8)

**Il linguaggio**: ECMAScript è la spec; JS = ECMAScript + DOM/BOM[^BOM]. Interpretato JIT[^JIT] nei browser e in Node.

**Includere JS**: `<script src="..."></script>` (defer/async), `<script>` inline, `type="module"`.

**Strict mode**: `'use strict';` → errori su assegnazioni implicite a undeclared, `this` non coerente in funzioni, duplicati, ecc.

**Sintassi**:

- Operatori: aritmetici, assegnazione composta, comparazione `==` (coercizione) vs `===` (identica), logici `&& || !`, ternario `? :`, spread `...`, optional chaining `?.`, nullish `??`.
- Controllo di flusso: if/else, switch, for, while, do-while, for-of, for-in, break/continue, label.

**Variabili e scope**:

- `let` (blocco, riassegnabile), `const` (blocco, non riassegnabile), `var` (function scope, hoisted).
- **Ciclo di vita**: dichiarazione → assegnazione → uso.
- **TDZ[^TDZ] (Temporal Dead Zone)**: da inizio blocco alla dichiarazione, `let/const` sono inaccessibili → ReferenceError.
- **Hoisting**: `var` dichiarata in cima al contesto con valore `undefined`; `function` dichiarazioni intere; `let/const` hoisted ma in TDZ.
- **var e dichiarazione implicita**: senza `var/let/const` la variabile diventa globale (non strict).

**Scope**: globale, funzione, blocco. Closure: funzione che ricorda lo scope di creazione. **Shadowing**: dichiarare una variabile con lo stesso nome di una esterna la «oscura» nello scope interno.

**Funzioni**:

- Dichiarazione (hoisted), **function expression** `const f = function() {}` (non hoisted), arrow (nessun proprio `this`, niente `arguments`).
- Parametri default, rest `...args`.
- **Funzioni annidate e closure**: la funzione interna (annidata dentro un'altra funzione) accede alle variabili della esterna anche dopo il ritorno.

**Oggetti**:

- Proprietà: notazione punto e bracket (**square brackets** per chiavi con spazi o espressioni: `dog["is a good boy"]`); aggiunta/rimossa dinamicamente.
- **Riferimenti**: assegnare un oggetto copia il riferimento, non il valore.
- **Cloning**: spread `{...obj}` (shallow), `Object.assign`, structuredClone (deep). Un deep clone manuale richiede **ricorsione** (se il valore è un oggetto si clona ricorsivamente).
- Metodi: proprietà con valore funzione; `this` dentro.
- **`this`**: dipende da COME la funzione è chiamata: metodo → oggetto; funzione libera → undefined (strict) / global; `new` → nuova istanza; `call/apply/bind` lo fissano. Arrow: `this` lessicale.
- **Costruttori**: funzione con `new` → nuovo oggetto, `this` ad esso, `prototype` collegato.
- **Optional chaining** `?.` e nullish coalescing.
- Configurazione proprietà: `writable`, `enumerable`, `configurable` (defineProperty).
- **Getter/setter**: `get prop()`, `set prop(v)`.

## 9. JavaScript: prototipi, strutture, classi (L9)

**Prototipi**: ogni oggetto ha `[[Prototype]]` (`__proto__`); la catena dei prototipi è l'ereditarietà. Proprietà non trovate → si sale nella catena. `Object.create(proto)` crea oggetto con prototopo dato; API[^API] preferite: `Object.getPrototypeOf(o)` e `Object.setPrototypeOf(o, p)`. I prototipi si usano **solo in lettura**: scrittura/cancellazione agiscono sull'oggetto.

**Costruttori e prototype**: ogni funzione ha `prototype`; gli oggetti creati con `new F()` hanno `F.prototype` come prototopo. Metodi su `F.prototype` condivisi da tutte le istanze. **Riassegnare** `F.prototype = ...` cambia il prototipo delle istanze create **dopo**; le istanze già esistenti mantengono il vecchio prototipo; `instanceof` risale la catena corrente (un oggetto intermedio `o` con proto `A.prototype` e `B.prototype = o` rende `new B() instanceof A` vero).

**Metodi: due alternative**: su prototype (condivisi, efficienti) vs per istanza.

**Array**:

- Literals, `new Array`, indice numerico, `length`.
- Metodi aggiunta/rimozione: `push`, `pop`, `shift`, `unshift`, `splice`.
- Iterazione: `forEach`, `map`, `filter`, `reduce`, `find`, `some`, `every`, `includes`, `indexOf`. **for..in** itera le chiavi (anche ereditate): da evitare su array. `Object.keys(obj)` / `Object.entries(obj)` per chiavi/coppie.

**Destructuring**: da array `const [a, b] = arr;`, da oggetti `const {x, y} = obj;` con rinomina e default.

**Iterabili e Symbol.iterator**: protocollo che rende un oggetto iterabile con `for-of`; `[Symbol.iterator]()` restituisce un iteratore con `next()`. Stringhe, array, Map, Set sono iterabili. Generatori (`function*`, `yield`) creano iteratori.

**Map**: coppie chiave-valore di qualsiasi tipo; `set`, `get`, `has`, `delete`, `size`; itera per inserimento; better di oggetti per chiavi non-string.

**Set**: valori unici; `add`, `has`, `delete`, `size`.

**Classi** (sintassi su prototipi): `class`, `constructor`, metodi, `extends`, `super()`, `static`, getter/setter, campi privati `#x`. **Errori**: `throw new Error(...)` lancia un'eccezione; `try/catch/finally` per gestirla; `instanceof` verifica l'appartenenza alla catena dei prototipi. Ridefinire con `let/const` la stessa variabile nello stesso scope → **SyntaxError** (redeclaration); con `var` no.

## 10. Ambiente browser: window, DOM, eventi (L10)

**Window**: oggetto globale del browser: `location`, `history`, `navigator`, `screen`, `setTimeout/setInterval`, `alert/prompt/confirm`, eventi (`resize`, `scroll`, `load`).

**BOM**: interazione con il browser oltre al DOM (location, history, navigator).

**DOM**: albero degli elementi; `document.getElementById/querySelector/querySelectorAll` (restituiscono **NodeList statica**, snapshot) vs `getElementsByTagName` e `getElementsByClassName` (restituiscono **HTMLCollection live**, aggiornata al mutare del DOM) e `getElementsByName` (NodeList). Creare/modificare nodi: `createElement`, `createTextNode`, `appendChild`, `append`, `prepend`, `before/after`, `replaceWith`, `remove()`, `setAttribute`, `classList`, `innerHTML`, `outerHTML` (elemento incluso), `textContent`, `cloneNode(deep)`. Navigazione: `parentNode`, `childNodes` (tutti i nodi, anche testo), `children` (solo elementi), `firstChild`/`lastChild`, `previousSibling`/`nextSibling`, `firstElementChild`/`lastElementChild`, `parentElement`, `previousElementSibling`/`nextElementSibling`; `nodeName` (nome del nodo, es. `#text`) vs `tagName` (tag dell'elemento, es. `DIV`). **Gerarchia delle classi**: da `EventTarget` → `Node` → `Document`, `Element` (→ `HTMLElement` → classi specifiche come `HTMLInputElement`, `HTMLAnchorElement`…) e `CharacterData` (→ `Text`, `Comment`). Attributi standard esposti come proprietà (`i.value`); attributi non standard letti con `getAttribute('custom')`.

**Eventi**:

- Registrazione: `addEventListener(type, handler)`; rimozione `removeEventListener`; in alternativa handler inline nell'attributo `onclick="..."`.
- **Oggetto evento**: `type`, `target`, `currentTarget`, `isTrusted` (true se generato dall'utente, false se dispatchato da script), `preventDefault()`, `stopPropagation()`.
- **Fasi**: **capturing** (dall'alto verso il target, terzo arg `true` o `{capture:true}`) → target → **bubbling** (dal basso). Default per la maggior parte: bubbling.
- **Generare eventi da JS**: `new Event('click')` + `element.dispatchEvent(ev)` → l'evento ha `isTrusted === false` (artificiale).
- **Eventi comuni**: `click`, `dblclick`, `contextmenu` (tasto destro), `mouseover/mouseout`, `keydown/keyup`, `submit`, `focus`, `DOMContentLoaded` (DOM costruito), `load` (pagina caricata), `resize`, `scroll`.
- **Delegazione**: un listener sul genitore gestisce eventi dei figli (efficiente, funziona per elementi futuri): verificare `e.target.matches(...)`.

**Script defer/async**: `defer` = scarica in parallelo, esegue dopo il parsing in ordine; `async` = esegue appena scaricato (ordina non garantita); module script è defer di default.

## 11. Asincrono: Promise, async/await, fetch (L11)

**Storage nel browser** (L11): **cookie** (accessibili via `document.cookie`, stringa di coppie `name=value` separate da `;`), **Web Storage** (`localStorage` persistente, `sessionStorage` per tab), **IndexedDB** (database NoSQL asincrono per grandi quantità di dati).

**Callback**: funzione passata come argomento; **callback hell** con annidamenti.

**Promise**: oggetto che rappresenta un'operazione asincrona futura; stati pending → fulfilled/rejected. Modello **produttore/consumatore**: il produttore (executor) esegue il lavoro lento e chiama resolve/reject; il consumatore registra `.then()` e riceve il risultato quando disponibile.

- `new Promise((resolve, reject) => ...)`.
- **then(onFulfilled, onRejected)** → nuova Promise (chaining).
- **catch** = then(null, onRejected).
- **finally** = sempre.
- Chaining: ogni then restituisce Promise; valori restituiti si propagano.
- Metodi statici: `Promise.all` (tutte, prima reject vince), `Promise.allSettled` (tutte esiti), `Promise.race` (prima), `Promise.any` (prima risolta; se tutte rifiutano → `AggregateError`).

**async/await**: sugar su Promise. `async` funzione restituisce sempre Promise; `await` pausa fino a risoluzione. try/catch per errori. Parallelismo: Promise.all con await.

**Richieste di rete**:

- **XMLHttpRequest**: API storica (open/send/onload).
- **fetch(url, options)**: restituisce Promise<Response>. Opzioni: method, headers, body, mode, credentials.
- Risposta: `ok`, `status`, `statusText`, `headers.get`.
- Corpo: `response.json()`, `.text()`, `.blob()`, `.arrayBuffer()`, `.formData()` — tutti Promise; il corpo è leggibile **una sola volta** (consumato).
- fetch non rigetta su 404/500 (solo su errori di rete) → controllare `ok`.

---

## 12. Web statico e dinamico, CGI, PHP (L12)

**Web statico**: file serviti tali e quali. **App web statiche**: HTML/CSS/JS puri (site generator, SPA[^SPA]). **Limiti**: niente personalizzazione per utente, niente dati dinamici, niente DB[^DB]; tutto è pre-renderizzato.

**Programmazione server-side**: il server genera pagine on-the-fly per ogni richiesta (logica, DB, sessioni).

**CGI[^CGI] (Common Gateway Interface)**: standard per delegare a un programma esterno la gestione di una richiesta.

- Flusso: richiesta → web server avvia il programma con env vars (REQUEST_METHOD, QUERY_STRING…) e stdin → il programma scrive header HTTP + corpo su stdout → il server inoltra. Lo script è un eseguibile con **shebang** (`#!/bin/bash`, `#!/usr/bin/php`…) che indica l'interprete.
- Input: env + stdin; output: header + corpo su stdout.
- **Limite**: un processo per richiesta → costoso ad alto traffico; inoltre scrivere HTML su stdout è macchinoso e il parsing di query string/corpi è manuale.

**Server-side scripting**: linguaggi integrati nel server o con fastcgi: PHP[^PHP], Python, Node… Esistono anche linguaggi con delimitatori nel template: **JSP**[^JSP] (Java), **ASP[^ASP]/ASP.NET** (Microsoft), **ERB**[^ERB] (Ruby).

**PHP**: delimitatori `<?php ?>`; variabili `$x`; gestione richieste con superglobali `$_GET`, `$_POST`, `$_REQUEST`, `$_SESSION`, `$_COOKIE`; `echo`, include.

**Architettura NGINX + PHP-FPM**[^FPM]: NGINX è web server/reverse proxy; non esegue PHP da solo: passa le richieste `.php` al PHP-FPM (FastCGI Process Manager, in ascolto su porta **9000**) che esegue lo script e restituisce l'output. Vantaggio: processo PHP persistente, pool di worker.

**Duplicazione dei dati**: le API dei linguaggi server-side duplicano spesso le strutture già disponibili (es. dati di richiesta in env + stdin + superglobali); il web come «bus» ha generato una duplicazione enorme di dati/protocolli (stima: ~9TB di traffico web duplicato). Le **variabili d'ambiente** (env vars) sono il canale standard per passare configurazione al programma CGI.

---

## 13. Node.js (L13)

**JavaScript in ambiente server**: Node = runtime V8 fuori dal browser (dal 2009). Stesso linguaggio, API diverse. Altri runtime: **Deno** (Node-compatible, TypeScript nativo, sicuro di default) e **Bun**.

**Gestione multi-threaded delle richieste**: modello classico thread-per-request (Apache) vs event loop. Node: **single-threaded event loop** + non-blocking I/O: le operazioni I/O sono delegate al kernel/**worker thread** (thread pool libuv), il risultato arriva nell'**event queue** e viene eseguito dal loop quando il thread principale è libero.

**Filosofia**: «JavaScript ovunque»; ecosistema npm enorme; package.json.

**Single-threaded event loop**: fasi (timers, pending callbacks, poll, check…); codice sincrono blocca tutto → evitare operazioni lunghe sul thread principale.

- **Vantaggi** (es. accessi frequenti al DB): I/O non bloccante → l'unico thread non attende le query e gestisce altre richieste; niente overhead di creazione thread, memoria per thread bloccati, context switching; alta concorrenza per carichi I/O-bound; assenza di esecuzione concorrente → niente race condition sullo stato condiviso.
- **Svantaggi**: operazioni CPU[^CPU]-bound o I/O sincrono bloccano l'intero event loop (per CPU-intensive servono worker thread/cluster).
- **Multi-threaded (thread-per-request, es. Apache)**: ogni thread resta bloccato in attesa dell'I/O DB → spreco di memoria e context switching; meno efficiente e scalabile di un modello event-driven per carichi I/O-bound.

**Installazione**: da nodejs.org o nvm; `node file.js`, REPL[^REPL]. Creare un progetto: `npm init` (package.json; `npm init -y` default, `npm init es6` per moduli ESM[^ESM]). Le dipendenze finiscono in **node_modules** (ecosistema npm con ~**2,1 milioni** di pacchetti pubblicati).

**Debugging in VS Code**: launch.json, breakpoint, debug console; **Auto Attach** (debug automatico dei processi Node); **nodemon** per il riavvio automatico al cambio file.

**Node vs browser**: niente window/DOM; globali: `process`, `__dirname`, `require`/import; moduli CommonJS vs ESM.

**npm**: gestore pacchetti. `npm install pkg` (dipendenza), `-D` dev, `-g` globale. `package.json`: name, version, scripts, dependencies, devDependencies, type. `package-lock.json` fissa le versioni. **`node_modules`**: cartella dove npm installa le dipendenze; **non va versionata su Git** (nessun vantaggio: spreco di spazio, Git lento, niente aggiornamenti automatici, possibili incompatibilità tra OS per pacchetti nativi).

**Distribuire un pacchetto**: `npm publish`.

**Prima app web**: `http.createServer((req,res)=>...)`, `listen(3000)`.

**Debugging in VS Code**: launch.json, breakpoint, debug console.

---

## 14. Web app con Node.js (L15)

**Server HTTP in Node puro**: modulo `http`, `createServer`, parsing URL con `new URL(req.url, base)`. Node fornisce astrazioni per richieste (**`http.IncomingMessage`**) e risposte (**`http.ServerResponse`**: `writeHead`, `end`, `write`).

**Routing manuale**: switch su `req.method` e `req.url`:

- Percorsi: esatti, prefissi, parametrici (`/users/:id` estraendo l'id).
- Metodi HTTP per risorsa.
- File statici: leggere il file con `fs.readFile` (o stream) e servire con Content-Type corretto; decodificare la query con `decodeURIComponent`.
- Oltre il caso semplice: 404 di default, gestione errori.

**Template engine**: separare logica HTML. **Pug** (jade): sintassi **whitespace-sensitive** (indentazione significativa), tag come testo, `#{espressione}` interpolazione, `!{}` non escaped, attributi, classi `div.cls`, id `#id`. Rendering: `pug.renderFile('file.pug', locals)` restituisce l'HTML generato.

- **Include**: `include partial`.
- **Ereditarietà**: `extends layout` + `block content`.
- **Locali**: variabili passate al render.
- **Condizionali** `if/else`, **iterazioni** `each`.
- Altri: EJS[^EJS], Handlebars, **Nunjucks** (sintassi simile a Jinja2), SquirellyJS, LiquidJS, Eta, **Haml** (nato per Ruby).

**Parsing del body**: per POST leggere chunk (`req.on('data')`, `req.on('end')`), assemblare la stringa, poi parsing: JSON `JSON.parse`, form urlencoded `querystring.parse`. Limitare la dimensione.

**Anatomia web app tipica**: router → controller → logica/dati → template → risposta.

---

## 15. Sessioni in Node.js (L16)

**HTTP e session tracking**: HTTP stateless → per riconoscere l'utente serve un identificatore transported: **cookie** o **URL rewriting**.

**Sessioni basate su cookie**: il server manda `Set-Cookie: session=<dati firmati>`; il browser rimanda il cookie a ogni richiesta. Login: verificare credenziali → impostare cookie con identità. Verifica: leggere il cookie a ogni richiesta. Propagazione: cookie automatico. L'approccio **naive** (conservare i dati direttamente nel cookie) richiede un **parseCookies** lato server per estrarre le coppie.

**Limiti cookie**: dimensione (~**4096 byte** per cookie, ~20–50 cookie per dominio), visibili/manipolabili dal client (**tampering**) se non firmati → usare **cookie firmati** (firma del server), sicurezza, invio a ogni richiesta. Standard: **RFC[^RFC] 6265**.

**Attributi di sicurezza dei cookie**:

- **`HttpOnly`**: il cookie non è accessibile da JavaScript (`document.cookie` non lo mostra) → un XSS[^XSS] non può rubarlo; va impostato dal server in `Set-Cookie` (es. cookie di sessione).
- **`Secure`**: il cookie viene inviato solo su HTTPS.
- **`SameSite`**: controlla se il cookie è inviato nelle richieste cross-site → mitigazione **CSRF**[^CSRF]. Valori: **`Strict`** (mai in richieste cross-site), **`Lax`** (default moderno: inviato solo su navigazioni top-level GET, non su POST/iframe/subresource cross-site), **`None`** (sempre inviato, richiede `Secure`).

**Sessioni lato server**: il server tiene lo stato (in memoria, DB, Redis); al client va solo un **session id** (cookie o URL rewriting).

- Flusso: login → crea sessione sul server → manda id → il client rimanda → il server recupera lo stato.
- Implementazione da zero in Node: mappa id→stato, cookie `sid`, generazione id casuale.
- **Logout da tutti i dispositivi** ("slogga da tutto"): sì, è possibile — si invalidano lato server **tutte le sessioni associate all'utente** (cancellando o marcando come scaduti i record nello store). I browser conservano il cookie ma alla richiesta successiva il server non trova la sessione valida e chiede nuovo login (non si possono cancellare attivamente i cookie da un dispositivo remoto).
- **Metodi di session tracking**: cookie (default), URL rewriting (`;sid=` nel path, per client senza cookie), hidden field nei form.

---

## 16. Express (L17)

**Framework vs libreria**: libreria = la chiami tu; **framework** = inversone di controllo, il framework chiama il tuo codice (**legge di Hollywood**: «non chiamare il codice estraneo, chiama il tuo» → il framework chiama i tuoi handler). **IoC**: il framework possiede il flusso, tu registri handler.

**Componenti dei web framework**: routing, middleware, template, gestione errori, utility. **Framework opinionati** impongono struttura.

- **Pro** di un framework opinionato: avvio rapido e "convention over configuration", struttura coerente tra team, funzionalità integrate (routing, form, DI[^DI]). **Contro**: minore flessibilità per casi fuori standard, lock-in tecnologico, curva di apprendimento iniziale più ripida.

**Express** (framework **non opinionato**/**unopinionated**: non impone struttura, routing e middleware minimi):
```js
const app = express();
app.get('/', (req, res) => res.send('ciao'));
app.listen(3000);
```

- **Routing**: `app.METODO(path, handler)`. Route path: stringhe, parametri `:id`, regex.
- **Parametri di route**: `req.params.id`.
- **Più handler per route**: concatenati in ordine.
- **Route concatenabili**: `app.route('/x').get(...).post(...)`.
- **Router modulari**: `express.Router()` per sotto-app con il proprio prefix.

**Metodi della risposta**: `res.send`, `res.json`, `res.jsonp`, `res.status().send`, `res.sendStatus`, `res.redirect`, `res.sendFile`, `res.download`, `res.end`, `res.set`.

**Rendering template**: `res.render('view', locals)`. I dati condivisi da tutti i template si mettono in **`res.locals`** (middleware che vi scrive proprietà).

**Ciclo richiesta-risposta**: richiesta → middleware in ordine → handler → risposta; se next() non chiamato e nessuna risposta → hang.

**Middleware**: funzione `(req, res, next)`. Si applica con `app.use`. Ordine = priorità. Usi: logging, auth, parsing, static.

**Gestione errori**: middleware con **4 parametri** `(err, req, res, next)`; se un handler chiama `next(err)` salta agli error handler. Error handler personalizzati alla fine. **Express 5**: i promise rigettati dagli handler vengono passati automaticamente all'error handler (niente più try/catch o next(err) manuale per gli async). **Rotta catch-all** in coda (`app.get('/*splat')`) → risponde 404 renderizzando la pagina d'errore.

**Middleware utili**:

- `express.static(dir)`: serve file statici.
- `express.urlencoded({extended})`: parse form nel body.
- `express.json()`: parse JSON body.
- `express-session`: sessioni lato server con cookie sid.
- `cookie-parser`: legge cookie.
- **Flash message**: messaggi one-shot tra redirect (session-based), es. middleware **connect-flash**.

---

## 17. ORM/Sequelize e app Express (L18)

**Object-Relational Mapping**: mappa tabelle→classi, righe→oggetti; astrae il SQL[^SQL]. Permette di persistere oggetti, gestire transazioni e strategie di caching; benefici: meno boilerplate, più produttività, cambio RDBMS[^RDBMS] più facile. Esempi: **Hibernate** (Java), **Entity Framework** (C#), **SQLAlchemy** (Python), **Propel** (PHP), **Active Record** (Rails), **Sequelize**, **Prisma**, **TypeORM** (Node). I framework opinionati a volte includono un proprio ORM[^ORM].

**Sequelize**: ORM per Node.

- **Modelli**: `sequelize.define('User', { attrs })` o classe estesa `Model`; tipi di campo, opzioni. Le tabelle prendono il **nome plurale** del modello (salvo override); prima controlla se la tabella esiste, poi `CREATE TABLE IF NOT EXISTS`.
- **Sincronizzazione**: `sequelize.sync()` crea/aggiorna tabelle (force per ricreare; alter per modificare).
- **CRUD**[^CRUD]: `create`, `findAll`, `findOne`, `findByPk`, `update`, `destroy`.
- **Associazioni**: `hasMany`, `belongsTo`, `hasOne`, `belongsToMany` con chiavi esterne e through (relazioni uno-a-uno, uno-a-molti, molti-a-molti); operatori di query con `Op` (es. `Op.like`).
- **Pro**: produttività, portabilità, validazioni. **Contro**: overhead, SQL nascosto, learning curve, performance su query complesse (es. problema **N+1**: una query per ogni elemento di una lista invece di una query con join).

**Organizzazione app Express**: cartelle routes/controllers/models/views; separazione responsabilità.

**Configurazione**: `dotenv` e `.env` per segreti e porte; `app.set('view engine')`.

**To-do List con Express**: modelli, rotte CRUD, sessioni, template.

---

## 18. REST API (L19)

**Dal server-centric a due componenti**: frontend (SPA/app) e backend API separati; comunicazione via HTTP/JSON.

**API e REST**[^REST]:

- **REST** (REpresentational State Transfer): stile architettuale su risorse identificabili da URI.
- **Fondamenti**: risorse con URI; rappresentazioni (JSON); stato through transfer; stateless; cache controllata; interfaccia uniforme.
- Metodi: GET (leggere), POST (creare), PUT (sostituire), PATCH (modificare), DELETE. Codici: 200/201/204/400/401/404/409/500.
- **Risorse nidificate**: `/users/1/posts` (evitare di esagerare).
- **Archetipi di risorse**: collection (`/photos`), item (`/photos/1`), store, controller, representation.
- **Query string**: filtering `?color=red`, paginazione `?page=2&limit=20`, sorting.

**Implementazione**: Express + router per risorsa; validazione input; serializzazione JSON.

**Sicurezza: token e JWT**[^JWT]:

- API stateless → autenticazione con **token** inviato in `Authorization: Bearer <token>`.
- **Flusso token-based**: 1) client invia username/password alla API; 2) API valida le credenziali e genera un token; 3) token restituito al client; 4) il client lo rimanda in ogni richiesta autenticata nell'header `Authorization`; 5) la API verifica il token prima di rispondere.
- **JWT** (**JSON Web Token**, RFC 7519): header.payload.signature (tre parti separate da `.`, codificate in **Base64Url** — codifica, **non cifratura**: header e payload sono leggibili da chiunque, la sicurezza sta nella firma). Header JSON con `alg` e `typ`; payload con claims (`sub`, `exp` scadenza); firma = hash di header.payload + secret (HS256[^HS256]) o chiave privata (RS256[^RS256]). Verifica firma = autenticità/integrità. Scadenza `exp`.
- Con Express: libreria **`jsonwebtoken`** per firmare/verificare i JWT; middleware che verifica il JWT e popola req.user; rotte protette. Logging delle richieste con **`morgan`** (es. `morgan('dev')`).

**Regole di design REST**: nomi plurali per collezioni, kebab-case, no verbi negli URI, versione nell'URI o header, errori consistenti, paginazione, idempotenza. **Hyperlink/HATEOAS**[^HATEOAS]: le risposte possono includere link alle azioni/risorse correlate, così il client non deve codificare gli URI.

**Testing API**: strumenti come **Postman** (collections di richieste, environment, test automatici) o curl per verificare endpoint e status code.

**OpenAPI (intro)**: spec YAML[^YAML]/JSON che descrive endpoint, parametri, risposte, schemi → documentazione, client e server generati. Strumenti: **Swagger Editor**, **Swagger Codegen** (stub server/client), **Swagger UI**[^UI] (doc interattiva). In Express: **swagger-jsdoc** (genera la spec da annotazioni nei commenti) + **swagger-ui-express** (serve la Swagger UI su un path, es. `/api-docs`).

---

## 19. API: documentazione, evoluzione, hardening (L20)

**OpenAPI**:

- Cos'è: specifica machine-readable per REST API (OpenAPI Spec 3.x, prima Swagger).
- Struttura: `info`, `servers`, `paths`, `components` (schemas, securitySchemes).
- **Paths**: ogni endpoint con metodi, parametri, risposte, esempî; `$ref` per riusare.
- Strumenti: Swagger UI, code generation (client/server stub).
- **OpenAPI-driven development**: prima la spec, poi implementazione; contract-first.

**Il contratto API**: la spec è il contratto tra provider e consumer; cambiandolo si rompono i client.

**Evoluzione API**:

- Perché evolvono: nuovi requisiti, bug, ottimizzazioni.
- **Cambiamenti sicuri** (adding fields/endpoints, nuovi enum) vs **breaking** (rimuovi campi, cambi tipi/significato, cambi URI/metodi).
- **Versionamento**: URI (`/v1/`), header (`X-API-Version: 2` o `Accept: application/vnd.academy.tasks.v2+json`), media type; retrocompatibilità e finestra di deprecazione. Regola pratica: aggiungere senza versionare, rimuovere o ridefinire con versionamento; non versionare per ogni piccolo cambiamento.
- **Deprecation e sunset**: ciclo di vita di una versione: **Active** (funziona, da usare) → **Deprecated** (funziona ma i client devono migrare) → **Sunset** (funziona, data di rimozione annunciata) → **Removed** (non più disponibile). Annunciare con header `Deprecation` e `Sunset`, documentazione, periodo di convivenza, rimozione.

**OWASP[^OWASP] API Security Top 10** (2023):

1. **BOLA**[^BOLA] (Broken Object Level Authorization): manca controllo che l'utente possieda l'oggetto → sempre verificare ownership.
2. **Broken Authentication**: token deboli/scaduti non verificati.
3. **Broken Object Property Level Authorization**: masse assignment / excess data exposure (accetti o restituisci più proprietà del dovuto); mitigazione con **DTO[^DTO]/schema** espliciti invece di restituire il modello direttamente.
4. **Unrestricted Resource Consumption**: niente limiti su richieste/dimensioni.
5. **Broken Function Level Authorization**: ruoli non controllati sulle funzioni.
6. **Unrestricted Access to Sensitive Business Flows**: flussi di business abusabili (es. scalping).
7. **SSRF**[^SSRF]: l'app fetch URL controllati dall'utente → whitelist.
8. **Security Misconfiguration**: header/CORS[^CORS]/error verbose.
9. **Improper Inventory Management**: API vecchie/dimenticate.
10. **Unsafe Consumption of APIs**: fidarsi ciecamente delle risposte di API terze.

**Rate limiting**: limitare richieste per client (token bucket, sliding window); in Express con il middleware **`express-rate-limit`**; header `RateLimit`; 429 Too Many Requests; protegge da abuse/DoS/brute force.

**Osservabilità**:

- **Health check** (`/health`) e metriche (latenza, error rate, saturazione); es. **Spring Boot Actuator**: `GET /actuator/health` (stati UP/DOWN/OUT_OF_SERVICE/UNKNOWN) e `/actuator/metrics`.
- **Logging**: strutturato, con request id; non loggare segreti (password, token, header Authorization, dati personali, corpi completi); tracciare errori e accessi, fallimenti di auth/autorizzazione, violazioni di rate limit, uso di API deprecate, azioni amministrative.---

# PARTE 3 — CMS, TYPESCRIPT, TOOLING, SPA, ANGULAR, DESIGN, REAL-TIME, A11Y, SICUREZZA, TESTING

## 20. CMS headless e GraphQL (L21)

**Sfide dei contenuti**: cambiano spesso e crescono molto; chi li cura non è sviluppatore; versioni e workflow difficili.

**CMS**[^CMS] = web app per modifica collaborativa, organizzazione e pubblicazione di contenuti via UI, senza codice. Funzionalità: web publishing, editor WYSIWYG, version control, ricerca/retrieval, auth con gruppi di permessi, media manager, temi/plugin (estensibilità e personalizzabilità).

**Architetture**:

- Tradizionale: **CMA**[^CMA] (gestione) + **CDA**[^CDA] (delivery), monolite → facile da gestire ma poco flessibile, canali limitati.
- **Headless CMS**: solo CMA + API; la presentazione è a carico del client → qualsiasi canale.
- **Decoupled CMS**: CMA e CDA disaccoppiate ma con CDA inclusa (es. WordPress oggi).

**Sicurezza CMS**: stesso CMS su molti siti → una vulnerabilità colpisce tutti (es. SQL injection WordPress 3.7.3–5.8.3, Joomla) → aggiornare sempre.

**Diffusi**: WordPress (~43% web), Joomla, WooCommerce, MediaWiki. Headless: Strapi (Node), Wagtail (Django), Ghost (Node), CrafterCMS (Java).

**Strapi**: `npx create-strapi-app`, `npm run develop`; content type via GUI[^GUI]; relazioni; REST generata: `GET/POST /api/:pluralApiId`, `GET/PUT/DELETE /api/:pluralApiId/:id`; token API con permessi per risorsa, header `Authorization: Bearer`; query params `populate`, `fields`, `filters` (`$eq`, `$gte`, `$contains`, `$containsi`), `sort`, `pagination`.

**GraphQL**: linguaggio di query per API (Facebook, 2015). Limiti di REST: **over-fetching** (campi non usati), **under-fetching** (richieste multiple per risorse collegate), evoluzione/versioning.

- **Query**: il client dichiara esattamente i campi desiderati e il server risponde con esattamente quei dati; la risposta ha la stessa forma della query. Sintassi: `query { professors { data { attributes { lastName } } } }` — si può attraversare relazioni (es. professori + titoli dei loro corsi) in una sola query. **Filtri** tipo SQL: `courses(filters: { credits: { gte: 6 }, or: [{ title: { containsi: "Web" } }] }) { data { attributes { title, credits } } }`.
- **Operazioni GraphQL**: **Query** (lettura, come GET), **Mutation** (scrittura, come POST/PUT/DELETE), **Subscription** (aggiornamenti in tempo reale via WebSocket). Il corso non richiede la specifica GraphQL né come scrivere query, ma sapere cos'è una query e il confronto con REST.
- Playground Strapi su `/graph` (plugin GraphQL) per eseguire le query.

**Static site generation**: quando i dati cambiano poco, un CMS spreca cicli. Generatori renderizzano le pagine una volta al cambio dati e servono file statici: Hugo (Go), Gatsby (React), Jekyll (Ruby), Pelican (Python), Zola (Rust).

---

## 21. TypeScript (L23)

**JS e tipi**: dinamicamente tipizzato, debolmente tipizzato, cast impliciti (`"100" - 1 + "42"` = "9942"). Con la complessità: bug subdoli a runtime, IDE[^IDE] poco utile, manutenibilità scarsa.

**Transpiler**: linguaggi che compilano a JS standard (CoffeeScript, TS, Dart, Elm). **TypeScript** (Microsoft, 2012, Hejlsberg): superset di JS con typing statico; il JS valido è TS valido. Install: `npm i -g typescript`, compilatore `tsc`, estensione `.ts`.

**Downleveling**: tsc riscrive feature moderne in versioni vecchie (default target ES3; `--target es6`); preserva commenti/indentazione.

**Dichiarare tipi**:

- Primitivi `string`, `number`, `boolean`; errori di assegnazione TS2322.
- Array `type[]`.
- **`any`**: rinuncia alla verifica.
- Funzioni: tipi di parametri e di ritorno; errori TS2345.
- **Inferenza** dal contesto; implicit any errore con `noImplicitAny` (TS7006). Il tipo inferito alla prima assegnazione resta fisso: `let x = (a: string, b: number) => ...` ha tipo `(a: string, b: number) => string` → riassegnare `(a: number, b: number) => number` **non compila**. Variabile non inizializzata = `undefined` (`typeof x` → `"undefined"`).
- **Object type**: `{name: string, credits: number}`; proprietà mancante TS2453, sconosciuta TS2353.
- Proprietà opzionali `?` (valore undefined da gestire).
- **Union types** `A | B`: operazioni valide solo per tutti i tipi; **narrowing** con `typeof`, `Array.isArray`.
- **Type alias** `type X = ...` (DRY[^DRY]); **interface** per object type.
- **Typing strutturale**: compatibilità per struttura, non nomi (Java è nominale).
- Interfacce estendibili con `extends`; types non riapribili (TS2300), interfacce sì (dichiarazioni fuse).
- **Intersection types** `A & B`.
- **Type assertions** `x as T`: solo compile-time, non enforce a runtime.
- **Literal types** `"center" | "left"`; **enum** costanti nominate numerate da 0.
- **Function types**: `(x: string, mode: boolean) => string`.

**Generics** (motivazione: scrivere codice riutilizzabile che funziona con una varietà di tipi senza perdere il tipo): type variables `<T>` preservano il tipo (identity function); più type variables; array parametrici `T[]`; classi generiche; **vincoli** `T extends Animal`.

**void** (ritorno di funzioni senza valore), **unknown** (qualunque valore ma nessuna operazione senza narrowing), **never** (rami irraggiungibili, funzioni che lanciano sempre).

**Strictness**: `noImplicitAny`, `strictNullChecks` (null/undefined = billion dollar mistake); strict mode di default nelle versioni moderne.

---

## 22. Frontend Tooling (L25)

**Tooling** = strumenti che automatizzano pre/post-processing CSS, bundling, minificazione, dev server, build.

**Pre-processor** (Sass, LESS[^LESS], Stylus): compilano una sintassi estesa a CSS (variabili ecc.). **Post-processor** (PostCSS): trasforma CSS esistente: **downleveling** (riscrittura di sintassi moderna in CSS compatibile coi target definiti via **browserslist**: es. `oklch()`→`rgb()`, flattening del nesting, pseudo-classi recenti), autoprefixing (`-webkit-`), ottimizzazioni, convenzioni.

**Sass** («CSS with superpowers», 2006, il più diffuso): `npm i -g sass`, `sass in.scss out.css`. Sintassi **SCSS**[^SCSS] (`.scss`, superset CSS) e **Indented** (`.sass`).

- **Variabili** `$x` sostituite a compile-time.
- **Nesting** (eccesso = cattiva pratica, CSS troppo specifico).
- **Mixin** `@mixin`/`@include` con parametri default.
- **Moduli** `@use`, **partials** `_file` (non generano CSS).
- **Liste** e **mappe** chiave-valore.
- Controllo: `@if/@else`, `@each`, `@for`, `@while`.

**CSS frameworks**: risolvono layout/tipografia/componenti/reset ripetuti. Bootstrap (Twitter), Tailwind (utility-first), Materialize, Foundation, Bulma, PureCSS. Uso: import file CSS (proprio o CDN, con implicazioni privacy). Personalizzazione: ricompilazione variabili o override.

**Bundling**: combina più file in uno → meno richieste HTTP (latenza; caching aiuta solo dai caricamenti successivi). Ordine di concatenazione conta. Bundler: Webpack, Rollup, Parcel (pre-ES[^ES] modules).

- **Tree shaking**: elimina codice morto analizzando import/export.
- **Minificazione**: rimuove spazi/accorcia nomi (React 85→25 kB ~70%; Moment 151→75 kB ~50%).

**Vite** («veet»): dev server (live reload) + build tool. `npm create vite@latest`; script `dev`, `build` (tsc && vite build), `preview`. Sass: basta installare e importare. Build: analisi risorse usate, compilazione Sass/TS, bundling, minificazione, **fingerprinting** (hash del contenuto nel nome file, es. `main.a3f9c2e.js`: cambiando il contenuto cambia il nome → cache TTL lunghe/`immutable` senza staleness, il build riscrive i riferimenti in HTML/CSS/JS; svantaggi: richiede pipeline di build affidabile e non vale per risorse non referenziate staticamente), output in `/dist` con index.html aggiornato.

---

## 23. Single Page Applications (L26)

**Multi-pagina**: ogni navigazione = full-reload. **SPA**: l'intera app è caricata alla richiesta iniziale; la navigazione aggiorna dinamicamente la vista senza ricaricare; thick client, JavaScript-intensive; i dati vengono fetchati da un backend (es. REST).

**Client-side routing**: gestione views lato client: aggiornamento URL, rendering contenuto, **History API** per back/forward. Componenti: **Router** (mappatura URL→views), **view rendering**, **history management**.

**SPA vanilla**: documento con `<div id="app">` + script module; navbar/footer fissi, contenuto dinamico. Rotte: oggetto `{path: {title, render}}`; funzione router su `location.pathname` che imposta title e innerHTML; fallback `history.replaceState` a `/`. Link interni con attributo `data-link`: listener su click → preventDefault + `history.pushState` + router. Router eseguito su `popstate` e `DOMContentLoaded`.

**Componenti**: decomporre UI in componenti modulari: **modularità**, **incapsulamento** (stato, logic, layout, stili), **riusabilità**. Custom Elements: classe che estende HTMLElement + `customElements.define`.

**Perché SPA**: UX[^UX] dinamica simile desktop (caricamento iniziale lento, successivi veloci); carico server ridotto (solo dati, no HTML ripetuto).

**AJAX**[^AJAX] (Asynchronous JavaScript And XML[^XML]) con XMLHttpRequest: storico, oggi sostituito da Fetch API ma ancora comune.

**Sfide SPA**: state management, boilerplate DOM manipulation, router elementare (niente rotte parametriche/redirect), rendering inefficiente (ridisegnare tutto). → **Frontend framework**: Angular, React, Vue, Ember, Svelte: soluzioni pronte + tooling + modo standardizzato.

---

## 24. Angular (L27–29)

**Angular**: framework Google, opinionated «batteries included» (DI, routing), tooling forte, migration support, impone TypeScript e best practice. v2.0 nel 2016; v22 giugno 2026. CLI[^CLI]: `npm i -g @angular/cli@22`; `ng new app --style=scss --routing --ssr=false`; `ng serve` → localhost:4200. Estensione Angular Language Service.

**Componenti**: mattoni dell'app (albero di componenti). Classe TS con decoratore `@Component({selector, template, styles})`; standalone di default. `selector` = dove renderizzarlo. `templateUrl`/`styleUrl` per file esterni. Interpolazione `{{expr}}`. **Signals**: `signal(0)`, lettura `counter()`, `set()`, `update()`; Angular traccia i signal letti nei template (OnPush default in v22). Bootstrap in `main.ts`: `bootstrapApplication(AppComponent, appConfig)`, con `appConfig: ApplicationConfig` in `app.config.ts` (es. `provideRouter(routes)`).

**Composizione**: `ng generate component`; usare un componente = importarlo nella proprietà `imports` e usare il suo selector. Eventi: `(click)="increment()"`.

**Control flow template**: `@if/@else`, `@for(...; track ...)` con `@empty` (prima di Angular 17: ngIf/ngFor).

**Comunicazione**:

- **input()**: signal read-only dal padre, con default; **property binding** `[prop]="expr"` (per oggetti/array serve il binding, non l'interpolazione). In React/Vue: Props.
- **output()**: canale figlio→padre; restituisce `OutputEmitterRef`; `emit()`; padre ascolta `(evento)="handler($event)"`.

**Routing**: `provideRouter(routes)` in app.config; `Routes` = array di `{path, title, component}`; **RouterOutlet** rende il componente della rotta; **RouterLink** per navigare senza reload (href tradizionale = reload, vanifica la SPA); **RouterLinkActive** + `[routerLinkActiveOptions]={exact:true}` per evidenziare il link attivo.

**Form** (3 modi):

- **Template-driven**: `[(ngModel)]` («banana in a box» = two-way binding).
- **Reactive**: `FormGroup`/`FormControl` nel componente, `[formGroup]` + `formControlName` nel template.
- **Signal forms** (v21+, stabili v22): `form()` + direttiva `FormField`, sincronizzazione automatica.
- Submit: `(ngSubmit)`.

**Servizi e DI**: servizio = classe di logica condivisa (niente template/stili). **DI**: separare costruzione dall'uso; consumer/provider. `@Injectable({providedIn:'root'})`; iniezione con `inject()` o costruttore. Da Angular 22 anche decoratore **`@Service()`**: root provisioning di default, singleton, lazy, tree-shakable; niente DI via costruttore (solo inject()).

**Route Guards**: `canActivate`, `canMatch`, `canLoad`, `canDeactivate`; più guard in parallelo, tutti devono restituire true; esiti: true / false / **UrlTree** (redirect). Con più guard usare sempre UrlTree (no Router.navigate, race condition).

**HttpClient e interceptor**: `provideHttpClient()`; metodi per verbo; restituiscono **Observable** (RxJS). Promise = un valore; Observable = più valori nel tempo (retry, valori parziali). `subscribe({next, error, complete})`; executor eseguito solo alla subscription; errori = completamento (complete non chiamato);subscription da chiudere. **Interceptor** = middleware sulle richieste in uscita: `(req, next) => ...`; per header auth (JWT), caching, logging; `withInterceptors([...])`; `withFetch()` per usare Fetch API.

**Change detection**: meccanismo che sincronizza DOM e stato. Zoneless di default da v21 (niente Zone.js); notifiche da signal, eventi, input, richieste esplicite. Strategie: **Eager** (controllato a ogni traversal) vs **OnPush** (solo con nuovi input/signal cambiati; default v22; salta sottoalberi).

**Signals**: variabili reattive che notificano i consumatori. Scrivibili (`signal`, set/update) e **computed** (derivati, read-only, auto-aggiornati). **Effect**: funzione rieseguita a ogni cambio dei signal che legge (tracciamento automatico), eseguita almeno una volta.

**To-do list Angular** (esempio d'esame): rotte con `canActivate: [authGuard]`; path parametrici `todos/:id`; authGuard → true o `router.parseUrl("/login")`. Signup/login: form reattivi con `Validators.required/minLength/maxLength`, errori mostrati solo con flag `submitted`; toast dal componente (contenitore esterno al Router). **AuthService**: stato in signal (user, token, isAuthenticated) inizializzato da localStorage con verifica scadenza (`verifyToken` controlla solo la scadenza; la firma si verifica solo nel backend perché il secret non può stare nel bundle); computed derivati; effect che sincronizza localStorage; revoca token impossibile senza elenco condiviso (backend non più stateless). Logout: componente senza template, redirect in ngOnInit. **RestBackendService**: HttpClient iniettato, header uniformi, Observable parametrico. **Auth interceptor**: `request.clone()` con header `Authorization: Bearer`. Pagina to-do: form reattivo per creare, fetch iniziale, cancellazione; `<app-todo-item>` con `@Input({required:true})` e `@Output()` EventEmitter; `@for` con `track item.id` ed `@empty`.

---

## 25. Color, Typography, Gestalt (L30)

**Percezione visiva**: retina con **bastoncini** (~120M, bianco/nero, notturna e movimento, periferia) e **coni** (~6M, colore; centro = alta acuità). Tre tipi di coni (blu/verde/rosso); rapporto di stimolazione → percezione continua. Centro: più sensibilità al rosso, pochi coni blu → difficile fuoco su piccoli oggetti blu; con l'età il cristallino assorbe più blu. Forme rilevate dai bordi (differenze luminosità/colore); bordi blu difficili. Lunghezze d'onda diverse si focalizzano a distanze diverse → fatica; colori saturi richiedono più fuoco dei pastello.

**Modelli di colore**: modello matematico che rappresenta colori come tuple.

- **CMYK**[^CMYK]: sottrattivo (inchiostri, stampato, luce riflessa).
- **RGB**[^RGB]: additivo (display, luce emessa); subpixel monocromatici osservati a distanza.
- **HSL**[^HSL]: coordinate cilindriche: Hue 0–360 (0/360 rosso, 60 giallo, 120 verde, 180 ciano, 240 blu, 300 magenta), Saturation 0–100% (100 puro, 0 grigio), Lightness 0 (nero)–50–100 (bianco).
- **Tint** + bianco, **shade** + nero, **tone** + grigio.

**Colori nella UI**: far risaltare, trasmettere significato (attenzione differenze regionali). Max ~6 colori, palette coerente. Regola **60-30-10** (primario/secondario/accento).

**Armonie**: monocromatica (tinte/toni/ombre di un colore), analoga (adiacenti, basso contrasto), complementare (opposti, alto contrasto), complementare divisa, triadica (120°).

**Psicologia**: nero = eleganza/potere; blu = affidabile; rosso = passione/energia/pericolo; verde = natura/salute/denaro (in Cina il denaro è rosso). Prove poche, differenze regionali.

**Tipografia**: **serif** (grazie, transizioni spesse/sottili: Times, Baskerville) vs **sans serif** (Aptos, Futura). **Ipotesi del serif**: serif più leggibili per testi lunghi (ancoraggi) ma le differenze individuali annullano l'effetto. La tipografia trasmette messaggi aggiuntivi; leggibilità = usabilità; alcuni font difficili per dislessia (Papyrus, Chiller). **Word Superiority Effect**: si riconosce la parola dalla forma; minuscolo più veloce del maiuscolo (forma meno distintiva) → mai maiuscolo per testi lunghi. Combinazioni: concordante (stessa famiglia), conflittuale (simili ma diversi), contrastante (distinti).

**Gestalt** («forma»): la mente percepisce tutto unitario, completa oggetti, vede connessioni; principi = euristiche, non leggi.

- **Similarità**: elementi con tratto visivo comune (forma, dimensione, colore, font, movimento) sembrano correlati; il colore prevale; per raggruppare e comunicare funzionalità.
- **Prossimità**: elementi vicini sembrano gruppo; whitespace potente; utile nei form (etichette sopra il campo = più sicuro; a sinistra con lunghezze simili e vicine; allineate a destra peggio per scannabilità); può ritorcersi contro (raggruppare non correlati).
- **Connessità**: elementi connessi/condividenti bordo = gruppo; prevale su prossimità e similarità (es. search box connessa a richieste recenti; step connessi in multi-step).
- **Regione comune**: elementi dentro un confine = gruppo.

**Gerarchia visiva**: organizzare gli elementi perché l'occhio segua l'ordine di importanza. Strumenti: colori, tipografia, Gestalt; F-pattern/Z-pattern occidentali; scala (grande = importante); colore/contrasto; raggruppamento implicito/esplicito.

---

## 26. Guidelines e principi HCI (L31)

**Linee guida HCI**[^HCI]: raccomandazioni dall'esperienza, non complete/universali, da tarare; servono a progettare e valutare. **Sovrapposizione**: i diversi insiemi condividono temi ricorrenti (prevenire gli errori, minimizzare il carico di memoria). Insiemi: regole d'oro Shneiderman, euristiche Nielsen-Molich, principi Holcomb e Tharp, successful guessing Polson e Lewis, domande Carroll e Rosson.

**8 regole d'oro Shneiderman**: strive for consistency; seek universal usability; offer informative feedback; design dialogs to yield closure; prevent errors; permit easy reversal of actions; keep users in control; reduce short-term memory load.

**10 euristiche Nielsen-Molich**: simple and natural dialogue; speak the user's language; minimize user memory load; consistency; feedback; clearly marked exits; shortcuts; good error messages; prevent errors.

**Dialogo semplice e naturale**: più semplice possibile ma non di più; less is more; legge di Hick (troppa info = sopraffazione); mappature e metafore naturali (modulo digitale come cartaceo). Semplificare troppo è dannoso (un controllo con molte funzioni).

**Lingua dell'utente**: parole/concetti familiari, non di sistema; lingua madre (localizzazione), anche icone; pubblico generico → parole comuni, dominio specializzato → termini specializzati; osservare dalla prospettiva dell'utente.

**Carico di memoria**: la memoria di lavoro umana è limitata; **riconoscere > richiamare**; descrivere formato, esempio, intervalli legali; niente «reinserisca a memoria»; menu a tendina per codici (province).

**Coerenza**: interna (stesse situazioni → stesse azioni), interna delle informazioni (stessa info stessa posizione), esterna (convenzioni).

**Feedback**: continuo, non solo errori; anche in caso di guasto; il peggiore è l'assenza; non troppo astratto (nome/dimensione/data file nel warning di sovrascrittura). Persistenza: toast che spariscono, avvertimenti con riconoscimento esplicito, feedback permanente. Tempi: <0,1 s istantaneo; <1 s flusso ininterrotto; 10 s limite attenzione; >10 s feedback cruciale con avanzamento. **Labor Perception Bias**: ci si fida di ciò che mostra il lavoro; attese brevi per compiti di alto valore → scetticismo; schermate di lavoro, «inganni benevoli».

**Uscite chiare e annullamento**: utente sempre al controllo; se >10 s interrompere; **Undo** per effetti collaterali.

**Scorciatoie**: poche regole; esperti con acceleratori (tasti comando, doppio clic = azione più comune, pulsanti dedicati, cronologia, default); devono essere imparabili e memorizzabili.

**Messaggi di errore**: opportunità, utente più motivato. Shneiderman: linguaggio chiaro, precisi, aiutano costruttivamente, educati. Evitare «ILLEGAL USER ACTION» ecc.; blaming del sistema. Livelli: utenti vs personale tecnico (codici, stack trace) → viste separate; link a supporto.

**Prevenire errori**: meglio che buoni messaggi; evitare situazioni prone (città da digitare, date formate). Slip vs mistake (Norman): **slip** = obiettivo giusto, esecuzione sbagliata, comportamento automatico, più frequenti negli esperti, capture errors (sequenza più frequente); annullamento facile preferibile al dialogo di conferma. **Mistake** = obiettivo inappropriato, modello mentale errato, più critici e difficili da rilevare.

**Aiuto e documentazione**: ideale senza manuale; manuale per competenza superiore; non giustifica design scadente; gli utenti non leggono i manuali (se lo fanno = panico); manuali online task-oriented con ricerca.

**Usabilità universale**: principianti/esperti, età, disabilità, variazioni internazionali; effetto **curb cut** (beneficio per tutti da design per una categoria).

**Dialoghi con chiusura**: gruppi con inizio svolgimento fine; feedback di completamento = **soddisfazione del compito** compiuto, sollievo e indicazione per il gruppo successivo (es. e-commerce: carrello → pagamento → conferma).

---

## 27. Real-time web (L32)

**Real-time** = requisito di latenza (non come si aggiorna ma quanto presto). Hard real-time = scadenze rigide (fuori programma). Soft/near real-time: gioco multiplayer ms, tracciamento postale minuti.

**Polling**: client ripete GET a intervallo T. Staleness max ~T, media ~T/2; tasso ~clients/T (10k client ogni 2 s = 5000 req/s anche a riposo). Endpoint normale, `Cache-Control: no-store`; è il comportamento del client a rendere «real-time». Ottimizzazioni: intervallo adattivo, pausa se documento nascosto, exponential backoff, jitter, stop alla rimozione componente, richieste condizionali (ETag/If-None-Match riducono il corpo ma non la richiesta). Retry: linear backoff (retry storm), linear jitter, exponential (ritarda retry utili), exponential jitter (meglio).

**Long polling** (RFC 6202): richiesta pendente; server risponde subito se dati nuovi, altrimenti attende o timeout → 204 No Content. Cursore di versione `?since=18`. Vantaggi: HTTP ordinarie, funziona dietro proxy, bassa latenza, fallback. Limiti: ogni evento = risposta completa + nuova richiesta; una richiesta pendente per client; gap tra richieste.

**SSE[^SSE] (Server-Sent Events)**: una sola risposta HTTP in streaming, solo server→client, testo UTF-8[^UTF-8], API `EventSource`. Content-Type `text/event-stream`; campi per riga: `event`, `data`, `id`, `retry`; `:` = commento; messaggi separati da righe vuote. Server: header + flushHeaders, listener rimosso alla chiusura. Client: `new EventSource(url)`, addEventListener per tipo, onerror, close. Riconnessione automatica con `Last-Event-ID`; il server decide replay o snapshot; la riconnessione da sola non garantisce zero perdite.

**WebSocket**: protocollo bidirezionale su TCP. Handshake HTTP con `Upgrade: websocket` → **101 Switching Protocols**; poi messaggi indipendenti in entrambe le direzioni. Solo canale: semantica applicativa a carico degli sviluppatori (tipi messaggio, schema, versioning, errori, correlation id, acknowledgement, idempotenza, auth per azione). Express con libreria `ws`: evento `upgrade` + handleUpgrade; `message` con buffer e isBinary (binario → close 1003). Browser: `ws:`/`wss:` secondo protocollo pagina.

**Confronto**: polling (snapshot ripetuti, latenza fino a T, semplice per aggiornamenti rari); long polling (un aggiornamento per risposta, compatibilità/fallback); SSE (eventi continui guidati dal server, una risposta in streaming); WebSocket (messaggi bidirezionali continui, connessione upgraded, interazione frequente).

**WebRTC**: per media in diretta la bassa latenza conta più della consegna perfetta; relay via WebSocket costoso. WebRTC: audio/video/screen share/data channel, connessione diretta peer-to-peer; serve un server per il **signaling** (che usa WebSocket).

---

## 28. Web Accessibility (L33)

**Definizione**: siti/strumenti usabili da persone con disabilità: percepire, capire, navigare, interagire, contribuire. Disabilità: uditiva, cognitiva, neurologica, fisica, del parlato, visiva. Benefici anche senza disabilità: schermi piccoli, disabilità temporanee, limitazioni situazionali. Caso di business + legge: **Legge Stanca** (IT), **WAD**[^WAD], **EAA**[^EAA].

**Catena**: contenuto, user agent, tecnologie assistive (screen reader), authoring tools, strumenti di valutazione.

**Standard W3C WAI**[^WAI]: **ATAG**[^ATAG] (authoring tools), **WCAG**[^WCAG] (contenuti), **UAAG**[^UAAG] (user agent); **ARIA**[^ARIA] per applicazioni ricche.

**Principi POUR**[^POUR]:

- **Perceivable**: alternative testuali (alt su img, aria-label, aria-labelledby; testo che trasmette lo scopo: «Search» sì, «Magnifying glass» no); alternative multimediali (trascrizioni, captions, audio description, LIS[^LIS]); contenuto presentabile in modi diversi (tag semantici, sequenze indipendenti dalla presentazione, adattamento colori/dimensioni); contenuto distinguibile (colore non unico mezzo, contrasto sufficiente, resize 400% senza perdita, immagini di testo evitate, audio controllabile).
- **Operable**: tutto da tastiera, focus non intrappolato; **bypass blocks** (skip link visibili al focus); abbastanza tempo (fermare/estendere timer, pausa contenuti in movimento, rimandare interruzioni, ri-autenticazione senza perdita dati); modalità di input diverse (gesti con alternative, etichette = entità nel codice per voce, target touch abbastanza grandi).
- **Understandable**: testo leggibile/comprensibile anche letto ad alta voce; lingua principale e passaggi identificati; definizioni per termini inusuali; linguaggio semplice; coerenza e prevedibilità (navigazione ripetuta stesso posto, stesse etichette); errori: istruzioni, messaggi, suggerimenti, help contestuale, rivedere/correggere/annullare invii.
- **Robust**: markup valido e interpretabile; markup semantico; **name, role, value** per componenti non standard.

**WCAG 2.2**: 13 linee guida sotto POUR, success criteria testabili, livelli **A** (minimo), **AA** (target del nuovo software), **AAA** (alto, difficile). Livelli superiori includono i precedenti. Es. 1.4.1 Use of Color (A), 1.4.4 Resize Text 200% (AA), 1.4.6 Contrast Enhanced 7:1 (AAA).

**Testing**: Dev Tools tab Accessibility, contrast checker (WebAIM), estensioni come WAVE[^WAVE].

---

## 29. Sicurezza delle applicazioni web (L34)

**Obiettivo**: confidenzialità, integrità, disponibilità di app e dati.

**Livelli**: **rete** (HTTPS, firewall, monitoraggio, DDoS, sniffing/MitM) e **applicativo** (auth/authz, validazione input, sessioni, riservatezza). Gli attacchi si nascondono in richieste HTTP valide. Studio concentrato sul livello applicativo + meccanismi browser (CORS).

**OWASP**: non-profit, rapporti periodici, Top 10. Sottoinsieme del corso: **XSS, CSRF, SQL Injection, Session Hijacking, validazione insufficiente**.

**XSS**: iniezione di codice client-side malevolo in siti fidati; quando l'app mostra input non fidato senza validazione/escaping. Payload anche via link codificato. Conseguenze: il browser esegue come codice fidato → rubare cookie/session id, localStorage, manipolare pagina, azioni per conto dell'utente. **Filter evasion**: filtrare `<script>` non basta (iframe `javascript:`, tab/entità spezzate, onerror con entità numeriche). Esfiltrazione: redirect, immagine con src malevolo, foglio di stile. **Soluzione**: escaping/sanitizzazione corretta (entità HTML `&lt;`), librerie (sanitize). **Angular**: sanitizza automaticamente i dati legati/interpolati; `DomSanitizer.bypassSecurityTrustHtml` per marcare fidato, da usare con cautela; la correzione è non aggirare la sanitizzazione.

**CSRF**: costringe un utente autenticato a eseguire azioni non intenzionali (bonifico, cambio email, **cambio password**). Dinamica: link malevolo → form nascosto auto-inviato → il browser allega il cookie di sessione; il server, vedendo la sessione valida, esegue l'azione (es. cambio password con valore scelto dall'attaccante → vittima esclusa dall'account). Funziona anche senza accesso diretto al cookie: il browser lo allega automaticamente a ogni richiesta verso il dominio. **Mitigazione: synchronizer token pattern**: token CSRF per sessione generato dal server, in campo nascosto nei form sensibili, verificato all'invio; l'attaccante non può indovinarlo (se non ci sono XSS e token non prevedibili). In più: cookie **`SameSite`** e verifica di header **`Origin`/`Referer`**. Framework: middleware Express (tiny-csrf), Angular, Spring (POST protetti di default).

**SQL Injection**: codice malevolo negli input nelle query (anche NoSQL). Conseguenze: fuga dati, modify, violazioni accessi, a volte codice arbitrario sul DB. Esempio: email `luigi@webtech-sh.op'--` commenta il controllo password. **Prevenzione**: prepared statements/query parametrizzate (`$1`, `$2` con bind) o stored procedures, ORM che le adottano internamente (Sequelize), validazione rigorosa degli input lato server, minimo privilegio sull'account DB.

**Session Hijacking**: compromettere il token di sessione rubandolo o predicendolo.

**Validazione input**: client-side solo per usabilità, aggirabile (richieste dirette) → sempre anche server-side.

**Modello browser**: **Same-origin Policy**: documento/script interagisce solo con risorse della stessa origine (stesso protocollo + host + porta). Esempi: stesso path sì; protocollo/porta/host diversi no. Si applica a fetch/XHR[^XHR].

**CORS**: meccanismo per consentire cross-origin via header: browser manda `Origin`; server risponde `Access-Control-Allow-Origin` (`*` o origine precisa); senza header → vietato; il browser verifica corrispondenza, altrimenti blocca.

---

## 30. Web Testing (L35)

**Stack**: codice + terze parti + framework + runtime + OS + hypervisor + hardware; ogni livello può essere vulnerabile (RCE[^RCE] in EJS, open redirect Express, RCE PHP/Node, kernel Linux, Downfall/Meltdown/Spectre). Regole: security advisories, librerie fidate e mantenute, aggiornamenti, disabilitare servizi non necessari, **minimo privilegio**.

**Verifica**: dinamica (esecuzione, software testing), statica (code review, analisi statica/taint), automatizzata (model checking). **Software test**: sequenza di azioni su un aspetto del software; **SUT**[^SUT]; fasi **Arrange-Act-Assert**. Livelli: **unit** (singola unità), **integration** (unità insieme), **system** (sistema vs spec), **E2E** (uso finale previsto). Testing pyramid: più unit, meno E2E.

**Sfide web app**: unit → asincrono e servizi esterni; E2E → fragilità e flakiness.

**Unit testing Angular con Jasmine**: file **spec** (`.spec.ts`) nella directory del codice testato; `describe` raggruppa, `it` test singolo, `expect` asserzioni; `TestBed.configureTestingModule` + `TestBed.inject`; `ng test` lancia **Karma Test Runner** (raccoglie spec, report).

**Dipendenze e Test Doubles**: unità testate dipendono da altre (RestBackendService→HttpClient); non si vuole usare unità reali (TemperatureService con API esterna). Testare **in isolamento** con **Test Doubles**; la DI aiuta a iniettarli. **Spy** (Jasmine): doppio che mocka funzioni; `jasmine.createSpyObj('RestBackendService', ['getTodos'])`, `and.returnValue(of(todos))`; nel test componente si assegna la spy e si verifica il DOM.

**Code coverage**: `ng test --no-watch --code-coverage` → report HTML in `coverage`; metriche statement, branch, funzioni, righe.

**E2E testing**: sistema come tutt'uno dal punto di vista utente. API REST: interfaccia = endpoint, utenti = programmi → richieste HTTP e risposte secondo spec (login: POST /auth, 200, token JWT valido). Web app/SPA: interfaccia = pagine, utenti = persone → E2E web tests (visita login, compila, clicca, verifica redirect e navbar). Pseudocodice: per scenario, per step: seleziona elemento, interagisci.

**Manuale vs automatizzato**: manuale = script per tester umani, senza programmazione, ma dispendioso, noioso, soggettivo, non scala, da ripetere per release/browser/dispositivi. Automatizzato = test suite che simulano scenari, rieseguibili; costi iniziali alti; limite: manutenzione e flakiness.

**E2E web automatizzati**: codice + librerie che controllano browser da remoto; utili anche per scraping e crawling.

**Locator strategies**: **coordinate assolute** (click(200,300), le più fragili); **visual-based** (image matching, SikuliX; robuste a layout, fragili ad aspetto); **layout-based** (selettori CSS, le più usate; robuste a cambi visivi, fragili a layout). Buon locator né troppo generico né troppo specifico.

**Fragilità**: modifiche minori rompono i locator (coordinate, aspetto, `.form button:first-of-type` clicca il pulsante sbagliato). **Flakiness**: stesso test passa/fallisce a condizioni identiche; causa non-determinismo di tempi/caricamenti (element not found) → **mitigazione**: locator robusti e indipendenti dalla presentazione (`data-testid`, ruolo), attese esplicite su condizioni (auto-waiting/assertions con retry) invece di sleep fissi, retry automatico dei test instabili, ambienti isolati e deterministici.

**Isolamento E2E**: nessun carry-over, ordine irrilevante (parallelizzabile), indipendente (debug facile); ambiente nuovo per test o pulizia tra test.

**Strumenti**: Selenium 2009 cross-browser; Cypress 2014 cross-browser; Puppeteer 2017 Chrome-oriented; **Playwright 2020** (Microsoft) cross-browser.

**Playwright**: open source, event-driven e asincrono, TypeScript; API in TS/JS/C#/Java/Python; più diffuso di Selenium/Puppeteer/Cypress. `npm init playwright@latest`. Test con `test('titolo', async ({page}) => ...)`; default chromium (Blink), firefox (Gecko), webkit (Safari/Apple); emulazione tablet/mobile; config in `playwright.config.ts`.

**Isolamento e fixture**: ogni test in un nuovo **BrowserContext** (profilo come incognito, propri localStorage/sessionStorage/cookie) con una **Page** predefinita (astrazione di tab); `{page}` = fixture preparata da Playwright.

**Tre parti di un test E2E**: individuare elementi (`getByText`, `getByLabel`, `getByPlaceholder`, `getByAltText`, `getByTitle`, `getByTestId`, `page.locator` CSS/XPath); azioni (`clear`, `fill`, `check`, `selectOption`, `click`); asserzioni (`expect(locator).toBeDisabled/toContainText/toHaveClass/toBeVisible`).

**Capture and Replay**: generare codice registrando interazioni; codice subottimale ma punto di partenza. Playwright **Test Generator** (estensione VS Code, Record new): browser si apre, si interagisce, Playwright genera codice con euristiche per i locator migliori.

[^AJAX]: AJAX — Asynchronous JavaScript And XML
[^API]: API — Application Programming Interface (interfaccia di programmazione delle applicazioni)
[^ARIA]: ARIA — Accessible Rich Internet Applications
[^ASP]: ASP — Active Server Pages
[^ATAG]: ATAG — Authoring Tools Accessibility Guidelines
[^BOLA]: BOLA — Broken Object Level Authorization
[^BOM]: BOM — Browser Object Model
[^CA]: CA — Certification Authority (autorità di certificazione)
[^CDA]: CDA — Content Delivery Application
[^CDN]: CDN — Content Delivery Network (rete di distribuzione dei contenuti)
[^CERN]: CERN — Conseil Européen pour la Recherche Nucléaire (Organizzazione europea per la ricerca nucleare)
[^CGI]: CGI — Common Gateway Interface
[^CLI]: CLI — Command Line Interface (interfaccia a riga di comando)
[^CMA]: CMA — Content Management Application
[^CMS]: CMS — Content Management System (sistema di gestione dei contenuti)
[^CMYK]: CMYK — Cyan, Magenta, Yellow, Key (ciano, magenta, giallo, nero)
[^CNAME]: CNAME — Canonical Name (record DNS di alias)
[^CORS]: CORS — Cross-Origin Resource Sharing
[^CPU]: CPU — Central Processing Unit (unità centrale di elaborazione)
[^CRUD]: CRUD — Create, Read, Update, Delete
[^CSRF]: CSRF — Cross-Site Request Forgery
[^CSS]: CSS — Cascading Style Sheets (fogli di stile a cascata)
[^DB]: DB — Database (base di dati)
[^DI]: DI — Dependency Injection (iniezione di dipendenze)
[^DKIM]: DKIM — DomainKeys Identified Mail
[^DNS]: DNS — Domain Name System
[^DOM]: DOM — Document Object Model
[^DPR]: DPR — Device Pixel Ratio
[^DRY]: DRY — Don't Repeat Yourself
[^DTO]: DTO — Data Transfer Object
[^EAA]: EAA — European Accessibility Act
[^EJS]: EJS — Embedded JavaScript templates
[^ERB]: ERB — Embedded Ruby
[^ES]: ES — ECMAScript (standard di JavaScript)
[^ESM]: ESM — ECMAScript Modules
[^FPM]: FPM — FastCGI Process Manager
[^FQDN]: FQDN — Fully Qualified Domain Name (nome di dominio completo)
[^GUI]: GUI — Graphical User Interface (interfaccia grafica utente)
[^HATEOAS]: HATEOAS — Hypermedia As The Engine Of Application State
[^HPACK]: HPACK — Header Compression for HTTP/2
[^HS256]: HS256 — HMAC-SHA256 (firma JWT con secret simmetrico)
[^HSL]: HSL — Hue, Saturation, Lightness (tonalità, saturazione, luminosità)
[^HTML]: HTML — HyperText Markup Language
[^HTTP]: HTTP — HyperText Transfer Protocol
[^HTTPS]: HTTPS — HyperText Transfer Protocol Secure
[^IDE]: IDE — Integrated Development Environment (ambiente di sviluppo integrato)
[^IP]: IP — Internet Protocol
[^JIT]: JIT — Just In Time (compilazione al volo)
[^JSON]: JSON — JavaScript Object Notation
[^JSP]: JSP — JavaServer Pages
[^JWT]: JWT — JSON Web Token
[^LESS]: LESS — Leaner Style Sheets
[^LIS]: LIS — Lingua dei Segni Italiana
[^MAC]: MAC — Message Authentication Code (codice di autenticazione del messaggio)
[^MX]: MX — Mail eXchange (record DNS del server di posta)
[^NS]: NS — Name Server (server dei nomi)
[^ORM]: ORM — Object-Relational Mapping (mappatura oggetto-relazionale)
[^OS]: OS — Operating System (sistema operativo)
[^OWASP]: OWASP — Open Worldwide Application Security Project
[^PHP]: PHP — PHP: Hypertext Preprocessor
[^POUR]: POUR — Perceivable, Operable, Understandable, Robust
[^PTR]: PTR — Pointer (record DNS di risoluzione inversa)
[^QUIC]: QUIC — Quick UDP Internet Connections
[^RCE]: RCE — Remote Code Execution
[^RDBMS]: RDBMS — Relational Database Management System (DBMS relazionale)
[^REPL]: REPL — Read-Eval-Print Loop
[^REST]: REST — REpresentational State Transfer
[^RFC]: RFC — Request for Comments
[^RGB]: RGB — Red, Green, Blue (rosso, verde, blu)
[^RS256]: RS256 — RSA-SHA256 (firma JWT con chiave privata asimmetrica)
[^RTT]: RTT — Round-Trip Time (tempo di andata e ritorno)
[^SCSS]: SCSS — Sassy CSS
[^SEO]: SEO — Search Engine Optimization
[^SNI]: SNI — Server Name Indication
[^SOA]: SOA — Start of Authority (record DNS di inizio zona)
[^SPA]: SPA — Single Page Application (applicazione a pagina singola)
[^SPF]: SPF — Sender Policy Framework
[^SQL]: SQL — Structured Query Language
[^SSE]: SSE — Server-Sent Events
[^SSL]: SSL — Secure Sockets Layer
[^SSRF]: SSRF — Server-Side Request Forgery
[^SUT]: SUT — System Under Test (sistema in prova)
[^TCP]: TCP — Transmission Control Protocol
[^TDZ]: TDZ — Temporal Dead Zone (zona morta temporale)
[^TLD]: TLD — Top-Level Domain (dominio di primo livello)
[^TLS]: TLS — Transport Layer Security
[^TTL]: TTL — Time To Live (tempo di vita)
[^TXT]: TXT — Text (record DNS di testo)
[^UA]: UA — User Agent
[^UAAG]: UAAG — User Agent Accessibility Guidelines
[^UDP]: UDP — User Datagram Protocol
[^UI]: UI — User Interface (interfaccia utente)
[^URI]: URI — Uniform Resource Identifier (identificatore uniforme di risorsa)
[^URL]: URL — Uniform Resource Locator (localizzatore uniforme di risorsa)
[^UTF-8]: UTF-8 — Unicode Transformation Format, 8-bit
[^UX]: UX — User Experience (esperienza utente)
[^W3C]: W3C — World Wide Web Consortium
[^WAD]: WAD — Web Accessibility Directive
[^WAI]: WAI — Web Accessibility Initiative
[^WAVE]: WAVE — Web Accessibility Evaluation Tool
[^WCAG]: WCAG — Web Content Accessibility Guidelines
[^XHR]: XHR — XMLHttpRequest
[^XML]: XML — eXtensible Markup Language
[^XSS]: XSS — Cross-Site Scripting
[^YAML]: YAML — YAML Ain't Markup Language
[^HCI]: HCI — Human-Computer Interaction (interazione uomo-macchina)
