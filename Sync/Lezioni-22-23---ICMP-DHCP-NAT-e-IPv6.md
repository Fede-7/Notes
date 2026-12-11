# Lezione 22-23 ICMP, DHCP, NAT e IPv6

## ICMP: quando IP deve comunicare

IP consegna i pacchetti su base best-effort, senza garantire la consegna: un pacchetto può essere scartato senza raggiungere la destinazione. L'**ICMP** (Internet Control Message Protocol) fornisce feedback: host e router lo usano per segnalare problemi di rete e scambiarsi informazioni diagnostiche. Ad esempio un router invia un messaggio ICMP Destination Unreachable quando non riesce a inoltrare un pacchetto; l'ICMP non riguarda solo gli errori, perché i messaggi Echo Request ed Echo Reply sono la base di ping.

### Incapsulamento e formato dei messaggi

I messaggi ICMP viaggiano come payload di ordinari datagrammi IP: il campo Protocol dell'header IPv4 identifica il payload con 1 = ICMP, 6 = TCP, 17 = UDP. Ogni messaggio inizia con tre campi, **Type**, **Code** e **Checksum**: Type e Code identificano il tipo di messaggio e il suo significato. A differenza di TCP e UDP, ICMP non ha campi di porta sorgente o destinazione.

![[5c44a1f92b7a5fea17fad50b485068e9971b1e97a945ec50261ed518f5ff6522.jpg|350]]

> [!def] Identificazione del pacchetto che ha causato l'errore
> Un messaggio di errore ICMP include informazioni sul datagramma IP originale che lo ha innescato: tradizionalmente l'header IP originale e i primi 8 byte del suo payload. Per TCP e UDP quei byte contengono le porte sorgente e destinazione, utili a identificare la comunicazione colpita; per un Echo Request contengono identificatore e numero di sequenza. ICMP riporta non solo cosa è andato storto, ma anche quale pacchetto ha causato l'errore.

I tipi ICMP principali sono i seguenti.

| Type | Code | Description |
|---|---|---|
| 0 | 0 | echo reply (to ping) |
| 3 | 0 | destination network unreachable |
| 3 | 1 | destination host unreachable |
| 3 | 2 | destination protocol unreachable |
| 3 | 3 | destination port unreachable |
| 4 | 0 | source quench (congestion control) |
| 8 | 0 | echo request |
| 9 | 0 | router advertisement |
| 10 | 0 | router discovery |
| 11 | 0 | TTL expired |
| 12 | 0 | IP header bad |

Quattro tipi fanno il lavoro del giorno: 8 e 0 sono il ping, 11 e 3/3 sono il traceroute; Wireshark etichetta il tipo 11 come time-to-live exceeded.

### Quando gli errori ICMP non vengono generati

Non ogni datagramma IP fallito genera un messaggio di errore ICMP.

- Nessun errore in risposta a un altro errore ICMP, per prevenire loop infiniti di errori.
- Nessun errore per pacchetti broadcast o multicast, per evitare una tempesta di risposte.
- Nessun errore per frammenti diversi dal primo: solo il primo frammento può innescare un errore ICMP.

Anche quando un errore potrebbe essere generato, i router possono limitarne la frequenza (rate-limiting) per proteggere le risorse di rete, e i firewall possono bloccare i messaggi ICMP impedendo che raggiungano il mittente.

> [!warning] Silenzio non prova nulla
> Assenza di errore ICMP non equivale a consegna riuscita.

### Come funziona ping

Ping verifica la raggiungibilità usando due messaggi ICMP.

- **Echo Request** (Type 8): il mittente trasmette un messaggio ICMP con identificatore, numero di sequenza e dati.
- **Echo Reply** (Type 0): la destinazione risponde restituendo gli stessi identificatore, numero di sequenza e dati.

![[af08752426bc2aefdb002df31c289c0987379f46cbc32492b5ab2feb12087357.jpg|300]]

Non serve alcun application server: gli Echo Request sono gestiti dallo stack di rete del sistema operativo, non da un'applicazione in ascolto su una porta. Una risposta conferma la raggiungibilità a livello di rete: la richiesta ha raggiunto un dispositivo che risponde e la sua risposta è tornata indietro.

> [!error] Ping positivo non significa servizio disponibile
> Un server può rispondere al ping mentre il suo web server è bloccato: il server è raggiungibile, ma il sito non è disponibile. Al contrario, se un host non risponde al ping non è detto che sia irraggiungibile: le richieste o le risposte possono essere perdute, un firewall può bloccare il traffico ICMP, la destinazione può essere configurata per non rispondere. Ping verifica la raggiungibilità IP, non la disponibilità delle applicazioni.

### Lettura dell'output di ping

L'output tipico di ping si legge come segue.

```text
$ ping iana.org
PING iana.org (192.0.43.8) 56(84) bytes of data.
64 bytes from 192.0.43.8: icmp_seq=1 ttl=51 time=98.2 ms
--- iana.org ping statistics ---
3 packets transmitted, 3 received, 0% packet loss
rtt min/avg/max/mdev = 98.0/98.5/99.4/0.60 ms
```

