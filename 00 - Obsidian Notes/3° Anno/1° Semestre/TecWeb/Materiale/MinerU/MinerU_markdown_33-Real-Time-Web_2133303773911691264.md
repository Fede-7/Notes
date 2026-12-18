## REAL-TIME WEB: FROM POLLING TO WEBSOCKET

Prof. Luigi Libero Lucio Starace 

luigiliberolucio.starace@unina. 

https://www.squids.unina.it; https://luistar.github.i 

https://www.docenti.unina.it/luigiliberolucio.stara 

minutes 

## REAL-TIME ON THE WEB

• Real-time is a latency requiremen 

• Hard real-time: strict deadlines must always be respected • This is not the kind of real-time we tackle in this lecture! 

• Soft or nearreal-time: updates should arrivequicklyenoughfor the UX 

• Differentapplications have differentlatencyrequirement 

Multiplayer game 

Ride-hailing 

Stock exchange 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-17/2c9f108f-067b-4aaa-9208-85d7dae83da0/c6ec327020b154f691c843db147a7381dbbb0e8c2a48fbdfaa230ca02a371f06.jpg)


Pollutionmonitor 

Postal tracking 

milliseconds 

## CONTEXT AND RUNNING EXAMPLE

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-17/2c9f108f-067b-4aaa-9208-85d7dae83da0/d6162a164fd9687a5e2e49b6d0265c9c8e7fe653da15480c8b8d61de62c843f1.jpg)


## CONTEXT AND RUNNING EXAMPLE

• In our running example, we’lluse a simulatedjob structuredlike this: 

```json
{
    "jobId": "job-1",
    "progress": 70,
    "status": "running",
    "version": 18
} 
```

• The server will update the simulatedjob approximatelyevery3 seconds 

## POLLING: ASK AGAIN LATER

• Simplest approachto check for update is asking again 

• Polling repeats HTTP requests at a fixed or adaptiveinterva 

1. Client sends a request(GET /api/jobs/42) 

2. Server returnsthe currentstate 

3. Client waits (fixed or adaptiveinterval) 

4. Client returnsto Step 1. 

## • Some times we get the same response we got the previoustime!

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-17/2c9f108f-067b-4aaa-9208-85d7dae83da0/16845845c2b3ba9f9116c7c1fb01aa57405314effc6ea169fd328d9bc753f79a.jpg)


## POLLING: SERVER-SIDE

• A polling endpoint is usually just an ordinaryREST endpoint 

```javascript
app.get("/api/status", (req, res) => {
    res
    .set("Cache-Control", "no-store")
    .json({ state: snapshot() });
}); 
```

• Nothingin the endpoint makes it «real-time» 

• Repeatedclient behaviour(polling) implementsthe «real-time» aspect. 

## POLLING: CLIENT-SIDE

## • Polling on the client’s side looks somethinglike this:

```javascript
async function poll() {
    try {
    const response = await fetch("/api/status");
    render(await response.json());
    } finally {
    setTimeout(poll, 2000);
    }
}
poll(); 
```

## • Consider starting the next requestwhenthe previousone fineshes

## • This avoid overlappingrequests

## POLLING LATENCY AND COSTS

If polling is performedat time interval�: 

• Maximum staleness is approximately� 

• Average staleness is approximatel $T / 2$ 

• Approximaterequestrate: $\frac { c l i e n t s } { T }$ 

• E.g.: 10k clients polling everytwoseconds $ \approx 5 k$ requests/second • Even whennothingchanges! 

• Shorter polling intervals reduce latency but increase requestrates 

## MAKING POLLING LESS WASTEFUL

• Use an adaptive interva 

• Pause or slow polling when the document is hidde 

• Add exponential backoffafter failures. 

• Add jitter so all clients do not retry simultaneousl 

• Stop requests when the component is remove 

• Conditional requests with ETag and If-None-Match can reduce response bodies, although they do not eliminate reques 

## JITTERING VS SYNCHRONIZATION

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-17/2c9f108f-067b-4aaa-9208-85d7dae83da0/1fe4dec89e9c1d83281324cef2d2fc9eb36109c0b4ec2f808735ad18f13e47cc.jpg)


## RETRYING ON FAILURE

Linear Backoff 

fixed interval between retry attempts 

may not be ideal under high load or in high-concurrency environments as it could lead to resource contention or “retry storm 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-17/2c9f108f-067b-4aaa-9208-85d7dae83da0/822baaf510002d4385626f2d3a82df6d7171de70e8ce7b78304149a14c302fb0.jpg)


Linear Jitter Backoff 

modify the linear backoff strategy by introducing randomness to the retry intervals 

might still lead to potential issues with synchronized retries as the base interval increases only linearly. 

https://bytebytego.com/guides/how-do-we-retry-on-failures/ 

