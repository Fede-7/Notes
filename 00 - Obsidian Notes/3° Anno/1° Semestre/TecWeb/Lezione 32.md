# Lezione 32 Real-time web: dal polling a WebSocket

## Real-time sul web

Il **real-time** sul web è un requisito di latenza: non descrive come si ottiene l'aggiornamento, ma quanto velocemente deve arrivare.

> [!def] Real-time
> Requisito di latenza di un'applicazione web: gli aggiornamenti devono arrivare abbastanza in fretta per l'esperienza utente.

Il **hard real-time** impone scadenze rigide che devono essere sempre rispettate; non è il tipo di real-time trattato in questa lezione.

Il **soft o near real-time** richiede solo che gli aggiornamenti arrivino abbastanza presto per la UX; diverse applicazioni hanno requisiti di latenza diversi: un gioco multiplayer lavora sui millisecondi, mentre il tracciamento postale tollera minuti.

![[c6ec327020b154f691c843db147a7381dbbb0e8c2a48fbdfaa230ca02a371f06.jpg|350]]

## Esempio di riferimento

Lo stato condiviso è un job simulato, rappresentato in JSON e aggiornato dal server circa ogni 3 secondi.

```json
{
  "jobId": "job-1",
  "progress": 70,
  "status": "running",
  "version": 18
}
```

## Polling

Il **polling** è l'approccio più semplice per verificare aggiornamenti: il client ripete richieste HTTP a intervallo fisso o adattivo.

Il ciclo prevede quattro fasi: il client invia una richiesta `GET /api/jobs/42`, il server restituisce lo stato corrente, il client attende l'intervallo e poi torna al primo passo.

A volte la risposta ricevuta è identica a quella della richiesta precedente.

### Polling lato server

Un endpoint di polling è un normale endpoint REST: nulla in esso rende il servizio real-time.

```js
app.get("/api/status", (req, res) => {
  res
  .set("Cache-Control", "no-store")
  .json({ state: snapshot() });
});
```

È il comportamento ripetuto del client, non l'endpoint, a implementare l'aspetto real-time.

### Polling lato client

Il client esegue `fetch`, aggiorna l'interfaccia e riprogramma la richiesta con `setTimeout`.

```js
async function poll() {
  const response = await fetch("/api/status");
  render(await response.json());
  setTimeout(poll, 2000);
}
poll();
```

Conviene avviare la richiesta successiva quando la precedente è finita, per evitare richieste sovrapposte.

### Latenza e costi del polling

Con intervallo di polling `T`, la staleness massima è circa `T` e quella media circa `T/2`.

Il tasso di richieste è circa `clients/T`: 10.000 client che pollano ogni 2 secondi generano circa 5.000 richieste al secondo, anche quando nulla cambia.

Intervalli più brevi riducono la latenza ma aumentano il tasso di richieste.

### Ridurre gli sprechi del polling

L'intervallo di polling può essere ottimizzato in diversi modi.

- **Intervallo adattivo**: riduce le richieste quando lo stato è stabile.
- **Pausa o rallentamento**: quando il documento è nascosto il polling si sospende o rallenta.
- **Exponential backoff**: dopo un errore i tentativi si allungano progressivamente.
- **Jitter**: evita che tutti i client ritentino nello stesso istante.
- **Stop dei componenti**: le richieste cessano quando il componente è rimosso.
- **Richieste condizionali**: con `ETag` e `If-None-Match` si riduce il corpo delle risposte, ma la richiesta non viene eliminata.

### Retry in caso di errore

Il **linear backoff** mantiene un intervallo fisso tra i tentativi; sotto carico elevato o alta concorrenza può causare contesa di risorse o «retry storm».

![[822baaf510002d4385626f2d3a82df6d7171de70e8ce7b78304149a14c302fb0.jpg|300]]

Il **linear jitter backoff** introduce casualità negli intervalli di retry, ma con una base che cresce solo linearmente i retry possono restare sincronizzati.

Il **exponential backoff** aumenta esponenzialmente il ritardo tra i tentativi; quando un retry rapido risolverebbe il problema, la risoluzione viene ritardata inutilmente.

Il **exponential jitter backoff** combina crescita esponenziale e casualità per prevenire i problemi di sincronizzazione, a costo di ritardi talvolta più lunghi del necessario.

![[1fe4dec89e9c1d83281324cef2d2fc9eb36109c0b4ec2f808735ad18f13e47cc.jpg|350]]

## Long polling