- `56(84) bytes of data`: 56 byte di dati ICMP, più 8 byte di header ICMP e 20 byte di header IPv4; nessun header TCP o UDP.
- `icmp_seq=1` identifica l'Echo Request: i numeri di sequenza abbinano le risposte alle richieste e individuano le risposte mancanti.
- `ttl=51` è il TTL residuo dell'Echo Reply: stima approssimativa degli hop del percorso di ritorno, ma il TTL iniziale è sconosciuto (se era 64, la risposta ha attraversato 13 router).
- `time=98.2 ms` è il round-trip time (RTT), dall'invio della richiesta alla ricezione della risposta.

Ping misura RTT e perdita di pacchetti osservata, non ritardo monodirezionale né disponibilità applicativa.

### Da dove viene l'RTT

L'RTT include quattro tipi di ritardo, elaborazione, accodamento, trasmissione e propagazione, lungo il percorso di andata e di ritorno. Il **ritardo di propagazione** dipende dalla lunghezza fisica del percorso e dalla velocità di propagazione, e domina l'RTT su lunghe distanze; il **ritardo di accodamento** varia con il traffico e causa fluttuazioni in congestione. Il **minimo RTT** osservato è spesso poco influenzato dall'accodamento; la variazione `mdev` indica quanto fluttuano gli RTT misurati, e variazioni grandi suggeriscono congestione o instabilità.

### Ping e livello di trasporto

Ping è un programma come gli altri, ma non usa alcun protocollo di trasporto: costruisce il messaggio ICMP da sé e lo consegna direttamente a IP, e la risposta torna allo stesso modo. In un ping non c'è segmento, porta o connessione. Su Linux può usare due tipi di socket.

- **Raw socket** (`SOCK_RAW`): l'applicazione costruisce il messaggio ICMP, header compreso, e lo passa al kernel per l'incapsulamento; richiede la capability `CAP_NET_RAW`, tipicamente di root o concessa al processo.
- **Ping socket** (`SOCK_DGRAM`): interfaccia ICMP ristretta per Echo Request/Reply; il kernel gestisce identificatore e checksum, ed è usabile senza privilegi se lo consente `ping_group_range`.

```c
int fd = socket(AF_INET, SOCK_RAW, IPPROTO_ICMP);
// Build ICMP Echo Request
// sendto(fd, ...);
// recvfrom(fd, ...);
// Parse ICMP Echo Reply
```

La capability si concede all'eseguibile con `sudo setcap cap_net_raw+ep ./raw_ping` (oppure `sudo ./raw_ping`); `+ep` sta per effective e permitted.

Due processi ping simultanei ricevono ciascuno le proprie risposte grazie a due campi: l'**Identifier** (16 bit) distingue le sessioni ping, con un ruolo simile al numero di porta, e il **Sequence Number** (16 bit) identifica le singole richieste dentro una sessione. L'Echo Reply copia entrambi i campi dalla richiesta corrispondente: l'identificatore associa le risposte al processo corretto, il numero di sequenza alle singole sonde. ICMP non ha porte TCP/UDP, ma i messaggi Echo forniscono i propri campi di identificazione.

## Da TTL a traceroute

Il TTL era pensato per prevenire i loop di instradamento; traceroute lo trasforma in strumento diagnostico.

- **TTL**: ogni router decrementa il TTL di un datagramma inoltrato, normalmente di uno.
- **Scadenza del TTL**: quando arriva a zero, il router scarta il datagramma e normalmente invia un messaggio ICMP Time Exceeded (Type 11, Code 0).
- **Identificazione del router**: la risposta ICMP contiene l'indirizzo IP del router che l'ha generata, permettendo al mittente di identificare quell'hop.
- **Meccanismo di traceroute**: invia pacchetti con valori di TTL crescenti, 1, 2, 3 e così via, facendoli scadere presso router successivi.

Traceroute scopre i router provocando deliberatamente la scadenza dei pacchetti lungo il percorso.

### Scoperta del percorso

Traceroute invia sonde verso la stessa destinazione aumentando progressivamente il loro TTL: ogni sonda scade presso un router successivo, che normalmente risponde con ICMP Time Exceeded (11/0).

![[9ead8d17622f21e0126ed3b5bea3b5211eb37c0ae21135b17ca8da583ebbb464.jpg|400]]

Alla destinazione, nel traceroute UDP, la destinazione risponde normalmente con ICMP Port Unreachable (3/3). Traceroute misura l'RTT verso ogni hop rispondente, tipicamente inviando tre sonde per valore di TTL.

### Errori ICMP nello spazio utente

Su Linux traceroute può usare un normale socket UDP per inviare le sonde e recuperare le informazioni di errore ICMP: si crea un socket UDP (`SOCK_DGRAM` con `IPPROTO_UDP`), si abilita `IP_RECVERR` per raccogliere gli errori di rete, si imposta il TTL desiderato e si invia una sonda UDP, poi si usa `recvmsg(MSG_ERRQUEUE)` per leggere le informazioni d'errore dal kernel.

```c
int fd = socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP);
int on = 1; setsockopt(fd, IPPROTO_IP, IP_RECVERR, &on, sizeof(on));
int ttl = 1; setsockopt(fd, IPPROTO_IP, IP_TTL, &ttl, sizeof(ttl));
sendto(fd, ...); // Send UDP
recvmsg(fd, &msg, MSG_ERRQUEUE); // Read ICMP msg from the err queue
```