## RETRYING ON FAILURE

Exponential Backoff 

increase the delay between retries exponentially 

in situations where a quick retry might resolve the issue,this approach can unnecessarily delay the resolution 

Exponential Jitter Backoff 

combine exponential backoff with randomness, help prevent the synchronization issues 

the randomness can sometimes result in longer than necessary delays 

retry 1 wait 1 sec retry 2 wait 2 secs retry 3 wait 4 secs - - success 

---- retry 1 wait 1.2 secs retry 2 wait 2.1 secs retry 3 wait 3.9 secs - -- success 

https://bytebytego.com/guides/how-do-we-retry-on-failures/ 

## LONG POLLING: WAIT BEFORE ANSWER

## • With long polling

1. The client sends a request. 

2. If new data exists, the server responds immediatel 

3. Otherwise, the server keeps the request pendin 

4. It responds when data changes or a timeout occur 

5. The client returns to Step 

• This is the standard long-poll lifecycle described in RFC 6202. 

## IDENTIFYING WHAT CLIENTS KNOW

• To identifythe last version a client received, a cursor or version is used 

• Requests may look like: GET /api/status/long-poll?since=18 

## • Two possible outcomes:

• If a newer version exists, return it immediately ( 200 OK) 

• If current version is still 18, server wait 

• When version 19 becomes available, server responds ( 200 OK) 

• If a timeout occurs before changes happen, server responds with 204 No Conten 

## POLLING VS LONG POLLING

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-17/2c9f108f-067b-4aaa-9208-85d7dae83da0/892c8515a53046dcf6e06443796f2cf78a42c3d7ac102af80277f7597164656f.jpg)


## LONG POLLING: SERVER SIDE

```javascript
app.get("/api/status/long-poll", (req, res) => {
    const since = Number(req.query.since);

    if (state.version > since) return res.json(state);

    const send = nextState => res.json(nextState);
    updates.once("progress", send);

    const timeout = setTimeout(() => res.status(204).end(), 25000);
    res.on("close", () => {
    clearTimeout(timeout);
    updates.off("progress", send);
    });
}); 
```

## LONG POLLING: CLIENT SIDE

```javascript
let version = -1;
while (running) {
    const response = await fetch(
    '/api/status/long-poll?since=${version}')
    if (response.status === 200) {
    const state = await response.json();
    version = state.version;
    render(state);
    }
} 
```

## LONG POLLING: PROS AND CONS

## PROS

• Uses ordinary HTTP requests and responses. 

• Usually works through existin infrastructure 

• Low delivery latency when request is already waiting 

• Useful as a compatibility fallback 

## CONS

• Every event still requires complete HTTP response and another request 

• One outstanding request is hel for each client. 

• Updates can arrive during the ga between request 

## SERVER-SENT EVENTS (SSE)

• Server-Sent Events keep one HTTP response open, and the serve writes multiple events into thatresponse over time 

• Server-to-client communicationonly 

• Built on ordinaryHTTP streaming 

• UTF-8 text 

• Native browser EventSourceAPI 

• Response format is standardizedas text/event-stream. Messages are separatedby blank lines. 

## SSE: EVENT STREAM FORMAT

• The event stream is a simple stream of text data encoded using UTF-8. 

• Each message has a combinationof the following fields (one per line) 

• event: string identifyingthe typeof event described 

• data: the data field for the message 

• id: the event ID (used for the EventSourcelast event ID value) 

• retry: the suggested reconnectiontime whenconnection to the server is lost 

• In addition, lines starting with «:» are treatedas comments 

## SSE STREAM EXAMPLE

• In the following stream fragment, threemessages are reported: 

```yaml
: this is a test stream
id: 18
event: progress
data: {"jobId":"job-1","progress":70}
id: 19
event: progress
data: {"jobId":"job-1","progress":80} 
```

## SSE ENDPOINT: SERVER SIDE

```javascript
app.get("/api/status/events", (req, res) => {
    res.set({
    "Content-Type": "text/event-stream",
    "Cache-Control": "no-cache, no-transform",
    "Connection": "keep-alive"
    });
    res.flushHeaders(); // send headers immediately

    const send = state => {
    res.write(`id: ${state.version}\n‘);
    res.write("event: progress\n");
    res.write(`data: ${JSON.stringify(state)}\n\n‘);
    };

    updates.on("progress", send);
    res.on("close", () => updates.off("progress", send));
}); 
```

## SSE: CLIENT SIDE

```javascript
const events = new EventSource("/api/status/events");
events.addEventListener("progress", event => {
    const state = JSON.parse(event.data);
    render(state);
});

events.onerror = () => {
    showStatus("reconnecting");
};

// Stop permanently:
events.close(); 
```

## SSE: EXAMPLE

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-17/2c9f108f-067b-4aaa-9208-85d7dae83da0/6326dfe35b3b829604529fdabeeed55b0232f0ebeeb56b5c746f6ce54b42fa5e.jpg)