Con il **long polling** il client invia una richiesta e, se esistono nuovi dati, il server risponde immediatamente; altrimenti mantiene la richiesta pendente e risponde quando i dati cambiano o scade un timeout, dopodiché il client ricomincia il ciclo.

Questo ciclo di vita è quello descritto nello standard RFC 6202.

### Identificare cosa sa il client

La versione già ricevuta dal client viaggia in un cursore, ad esempio `GET /api/status/long-poll?since=18`.

Se esiste una versione più recente il server risponde subito `200 OK`; se la versione corrente è ancora 18 il server attende e risponde `200 OK` quando la 19 diventa disponibile.

Se il timeout scade prima di un cambiamento il server risponde `204 No Content`.

### Long polling lato server

Il server registra il listener sull'evento di aggiornamento e programma un timeout, rimuovendo il listener alla chiusura della risposta.

```js
app.get("/api/status/long-poll", (req, res) => {
  const since = Number(req.query.since);
  if (state.version > since) return res.json(state);
  updates.once("progress", send);
  setTimeout(() => res.status(204).end(), 25000);
});
```

### Long polling lato client

Il client ripete la richiesta in un ciclo, inviando l'ultima versione ricevuta come cursore.

```js
let version = -1;
while (running) {
  const res = await fetch(`/api/status/long-poll?since=${version}`);
  const state = await res.json();
  if (res.status === 200) version = state.version;
}
```

### Vantaggi e limiti del long polling

I vantaggi del long polling riguardano la compatibilità e la latenza.

- **Richieste HTTP ordinarie**: usa richieste e risposte HTTP standard.
- **Infrastruttura esistente**: di solito funziona attraverso i proxy e i server già presenti.
- **Bassa latenza**: quando la richiesta è già in attesa l'aggiornamento arriva subito.
- **Fallback**: è utile come modalità di compatibilità.

I limiti derivano dal tornare a HTTP per ogni evento.

- **Ogni evento** richiede una risposta HTTP completa e una nuova richiesta.
- **Una richiesta pendente** resta aperta per ogni client.
- **Aggiornamenti nel gap**: possono arrivare durante l'intervallo tra una richiesta e l'altra.

![[892c8515a53046dcf6e06443796f2cf78a42c3d7ac102af80277f7597164656f.jpg|350]]

## Server-Sent Events

I **Server-Sent Events** (SSE) mantengono aperta una sola risposta HTTP, nella quale il server scrive più eventi nel tempo.

La comunicazione è solo verso il client, è costruita sullo streaming HTTP ordinario, usa testo UTF-8 e l'API nativa `EventSource` del browser.

Il formato standardizzato della risposta è `text/event-stream`, con i messaggi separati da righe vuote.

### Formato dell'event stream

Ogni messaggio contiene i seguenti campi, uno per riga.

- **event**: stringa che identifica il tipo di evento descritto.
- **data**: campo con i dati del messaggio.
- **id**: identificatore dell'evento, usato per il valore last event ID di `EventSource`.
- **retry**: tempo di riconnessione suggerito quando la connessione al server si perde.

Le righe che iniziano con `:` sono trattate come commenti.

```yaml
id: 18
event: progress
data: {"jobId":"job-1","progress":70}
id: 19
event: progress
data: {"jobId":"job-1","progress":80}
```

### SSE lato server

Il server imposta gli header del flusso, li invia immediatamente e poi scrive gli eventi sulla risposta.

```js
res.set({
  "Content-Type": "text/event-stream",
  "Cache-Control": "no-cache, no-transform",
  "Connection": "keep-alive"
});
res.flushHeaders();
```

Alla chiusura della risposta il listener viene rimosso con `updates.off`.

### SSE lato client

Il browser sottoscrive il flusso con `EventSource` e reagisce agli eventi per tipo.

```js
const events = new EventSource("/api/status/events");
events.addEventListener("progress", event => {
  render(JSON.parse(event.data));
});
events.onerror = () => showStatus("reconnecting");
events.close();
```

Il server risponde `200 OK` con gli header immediatamente, poi continua ad aggiungere eventi al flusso della risposta.

### Riconnessione e recupero

Quando la connessione SSE si perde, il browser emette un evento `error` e tenta la riconnessione.

Al ripristino il browser può inviare l'ultimo id ricevuto come `Last-Event-ID`, e il server decide se rigiocare gli eventi persi o inviare lo snapshot più recente.

> [!warning] Riconnessione SSE
> La riconnessione automatica da sola non garantisce che nessun evento sia andato perso.

## WebSocket