Dall'errore letto si distinguono i casi seguenti.

- ICMP Type 11, Code 0: TTL scaduto presso un router intermedio.
- ICMP Type 3, Code 3: destinazione raggiunta, porta UDP non raggiungibile.
- L'indirizzo del router si ottiene dalle informazioni d'errore restituite dal kernel.

Quando un errore ICMP raggiunge il mittente, il kernel può tradurlo in un errore di socket riportato all'applicazione tramite `errno`.

| ICMPv4 message | Possible Linux errno | Meaning |
|---|---|---|
| Port Unreachable (3/3) | ECONNREFUSED | Destination UDP port closed |
| Host Unreachable (3/1) | EHOSTUNREACH | Host cannot be reached |
| Network Unreachable (3/0) | ENETUNREACH | Network cannot be reached |
| Fragmentation Needed (3/4) | EMSGSIZE | Packet exceeds the path MTU |

Da notare: `sendto()` può avere successo anche se l'errore ICMP arriva dopo; gli errori possono originarsi anche localmente, senza messaggi ICMP; l'assenza di risposta ICMP non implica consegna riuscita. Gli errori di socket espongono i problemi di livello di rete alle applicazioni nello spazio utente.

### Leggere un output di traceroute

Un esempio di output di traceroute.

```text
$ traceroute italia.it
traceroute to italia.it (151.101.195.10), 30 hops max, 60 byte packets
1 _gateway (100.75.0.1) 1.785 ms 1.726 ms 2.633 ms
3 212.189.220.46 31.333 ms 212.189.220.218 4.657 ms 212.189.220.46 11.247 ms
6 * * *
```

- Ogni riga rappresenta un hop: tre sonde producono tre misurazioni di RTT; i nomi dei router, quando disponibili, danno informazioni aggiuntive.
- Indirizzi IP diversi allo stesso hop possono indicare percorsi multipli o bilanciamento di carico, come all'hop 3.
- Gli RTT non sono necessariamente crescenti: ogni sonda è una misurazione indipendente di andata e ritorno, influenzata da instradamento, elaborazione e accodamento.
- `* * *` significa nessuna risposta entro il timeout: le sonde sono andate in timeout, e il router può stare filtrando o limitando le risposte ICMP.

Quando il percorso tace non si può dire se i pacchetti siano arrivati: un asterisco indica solo assenza di risposta entro il timeout, perché la sonda o la sua risposta ICMP può essere stata filtrata, perduta o limitata. Asterischi in mezzo seguiti da hop che rispondono mostrano che i pacchetti con TTL più alti hanno raggiunto router più avanti: un hop silenzioso non significa percorso rotto. Gli RTT includono il percorso di ritorno, e le risposte ICMP possono viaggiare su una rotta diversa dalle sonde; il NAT può complicare l'interpretazione, nascondendo o cambiando le informazioni di indirizzamento. Traceroute rivela i router che rispondono, non necessariamente il percorso completo fino alla destinazione.

### Sonde UDP contro sonde ICMP

Stesso meccanismo TTL, tipi di sonda e condizioni di terminazione diversi.

- **Sonde UDP** (predefinito su Linux): datagrammi UDP verso porte con numeri alti; la destinazione risponde con ICMP Port Unreachable (3/3). Pacchetto `[header IP | header UDP | dati UDP]`, IPv4 = 17 (UDP).
- **Sonde ICMP Echo** (`traceroute -I`, `tracert` su Windows): inviano Echo Request, simili al ping; la destinazione risponde con ICMP Echo Reply (0/0). Pacchetto `[header IP | ICMP Echo Request]`, IPv4 = 1 (ICMP).
- **Router intermedi**: in entrambi i casi i router dove il TTL scade rispondono con ICMP Time Exceeded (11/0).

Le politiche di filtraggio differiscono: sonde UDP e sonde ICMP Echo possono essere trattate diversamente dai firewall.

> [!def] Abbinamento delle risposte alle sonde
> Con sonde UDP, gli errori ICMP citano l'header IP originale e almeno i primi 8 byte del payload, incluse le porte UDP sorgente e destinazione: il kernel usa queste porte per identificare il socket mittente, anche se la porta sorgente fu assegnata implicitamente, e porte di destinazione diverse distinguono le singole sonde. Con sonde ICMP Echo non ci sono porte UDP: l'Identifier distingue le sessioni Echo e il Sequence Number le singole sonde, e questi campi sono copiati nelle Echo Reply e inclusi nei pacchetti citati. Le risposte ICMP trasportano informazioni sufficienti ad associarle alle sonde originali.

### DNS e opzioni di traceroute

Traceroute può usare il DNS prima e durante la scoperta del percorso.

- **Forward DNS lookup**: risolve il hostname di destinazione in un indirizzo IP (A per IPv4, AAAA per IPv6), chiedendo la risoluzione ricorsiva con Recursion Desired (RD = 1).
- **Reverse DNS lookup (PTR)**: prova a tradurre gli indirizzi IP dei router rispondenti in hostname.
- `traceroute -n`: salta le ricerche DNS inverse e mostra indirizzi IP numerici, evitando i ritardi delle lookup DNS.