• The server responds with 200 OK and headersimmediatel 

• Then continuesappendingevents to the response stream 

## SSE: RECONNECTION VS RECOVERY

• WhenSSE connection is lost, browsers fire an errorevent and try to reconnect 

• When the connection is restore 

• The browser can send the most recent SSE id as Last-Event-ID. 

• The server must decide how to respon 

• It may replay missed events or send the latest snapsho 

• Automatic reconnection alone does not guarantee that no events were l 

## WEBSOCKET

• SSE is still based on standard HTTP 

• A single, long-lived connection is used to stream event 

• Flow is mono-directional: from server to clien 

• What if we need a near-real time bi-directional flow? 

• WebSocketis a dedicated protocol that serves this exact purpos • Works over TCP 

## WEBSOCKET: CONNECTION/UPGRADE

## • A WebSocketconnection begins with an HTTP handshake

```yaml
GET /ws HTTP/1.1
Upgrade: websocket
Connection: Upgrade
Origin: http://localhost:3000 
```

HTTP/1.1 101 Switching Protocols Upgrade: websocket Connection: Upgrade 

## • After the handshake, eitherendpoint can send messages independentl

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-17/2c9f108f-067b-4aaa-9208-85d7dae83da0/679efee2585f686f2d327cf89038f6324db6636606c63e756927ae82b7ad1174.jpg)


Browser 

HTTP request 

HTTP response (handshake) 

WebSocket(bidirectional) 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-17/2c9f108f-067b-4aaa-9208-85d7dae83da0/64c89692ca43ef46c172d9e52d4605d74f5b6675ed7ea1a1445c20ea9cb6c2ba.jpg)


Server 

## WEBSOCKET IS JUST A CHANNEL

• Unlikea REST API, WebSocketdoes not defineapplicationsemantics 

• Developers needto create explicit message envelopes, deciding: 

• Message types 

• Schema and validation 

• Versioning 

• Error messages 

• Correlation ID 

• Acknowledgement 

• Idempotency and duplicate handlin 

• Authorization for each actio 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-17/2c9f108f-067b-4aaa-9208-85d7dae83da0/1c1b9ef14ed5eec25e2a0ee11892dd36e72c2321966bdcc693c5de80c8f64d7a.jpg)


## WEBSOCKET: EXPRESS

## • Example using the ws library

```javascript
import WebSocket, { WebSocketServer } from "ws";
const app = express();
const server = createServer(app);
const wss = new WebSocketServer({ noServer: true });

server.on("upgrade", (request, socket, head) => {
    // Validate path, origin and authentication first.
    wss.handleUpgrade(request, socket, head, ws => {
    wss.emit("connection", ws, request);
    });
});

server.listen(3000); 
```

## WEBSOCKET: EXPRESS

## • ws library emits a message event whena client sends data

```javascript
wss.on("connection", websocket => {
    WebSocket.on("message", (buffer, isBinary) => {
    if (isBinary) {
    WebSocket.close(1003, "Text messages only");
    return;
    }

    const text = buffer.toString();
    console.log("Received:", text);
}); 
```

## WEBSOCKET: BROWSER CLIENT

```typescript
const protocol = location.protocol === "https:" ? "wss:" : "ws:";
const socket = new WebSocket(`${protocol}//${location.host}/ws');

socket.addEventListener("message", event => {
    const message = JSON.parse(event.data);
    handleMessage(message);
});