Il **WebSocket** è un protocollo dedicato al flusso near-real-time bidirezionale, che lavora sopra TCP.

SSE resta infatti basata su HTTP standard con flusso mono-direzionale dal server al client; WebSocket serve quando serve un flusso bidirezionale.

### Handshake e upgrade

La connessione WebSocket inizia con un handshake HTTP e il server risponde `101 Switching Protocols`.

```http
GET /ws HTTP/1.1
Upgrade: websocket
Connection: Upgrade
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
```

Dopo l'handshake entrambi gli endpoint possono inviare messaggi indipendentemente.

![[679efee2585f686f2d327cf89038f6324db6636606c63e756927ae82b7ad1174.jpg|350]]

### WebSocket è solo un canale

A differenza di una REST API, WebSocket non definisce semantiche applicative: sono gli sviluppatori a creare buste di messaggio esplicite, decidendo i seguenti aspetti.

- **Tipi di messaggio** e schema con relativa validazione.
- **Versioning** dei messaggi.
- **Messaggi di errore**.
- **Correlation ID** e **acknowledgement**.
- **Idempotenza** e gestione dei duplicati.
- **Autorizzazione** per ogni azione.

### WebSocket con Express

Con la libreria `ws` l'upgrade viene gestito sull'evento `upgrade` del server, validando prima percorso, origine e autenticazione.

```js
server.on("upgrade", (request, socket, head) => {
  wss.handleUpgrade(request, socket, head, ws => {
    wss.emit("connection", ws, request);
  });
});
```

L'evento `message` porta il buffer e il flag `isBinary`; un messaggio binario chiude la connessione con codice `1003`.

```js
wss.on("connection", websocket => {
  websocket.on("message", (buffer, isBinary) => {
    if (isBinary) websocket.close(1003, "Text messages only");
    else console.log("Received:", buffer.toString());
  });
});
```

### Client WebSocket nel browser

Il client sceglie `wss:` o `ws:` secondo il protocollo della pagina e apre la connessione.

```ts
const protocol = location.protocol === "https:" ? "wss:" : "ws:";
const socket = new WebSocket(`${protocol}//${location.host}/ws`);
socket.addEventListener("message", event => {
  handleMessage(JSON.parse(event.data));
});
socket.addEventListener("open", () => socket.send(JSON.stringify({ type: "chat", text: "Hello" })));
```

Nel caso generale la comunicazione è bidirezionale e anche il browser invia messaggi.

![[05ab24508d7a0802eb1616d1543a8d637d08d0d416ec14833186a349cc0bdfe5.jpg|300]]

## Confronto tra le tecniche

Le quattro tecniche si distinguono per schema di connessione, latenza e semantica HTTP, come nella tabella di riferimento.

| Proprietà | Polling | Long polling | SSE | WebSocket |
|---|---|---|---|---|
| Server → browser | Snapshot ripetuti | Un aggiornamento per risposta | Eventi continui | Messaggi continui |
| Browser → server | HTTP normale | HTTP normale | Richieste HTTP separate | Stessa connessione |
| Schema di connessione | Molte richieste brevi | Richieste pendenti ripetute | Una risposta in streaming | Una connessione upgraded |
| Latenza tipica | Fino all'intervallo di polling | Bassa | Bassa | Bassa |
| Semantica HTTP visibile | Sì | Sì | Sì | Durante l'handshake |
| Uso semplice migliore | Aggiornamenti poco frequenti | Compatibilità o fallback | Aggiornamenti guidati dal server | Interazione frequente bidirezionale |

## Oltre WebSocket: WebRTC

Se una video-call viaggia su WebSocket, ogni pacchetto audio e video passa dal server applicativo.

Il server deve fare relay di un flusso ampio e continuo di dati; la consegna affidabile e ordinata può causare ritardi quando i pacchetti si perdono.

![[fefb51ad88a852041038c369e3b9e75588f9224cc0dec8c95d9bb960f17e6b26.jpg|350]]

Per i media in diretta la bassa latenza è più importante della consegna perfetta.

Il **WebRTC** è progettato per questi scenari: supporta audio, video, condivisione schermo e data channel in tempo reale, e tenta di stabilire una connessione diretta peer-to-peer.

Serve comunque un server centralizzato per il **signaling**, lo scambio delle informazioni necessarie a stabilire la connessione; il canale di signaling usa WebSocket.

![[6e273cf2f3e33513d8a866fbcb60ba0ce12d2ebf8ae477a43bf443ea6b906de2.jpg|350]]