| Opzione | Effetto |
|---|---|
| -n | Disable reverse DNS lookup. |
| -q 1 | Send one probe per TTL value. |
| -m 5 | Set the maximum TTL to 5. |
| -w 3 | Wait up to 3 seconds for each probe response. |

### Altre funzioni dell'ICMP

Oltre alla segnalazione di errori e alla diagnostica, ICMP ha altre funzioni.

- **Fragmentation Needed** (Type 3, Code 4): quando un pacchetto supera l'MTU in uscita e il bit DF è impostato, il router lo scarta e riporta al mittente l'MTU supportato.
- **Packet Too Big** (Type 2): i router IPv6 non frammentano mai; se un pacchetto supera l'MTU in uscita, il router lo scarta e riporta l'MTU supportato.
- **Source Quench** (Type 4): originariamente pensato per segnalare congestione, oggi deprecato; la congestione è gestita dai protocolli di trasporto, eventualmente assistiti da ECN.
- **Redirect** (Type 5): informa un host su un router di next hop migliore; spesso disabilitato o limitato per sicurezza.
- **Router Discovery** (Types 9/10): permette agli host IPv4 di scoprire i router; oggi i default gateway si configurano comunemente tramite DHCP.

Con IPv6, ICMPv6 supporta inoltre Neighbor Discovery e router discovery, e introduce Packet Too Big (Type 2), essenziale per il Path MTU Discovery proprio perché i router IPv6 non frammentano i pacchetti.

## Troubleshooting di rete

L'approccio alla risoluzione dei problemi è bottom-up: si parte dal basso, controllando interfaccia di rete, configurazione IP e default gateway prima di indagare sui servizi remoti.

![[6109745d1d5beef58332db36185f01c758bf8b09f76ebacff34d306cc6bd8cfe.jpg|350]]

Si usa ICMP per la diagnostica: ping verifica la raggiungibilità, traceroute identifica i router rispondenti lungo il percorso. I fallimenti vanno interpretati con cura: risposte ICMP mancanti non indicano necessariamente un problema di connettività, perché firewall e politiche di filtraggio possono impedire le risposte.

| Command | Question it answers | Where it looks |
|---|---|---|
| ip link, ip addr | am I connected, and who am I | this machine |
| ip route | where does my traffic go first | this machine |
| ping | does a datagram get there and back | the path |
| traceroute | how far does it get before it stops | the path |
| dig | does the name become an address | the name service |
| ss -tn | are the sockets I expect open | this machine |
| nmap | who is up, which ports answer | the other end |
| nc | does the service actually speak | the other end |
| tcpdump | what really left this machine | every layer |

### tcpdump

**TCPdump** è un analizzatore di pacchetti da riga di comando usato per catturare e ispezionare il traffico di rete su un'interfaccia. La **cattura** raccoglie i pacchetti in entrata e in uscita; il **filtraggio** seleziona il traffico per protocolli, indirizzi IP e porte; l'**ispezione** mostra header, timestamp, indirizzi e opzionalmente il payload. L'**analisi offline** salva i pacchetti in un file PCAP per analisi successiva con TCPdump o Wireshark; la cattura richiede di solito privilegi di root o opportune capability Linux.

I comandi principali sono i seguenti.

| Command | Description |
|---|---|
| tcpdump -D | List available interfaces |
| tcpdump -i eth0 | Capture on a specific interface |
| tcpdump -i any | Capture on all available interfaces |
| tcpdump -nn | Disable hostname and port name resolution |
| tcpdump icmp | Capture only ICMP traffic |
| tcpdump port 80 | Filter traffic by port |
| tcpdump host 8.8.8.8 | Filter traffic by IP address |
| tcpdump -w capture.pcap | Save packets to a file |
| tcpdump -r capture.pcap | Read previously captured packets |

I filtri selezionano anche i messaggi ICMP per tipo: `tcpdump -i any icmp` cattura tutti i messaggi ICMPv4, `tcpdump -nn -v icmp` li ispeziona con i campi dell'header IP, `tcpdump 'icmp[0] == 8'` solo Echo Request, `tcpdump 'icmp[0] == 0'` solo Echo Reply, `tcpdump 'icmp[0] == 11'` i Time Exceeded e `tcpdump 'icmp[0] == 3'` i Destination Unreachable.

## DHCP: assegnazione automatica degli indirizzi

Dentro un blocco di indirizzi, gli IP vanno assegnati alle singole interfacce in due modi: manualmente, uno a uno, o automaticamente, lasciando che la rete assegni un IP libero agli host in arrivo con il **DHCP** (Dynamic Host Configuration Protocol). Oltre all'indirizzo IP, DHCP fornisce le informazioni per entrare nella rete, come subnet mask, indirizzo del default gateway e del server DNS locale. È un meccanismo plug-and-play, tipicamente usato nelle case.

> [!def] DHCP come protocollo client-server
> Un host appena arrivato (client) contatta un server DHCP per ricevere le informazioni di rete; il servizio può essere fornito da un computer o dal router stesso. Formalmente, DHCP è un protocollo di livello applicazione.

### I quattro passi dell'ingresso in rete

L'aggiunta di un nuovo host è principalmente un processo in 4 passi.