socket.addEventListener("open", () => {
    socket.send(JSON.stringify({
    type: "chat",
    text: "Hello"
    });
}); 
```

## WS: EXAMPLE

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-17/2c9f108f-067b-4aaa-9208-85d7dae83da0/9dfb3ccb9cb8556330617f824f4e4855c613320e6d8328de20ddf03933c51804.jpg)


• In ourjob monitoring example, the server might send WebSocket messages on updates 

• Then continuesappendingevents to the response stream 

## WS: GENERAL CASE

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-17/2c9f108f-067b-4aaa-9208-85d7dae83da0/05ab24508d7a0802eb1616d1543a8d637d08d0d416ec14833186a349cc0bdfe5.jpg)


• In the general case, communicationis bi-directionaland browsers can send messages as well 

## PRACTICAL DEMONSTRATION

## • Let’s see polling, long polling, SSE and WebSocketin action

## REAL-TIME WEB - TEACHING DEMO

## Polling

The browser requests the current state every two seconds. 

Long polling SSE WebSocket 

## How it works

1. The browser sends GET /api/ status 

2. The server returns the current state immediately. 

3. After two seconds, the browser sends another request. 

Open the Network panel and observe that requests continue even when the returned version has not changed. 

## Current state

Waiting 

## Processing: 40%

JOB VERSION REQUESTS SENT job-3 27 14 

## Recent responses

1. 14:58:41 – received version 27 

2. 14:58:39 – received version 26 

3. 14:58:37 - received version 26 

4. 14:58:35 - received version 26 

## REAL-TIME WEB: COMPARISON

<table><tr><td>Property</td><td>Polling</td><td>Long polling</td><td>SSE</td><td>WebSocket</td></tr><tr><td>Server → browser</td><td>Repeated snapshots</td><td>One update per response</td><td>Continuous events</td><td>Continuous messages</td></tr><tr><td>Browser → server</td><td>Normal HTTP</td><td>Normal HTTP</td><td>Separate HTTP requests</td><td>Same connection</td></tr><tr><td>Connection pattern</td><td>Many short requests</td><td>Repeated pending requests</td><td>One streaming response</td><td>One upgraded connection</td></tr><tr><td>Typical latency</td><td>Up to polling interval</td><td>Low</td><td>Low</td><td>Low</td></tr><tr><td>HTTP semantics remain visible</td><td>Yes</td><td>Yes</td><td>Yes</td><td>During handshake</td></tr><tr><td>Best simple use</td><td>Infrequent updates</td><td>Compatibility/fallback</td><td>Server-driven updates</td><td>Frequent two-way interaction</td></tr></table>

## BEYOND WEBSOCKET: WEBRTC

## • Suppose you wantto implementa video-call feature with WebSocket

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-17/2c9f108f-067b-4aaa-9208-85d7dae83da0/fefb51ad88a852041038c369e3b9e75588f9224cc0dec8c95d9bb960f17e6b26.jpg)


Browser A 

HTTP request 

HTTP response (handshake) 

WebSocket (bidirectional) 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-17/2c9f108f-067b-4aaa-9208-85d7dae83da0/9ca08f4145c4365dd953e46ec3fcf4bc510f57dc2162c0682a07a4d343736b76.jpg)


Server 

HTTP request 

HTTP response (handshake) 

WebSocket (bidirectional) 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-17/2c9f108f-067b-4aaa-9208-85d7dae83da0/2c65317c4959c6368d5a4ae619042e4326809a1beb773ad9669f5865bc3e02ba.jpg)


Browser B 

• Every audio and video packet passes throughthe application’sserver 

• The server must relay a large, continuousstream of data 

• Realiable, ordereddelivery can cause delays whenpackages get lost 

• For live media, low latency is more importantthanperfectdelivery 

## BEYOND WEBSOCKET: WEBRTC

• WebRTCis designed for scenarios like this one 

• Support real-time audio, video, screen sharing and data channels 

• Attemptsto establish a direct, peer-to-peer connectio 

• A centralizedserver is still neededfor signaling 

• Signaling means exchanging information requiredto establish the connectio 

• The signaling channel uses WebSocket! 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-17/2c9f108f-067b-4aaa-9208-85d7dae83da0/37c3fc93bd614d8979a35e0117f885894a9cc83375046f3770dbdebf90cfe11a.jpg)


Signaling (WebSocket) 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-17/2c9f108f-067b-4aaa-9208-85d7dae83da0/62e35df5eee6b68dac7f78dedfc126d62ec6830c3b7e493245f5daf7f02fc1d3.jpg)


Signaling (WebSocket) 

Server 

![image](https://cdn-mineru.openxlab.org.cn/result/2026-12-17/2c9f108f-067b-4aaa-9208-85d7dae83da0/6e273cf2f3e33513d8a866fbcb60ba0ce12d2ebf8ae477a43bf443ea6b906de2.jpg)


Browser A 

WebRTC(bidirectional) 

Browser B 

## READINGS AND REFERENCES

## • High Performance Browser Networkin

Ilya Grigorik, O’Reilly 

Freely available at: https://hpbn.co 

Chapters 16 (Server-Sent Events) and 17 (WebSocket) are particularly relevant to this lecture 

## • Known Issues and Best Practices for the Use of Long Polling an Streaming in Bidirectional HTTP

RFC 6202 https://www.rfc-editor.org/info/rfc6202 

• HTML Living Standard —Server-Sent Events WHATWG https://html.spec.whatwg.org/multipage/server-sent-events.htm 

## READINGS AND REFERENCES

## • Using Server-Sent Events

MDN web doc https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events 

## • The WebSocket Protoco

RFC 6455 https://www.rfc-editor.org/info/rfc6455 

## • WebSocket AP

MDN web doc https://developer.mozilla.org/en-US/docs/Web/API/WebSocke 

## • WebRTC API

MDN web doc https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_AP 