1. **DHCP server discovery**: il nuovo host invia in broadcast un messaggio DHCP discovery (UDP sulla porta di destinazione 67) con IP di destinazione `255.255.255.255` e IP sorgente `0.0.0.0`, più un transaction ID casuale.
2. **DHCP server offer**: un server che riceve la discovery risponde in broadcast (sulla porta di destinazione 68) offrendo una configurazione di rete, con il campo yiaddr, Your Internet ADDRess; possono esserci più server.
3. **DHCP request**: il cliente seleziona l'offerta accettata ri-ecoando il messaggio di offerta, e trasmette in broadcast la selezione per informare gli altri server.
4. **DHCP ACK**: messaggio finale che conferma la transazione; il server trasmette l'ack in broadcast, perché l'IP non è ancora assegnato.

![[78eb4556c537fe94fb84b622ee5c6d878e09dbaf3099254394bab0050a08ea80.jpg|400]]

Un host appena connesso non ha un indirizzo IP: come contatta un server DHCP? Con il broadcast iniziale, il client invia la DHCP Discover da `0.0.0.0:68` verso `255.255.255.255:67`. Le risposte Offer e ACK possono essere in broadcast o unicast, a seconda del flag broadcast del client e delle sue capacità; in unicast il server usa l'indirizzo MAC del client e l'IP offerto.

### DHCP relay agent

Tutto funziona senza intoppi quando il server DHCP e l'host in arrivo sono nella stessa sottorete. Se il server esiste ma in una sottorete diversa, serve un **DHCP relay agent** che inoltri i messaggi DHCP, e un router può fare questo: configurando il router come relay agent, anche gli host delle sottoreti `223.1.1.0/24` e `223.1.3.0/24` sono serviti dallo stesso DHCP.

![[0a4c4f486d44493220ec780dcd02a953e11165844e7cde51422b10cea7a228b8.jpg|350]]

### Lease e rinnovo

Il DHCP assegna gli indirizzi temporaneamente, con un contratto di **lease**. Il client rinnova normalmente il lease prima della scadenza per continuare a usare l'indirizzo; se il lease scade senza rinnovo, il client deve smettere di usarlo, e l'indirizzo può essere riassegnato.

- **Rinnovo del lease**: il client tenta il rinnovo a T1, tipicamente il 50% della durata del lease, con un DHCP Request in unicast; se non riesce, a T2 (tipicamente l'87,5%), trasmette in broadcast.
- **Cambio di sottorete**: passare a una sottorete IP diversa richiede normalmente un nuovo indirizzo IP e una nuova configurazione.

> [!warning] Impatto sul TCP
> Una connessione TCP stabilita è identificata da indirizzi IP e porte sorgente e destinazione: cambiare l'indirizzo IP locale rompe normalmente la connessione.

### Ispezionare la configurazione fornita da DHCP

In Linux il comando `ip` mostra la configurazione di rete fornita dal DHCP.

```text
$ ip addr show wlp9s0
2: wlp9s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 state UP
    inet 100.103.0.64/16 brd 100.103.255.255 scope global dynamic wlp9s0
       valid_lft 84532sec preferred_lft 84532sec
$ ip route
default via 100.103.0.1 dev wlp9s0 proto dhcp metric 600
100.103.0.0/16 dev wlp9s0 proto kernel scope link src 100.103.0.64
```

- `ip addr show wlp9s0` mostra la configurazione dell'interfaccia Wi-Fi: indirizzo MAC, IPv4 `100.103.0.64/16` e broadcast.
- `dynamic` e `valid_lft` indicano che l'indirizzo è configurato dinamicamente e mostrano il tempo di validità rimasto; `preferred_lft` è il tempo di preferenza per nuove connessioni.
- `ip route` mostra le voci principali della tabella di instradamento: il default gateway `100.103.0.1` con preferenza 600 e la rete direttamente connessa `100.103.0.0/16`.
- `proto dhcp` indica che la rotta predefinita è stata installata dalla configurazione DHCP; `kernel` indica che è stata installata dal kernel.

Su Windows il comando `ipconfig /all` mostra le stesse informazioni: `DHCP Enabled: Yes` indica che l'interfaccia ottiene automaticamente le impostazioni IPv4; `IPv4 Address` e `Subnet Mask` identificano host e sottorete locale; `Default Gateway` è il router per le reti esterne; `DHCP Server` e `DNS Server` mostrano chi fornisce i due servizi; `Lease Obtained` e `Lease Expires` indicano quando il lease è stato ottenuto e quando scade, e il client lo rinnova normalmente prima della scadenza.

## NAT: Network Address Translation

Su Internet miliardi di dispositivi dovrebbero avere indirizzi univoci per essere raggiungibili da chiunque, ma è davvero necessario che tutti siano visibili? Far raggiungere dall'esterno tutti i dispositivi di una rete locale presenta problemi chiari: gli indirizzi IP sono finiti; per dispositivi collegati solo localmente è spesso irragionevole o indesiderabile esporli tutti su Internet; gli amministratori locali dovrebbero conoscere perfettamente la struttura del blocco IP per assegnare gli indirizzi liberi, cosa spesso non nelle loro mani.

> [!def] NAT
> Il Network Address Translation è un servizio che rimappa gli indirizzi IP dei pacchetti all'interno di una rete in indirizzi diversi (network masquerading). NAT usa una tabella di traduzione per mappare indirizzi IP e porte privati verso un indirizzo IP esterno e numeri di porta; la funzione è tipicamente implementata nei router.

La rete mascherata si chiama anche **rete privata** o realm con indirizzi privati: gli indirizzi privati sono validi solo all'interno della rete privata.

![[09caf3c3f070cd316395bef50aaf9eb442f5d77ff0f253e7c3cce5a231462e5a.jpg|400]]

### Spazio di indirizzi privato IPv4

La RFC 1918 riserva tre blocchi di indirizzi per le reti private.

| Block | Address range |
|---|---|
| 10.0.0.0/8 | 10.0.0.0 – 10.255.255.255 |
| 172.16.0.0/12 | 172.16.0.0 – 172.31.255.255 |
| 192.168.0.0/16 | 192.168.0.0 – 192.168.255.255 |

- Gli indirizzi sono **riutilizzabili**: reti private diverse possono usare gli stessi indirizzi indipendentemente.
- Non sono **instradabili pubblicamente**: gli indirizzi privati non vengono instradati sull'Internet pubblica.
- Il **NAT** permette agli host con indirizzi privati di comunicare con host pubblici tramite la traduzione degli indirizzi.
- Caso speciale: `127.0.0.0/8` è riservato al loopback, non alle reti private.

### Funzionamento della traduzione

In una rete locale con sottorete `10.0.0.0/24` dietro un router NAT, il router si comporta come un passatore di messaggi che riscrive gli IP secondo la tabella di traduzione.

- I pacchetti **in uscita** hanno indirizzi IP e porte sorgente riscritti con il singolo IP del lato WAN (ad esempio `138.76.29.7`) e una porta nuova (ad esempio `5001`).
- I pacchetti **in ingresso** hanno indirizzi e porte di destinazione riscritti con l'indirizzo IP specifico dell'host sul lato LAN (ad esempio `10.0.0.1`) e la porta iniziale (ad esempio `3345`).

| NAT translation table | |
|---|---|
| WAN side | LAN side |
| 138.76.29.7, 5001... | 10.0.0.1, 3345... |

Il router NAT può preservare la porta sorgente originale o assegnarne una diversa per evitare conflitti quando più host usano la stessa porta. Poiché la porta è di 16 bit, i NAT possono gestire oltre 60.000 connessioni simultanee.

![[5439143dfc6d53ab0420892cedc81d2b6e4c67f7fe9b1530bbf303cef8ed1c61.jpg|400]]

### Basic NAT e NAPT

Il **Basic NAT** traduce gli indirizzi IP e richiede un indirizzo esterno diverso per ogni host interno mappato simultaneamente. Il **NAPT** (Network Address and Port Translation) traduce anche le porte TCP/UDP, permettendo a più host di condividere un unico indirizzo esterno. In pratica i router domestici usano NAPT, comunemente chiamato semplicemente NAT.

![[b06ebff4d66d3c3ac1178c507bc93ce55b593723d73f2b79ea15d85f1c1744c8.jpg|350]]

### NAT appartenente a quale livello?

NAT è implementato nei router, ma modifica sia gli indirizzi IP sia le porte del livello di trasporto.

- NAT non è un protocollo di livello applicazione: è una funzione di elaborazione dei pacchetti, tipicamente implementata nei router o nei firewall.
- Il NAT tradizionale opera a livello 3 (Rete): traduce gli indirizzi IP.
- Il NAPT opera anche su informazioni di livello 4 (Trasporto): traduce i numeri di porta TCP/UDP per distinguere le comunicazioni.
- Implicazioni di stratificazione: a differenza di un tradizionale router IP, un router NAPT deve ispezionare e modificare gli header del livello di trasporto.

NAT è una funzione di livello di rete che, nella forma NAPT, attraversa i confini di livello per accedere alle informazioni del livello di trasporto.

> [!info] Come più host condividono un solo indirizzo esterno
> La tabella di traduzione mappa gli indirizzi IP e le porte interni verso un indirizzo esterno e numeri di porta. L'elaborazione attraversa i livelli: vengono esaminati gli header TCP/UDP, non solo l'header IP. I pacchetti vengono modificati traducendo indirizzi e, quando serve, porte, aggiornando i checksum interessati. Altri protocolli richiedono trattamento speciale: ICMP Echo usa un Identifier al posto delle porte. NAPT va oltre il comune inoltro IP ispezionando e modificando informazioni sopra il livello di rete.

### Carrier-Grade NAT

Cosa succede se l'indirizzo assegnato a un host o a un router non è né privato (RFC 1918) né pubblicamente instradabile?

- Lo **Shared Address Space** (`100.64.0.0/10`) è riservato alle reti dei fornitori di servizio, in particolare per i deploy CGNAT.
- Il **Carrier-Grade NAT** è la traduzione di indirizzi e porte fatta dall'ISP, che permette a più clienti di condividere indirizzi IPv4 pubblici.
- **Double NAT**: un router domestico esegue una traduzione, seguita da un'altra presso l'ISP.
- **Connettività in ingresso limitata**: il port forwarding sul solo router di casa è in genere insufficiente quando anche l'ISP fa NAT.

Il CGNAT preserva gli indirizzi IPv4 pubblici condividendoli tra più clienti.

> [!warning] Il costo del NAPT
> I numeri di porta identificano normalmente gli endpoint di trasporto, ma NAPT li usa anche per distinguere le comunicazioni di host diversi; i router devono ispezionare e modificare gli header TCP/UDP, non solo gli header IP. L'operazione è stateful: i router devono mantenere le tabelle di traduzione, e perderle può rompere le connessioni attive. Gli host dietro NAPT non sono direttamente raggiungibili da Internet senza apposite mappature. NAPT preserva gli indirizzi IPv4 pubblici, ma introduce complessità e compromette il principio end-to-end.

### Esempio di configurazione di una LAN

Nell'esempio si crea una nuova sottorete locale (LAN) dentro una rete preesistente (WAN). L'amministratore della WAN fornisce l'IP della WAN `150.100.0.0/16`, il gateway verso l'esterno `150.100.50.1` e un IP libero per la nuova rete `150.100.50.10`; si usa un router con NAT e la nuova LAN sarà `192.168.1.0/24`, riservato alle reti locali.

![[293d889063f70dc772dd45b60309442b94bec6132821f49db8e0d3ee00981522.jpg|400]]

- **Lato WAN del router**: si specificano l'IP del router nella WAN (`150.100.50.10`), la subnet della WAN (mask `255.255.0.0`), il gateway (`150.100.50.1`) e uno o più DNS; con DHCP sulla WAN si può anche usare un IP dinamico.
- **Lato LAN del router**: si assegna all'interfaccia LAN l'IP `192.168.1.1/24`, tipicamente `.1` della rete.
- **DHCP sul router**: si specificano l'address pool (ad esempio da `192.168.1.100` a `192.168.1.250`), il lease time, cioè il timeout dopo cui l'IP è riutilizzabile, e gateway e DNS per gli host.
- **Configurazione degli host**: in modalità Automatic (DHCP) l'host ottiene un IP dal pool; in modalità manuale si specificano indirizzo IP statico, subnet mask, gateway e DNS.
- **Instradamento**: gli host inviano i pacchetti al router locale, ignari della WAN esterna, che li inoltra verso il router della WAN e possibilmente verso Internet.
- **Nuovi host**: si connettono con IP manuale, fuori dal pool DHCP, o automatico, dentro il pool.

## IPv6

Nei primi anni 1990 l'**IETF** (Internet Engineering Task Force), ONG fondata nel 1986, iniziò uno sforzo per sviluppare un successore di IPv4 e fronteggiare la carenza di indirizzi a 32 bit. IPv6 fu progettato per garantire più indirizzi, ma fu anche l'occasione per aggiornare altri aspetti di IPv4 sull'esperienza operativa accumulata. Non è certo quando gli indirizzi IPv4 finiranno, ma il 3 febbraio 2011 IANA esaurì il suo pool centrale di indirizzi non allocati, distribuendo gli ultimi cinque blocchi /8 ai Regional Internet Registries. Quanto a IPv5: fu proposto nel 1979, basato sullo sperimentale Internet Stream Protocol (ST), e fu abbandonato principalmente per la carenza di indirizzi, essendo ancora a 32 bit.

### Vantaggi di IPv6

- **Capacità di indirizzamento espansa**: da 32 a 128 bit, circa 3.4028237e+38 indirizzi, tanto che ogni granello di sabbia del pianeta può essere indirizzabile via IP.
- **Header a lunghezza fissa di 40 byte**: alcuni campi di IPv4 sono stati eliminati o resi opzionali.
- **Flow labeling**: i pacchetti di alcune applicazioni, ad esempio streaming audio/video, possono essere raggruppati in un flusso unico con identificazione specifica; il ruolo e l'uso precisi dei flow sono ancora in discussione.
- **Anycast**: un tipo di indirizzo del tutto nuovo, che consegna il pacchetto a uno qualsiasi di un gruppo: lo specchio più vicino, il resolver più vicino.

### Notazione degli indirizzi IPv6

Un indirizzo IPv6 ha otto gruppi di quattro cifre esadecimali separati da due punti: in decimale puntato, sedici byte sarebbero illeggibili. Ad esempio `8000:0000:0000:0000:0123:4567:89AB:CDEF` si scrive `8000::123:4567:89AB:CDEF`.

- Gli **zeri iniziali** dentro un gruppo possono essere omessi, quindi `0123` diventa `123`.
- Una **sequenza di gruppi di zeri** può essere sostituita da `::`, ma solo una volta per indirizzo: due volte renderebbero ambigua la lunghezza.
- Un indirizzo IPv4 può essere scritto dopo una coppia di due punti, come in `::ffff:192.31.20.46`.

La riga `fe80::` vista nella configurazione di rete è uno di questi indirizzi: quella macchina ha avuto un indirizzo IPv6 fin dall'inizio.

### Il datagramma IPv6

I campi del datagramma IPv6 sono i seguenti.

- **Version** (4 bit): il numero di versione IP; IPv6 porta ovviamente il valore 6.
- **Traffic class** (8 bit): come il campo TOS di IPv4, può dare priorità ai datagrammi, ad esempio voice-over-IP rispetto a SMTP.
- **Flow label** (20 bit): identifica un flusso di datagrammi.
- **Payload length** (16 bit): il numero di byte del payload, header di 40 byte escluso.
- **Next header** (8 bit): il protocollo di livello superiore destinatario del contenuto, ad esempio TCP o UDP; simile al campo protocol di IPv4.
- **Hop limit** (8 bit): il time-to-live, come il campo TTL di IPv4, decrementato a ogni inoltro.
- **Source** e **destination address** (128+128 bit): gli indirizzi IPv6 a 128 bit.
- **Data** (variabile): la porzione di payload del datagramma.

![[ae8bd7bc8b20f9494352349c53515afdf172094bcd33249dbb2645e9882db0ae.jpg|400]]

Cosa resta simile ad IPv4: l'**Hop limit** sostituisce il TTL, che era specificato in secondi ma usato da tutti come contatore di hop, e il nuovo nome è più appropriato. Il **Next header** fa due lavori: nomina il protocollo di trasporto oppure punta al primo di una catena di header opzionali, unendo Upper-layer protocol e Options. Il **Payload length** conta ciò che segue l'header, non l'intero datagramma come in IPv4, quindi un payload può arrivare a 65.535 byte interi.

### Cosa manca rispetto a IPv4

- **Campi di frammentazione**: IPv6 non permette frammentazione e riassemblaggio sui router intermedi, ma solo sugli host; il router scarta il datagramma e invia un Packet Too Big, e il mittente reinvia con datagrammi più piccoli.
- **Header checksum**: richiede tempo sui router ed è ridondante, perché i protocolli di livello di collegamento tipicamente eseguono il checksum sull'intero pacchetto.
- **Options**: non fanno più parte dell'header IP standard; alcune opzioni si specificano nel campo next header, insieme agli identificatori TCP/UDP.

### Da IPv4 a IPv6: la transizione

Il problema grande di IPv6 è che non è retrocompatibile: i sistemi capaci di IPv4 non sanno gestire datagrammi IPv6.

- **Flag day**: in data prestabilita tutte le macchine sarebbero state spente e aggiornate a IPv6; fu un caos anche per la piccola rete dell'epoca di TCP, e su miliardi di dispositivi è ancora più impensabile oggi.
- **Dual Stack** (coesistenza): host e router supportano sia IPv4 sia IPv6, selezionando il protocollo appropriato per ogni destinazione.
- **Tunneling**: i datagrammi IPv6 sono incapsulati dentro datagrammi IPv4 per attraversare reti solo IPv4, con transizione graduale in cui i due protocolli coesistono mentre il deploy di IPv6 si espande.

> [!def] Il tunnel come incapsulamento
> Due router IPv6 con solo IPv4 in mezzo: l'intero datagramma IPv6 diventa il payload di un datagramma IPv4 indirizzato alla fine del tunnel. Nei tunnel configurati i router B ed E sono gli endpoint: B seleziona il tunnel tramite la sua tabella di inoltro IPv6, incapsula il datagramma IPv6 in un datagramma IPv4 con destinazione E e Protocol = 41. I router intermedi C e D inoltrano usando l'indirizzo di destinazione IPv4 esterno, senza elaborare il datagramma IPv6. E riceve il pacchetto, riconosce Protocol 41, rimuove l'header esterno e inoltra il datagramma IPv6 originale verso F.

![[95a59fc5cfe5525805fd700616c34dd52391c362b3d10d95eb7f33424ac7881c.jpg|400]]

La transizione è lenta: circa il 30% degli utenti che accedevano a Google usava IPv6 alla fine del 2020, quasi il 50% nel 2026 (`https://www.google.com/intl/en/ipv6/statistics.html`). I grandi operatori mobili sono stati i principali motori del deploy di IPv6, riducendo la dipendenza dai pochi indirizzi IPv4 pubblici. La migrazione richiede coordinamento tra host, router, reti e fornitori di servizio, mentre i protocolli applicativi possono evolvere con cambi limitati agli endpoint che comunicano: il deploy di IPv6 non è solo un aggiornamento tecnico, ma una transizione graduale a scala di Internet.

## Riepilogo

- Il DHCP assegna dinamicamente indirizzi IPv4 e configurazione di rete (subnet mask, default gateway, server DNS) tramite lo scambio Discover, Offer, Request, ACK.
- I broadcast DHCP sono locali a una sottorete; i relay agent permettono a server centralizzati di servire più sottoreti, e gli indirizzi sono concessi in lease e rinnovati periodicamente.
- Il NAPT, comunemente chiamato NAT, permette a più host privati di condividere un indirizzo IPv4 esterno traducendo indirizzi e porte.
- Il NAT richiede stato di traduzione, complica le connessioni in ingresso e ha contribuito a prolungare la vita di IPv4.
- IPv6 fornisce indirizzi a 128 bit, un header base fisso di 40 byte, header di estensione, nessun checksum e nessuna frammentazione da parte dei router; la migrazione da IPv4 è graduale.
- L'ICMP è il protocollo di controllo di livello di rete: messaggi incapsulati in IP senza porte, errori che identificano la loro causa, ping e traceroute come strumenti diagnostici e feedback non garantito.