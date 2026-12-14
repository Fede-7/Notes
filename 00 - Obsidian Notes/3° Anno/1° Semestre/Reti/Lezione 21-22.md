# Lezione 21-22 Rete: ICMP, DHCP, NAT e IPv6

## ICMP: quando IP deve comunicare

IP consegna i pacchetti su base best-effort, senza garantire la consegna: un pacchetto può essere scartato senza raggiungere la destinazione. L'**ICMP** (Internet Control Message Protocol) fornisce feedback: host e router lo usano per segnalare problemi di rete e scambiarsi informazioni diagnostiche. Ad esempio un router può inviare un messaggio ICMP Destination Unreachable quando non riesce a inoltrare un pacchetto, ma l'ICMP non riguarda solo gli errori: i messaggi Echo Request ed Echo Reply sono la base di ping.

### Incapsulamento e formato dei messaggi

I messaggi ICMP viaggiano come payload di ordinari datagrammi IP: il campo Protocol dell'header IPv4 identifica il payload con 1 = ICMP, 6 = TCP, 17 = UDP. Ogni messaggio ICMP inizia con tre campi, **Type**, **Code** e **Checksum**: Type e Code identificano il tipo di messaggio e il suo significato. A differenza di TCP e UDP, l'ICMP non ha campi di porta sorgente o destinazione.

> [!def] Identificazione del pacchetto che ha causato l'errore
> Un messaggio di errore ICMP include informazioni sul datagramma IP originale che lo ha innescato: tradizionalmente l'header IP originale e i primi 8 byte del suo payload. Per TCP e UDP quei byte contengono le porte sorgente e destinazione, utili a identificare la comunicazione colpita; per un Echo Request contengono identificatore e numero di sequenza, utili a identificare il ping colpito. L'ICMP riporta non solo cosa è andato storto, ma anche quale pacchetto ha causato l'errore.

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

Quattro di questi tipi fanno tutto il lavoro del giorno: 8 e 0 sono il ping, 11 e 3/3 sono il traceroute; Wireshark etichetta il tipo 11 come time-to-live exceeded.

### Quando gli errori ICMP non vengono generati

Non ogni datagramma IP fallito genera un messaggio di errore ICMP.

- Nessun errore va generato in risposta a un altro errore ICMP, per prevenire loop infiniti di errori.
- Nessun errore per pacchetti broadcast o multicast, per evitare una tempesta di risposte.
- Nessun errore per frammenti diversi dal primo: solo il primo frammento può innescare un errore ICMP.

Anche quando un errore potrebbe essere generato, i router possono limitarne la frequenza (rate-limiting) per proteggere le risorse di rete, e i firewall possono bloccare i messaggi ICMP impedendo che raggiungano il mittente.

> [!warning] Silenzio non prova nulla
> Assenza di errore ICMP non equivale a consegna riuscita.

### Come funziona ping

Ping verifica la raggiungibilità usando due messaggi ICMP.

- **Echo Request** (Type 8): il mittente trasmette un messaggio ICMP contenente un identificatore, un numero di sequenza e dei dati.
- **Echo Reply** (Type 0): la destinazione risponde restituendo gli stessi identificatore, numero di sequenza e dati.

Non serve alcun application server: gli Echo Request sono gestiti normalmente dallo stack di rete del sistema operativo, non da un'applicazione in ascolto su una porta. Una risposta conferma la raggiungibilità a livello di rete: la richiesta ha raggiunto un dispositivo che risponde, e la sua risposta è tornata indietro.

> [!error] Ping positivo non significa servizio disponibile
> Immaginate un server che risponde al ping ma il cui web server si è bloccato: il server è raggiungibile, ma il sito non è disponibile. Al contrario, se un host non risponde al ping non si può concludere che sia irraggiungibile: l'Echo Request o l'Echo Reply possono essere perduti, un firewall può bloccare il traffico ICMP, la destinazione può essere configurata per non rispondere agli Echo Request. Ping verifica la raggiungibilità IP, non la disponibilità delle applicazioni.

### Lettura dell'output di ping

```bash
$ ping iana.org
PING iana.org (192.0.43.8) 56(84) bytes of data.
64 bytes from 192.0.43.8: icmp_seq=1 ttl=51 time=98.2 ms
--- iana.org ping statistics ---
3 packets transmitted, 3 received, 0% packet loss
rtt min/avg/max/mdev = 98.0/98.5/99.4/0.60 ms
```

- `56(84) bytes of data`: 56 byte di dati ICMP, più 8 byte di header ICMP e 20 byte di header IPv4; nessun header TCP o UDP è coinvolto.
- `icmp_seq=1` identifica l'Echo Request: ping invia più richieste, e i numeri di sequenza aiutano ad abbinare le risposte alle richieste e a individuare le risposte mancanti.
- `ttl=51` è il TTL residuo dell'Echo Reply: dà una stima approssimativa del numero di hop del percorso di ritorno, ma il TTL iniziale è sconosciuto (se era 64, la risposta ha attraversato 13 router).
- `time=98.2 ms` è il round-trip time (RTT), dall'invio dell'Echo Request alla ricezione dell'Echo Reply.

Ping misura RTT e perdita di pacchetti osservata, non ritardo monodirezionale né disponibilità applicativa.

### Da dove viene l'RTT

L'RTT include quattro tipi di ritardo, elaborazione, accodamento, trasmissione e propagazione, lungo il percorso di andata e di ritorno. Il **ritardo di propagazione** dipende dalla lunghezza fisica del percorso e dalla velocità di propagazione, e può dominare l'RTT su lunghe distanze; il **ritardo di accodamento** varia con il traffico di rete e può causare fluttuazioni, soprattutto in congestione. Il **minimo RTT** osservato è spesso poco influenzato dall'accodamento; la variazione `mdev` indica quanto fluttuano gli RTT misurati, e variazioni grandi possono suggerire congestione o altra instabilità. L'RTT riflette sia il ritardo di fondo del percorso sia le condizioni variabili della rete.

### Ping e livello di trasporto

Ping è un programma come gli altri: quale protocollo di trasporto usa? Nessuno. Costruisce il messaggio ICMP da sé e lo consegna direttamente a IP, e la risposta torna allo stesso modo: ICMP in entrambe le direzioni, senza segmento, senza porta e senza connessione da nessuna parte in un ping. Su Linux può usare due tipi di socket.

- **Raw socket** (`SOCK_RAW`): l'applicazione costruisce il messaggio ICMP, header compreso, e lo passa al kernel per l'incapsulamento e la trasmissione IP; offre maggiore controllo ma richiede privilegi elevati, la capability `CAP_NET_RAW`, tipicamente disponibile a root o concessa esplicitamente al processo.
- **Ping socket** (`SOCK_DGRAM`): l'applicazione usa un'interfaccia ICMP ristretta, principalmente per Echo Request/Reply; il kernel gestisce alcuni dettagli ICMP, incluso identificatore e checksum, e può essere usato da processi senza privilegi se consentito dalla configurazione di sistema (`ping_group_range`).

```c
int fd = socket(AF_INET, SOCK_RAW, IPPROTO_ICMP);
// Build ICMP Echo Request
// sendto(fd, ...);
// recvfrom(fd, ...);
// Parse ICMP Echo Reply
```

La capability si concede all'eseguibile con `gcc raw_ping.c -o raw_ping` e poi `sudo setcap cap_net_raw+ep ./raw_ping` (oppure `sudo ./raw_ping`); `+ep` sta per effective e permitted.

Due processi ping simultanei ricevono ciascuno le proprie Echo Reply grazie a due campi: l'**Identifier** (16 bit) distingue le diverse sessioni ping, con un ruolo simile a quello del numero di porta, e il **Sequence Number** (16 bit) identifica le singole Echo Request dentro una sessione. L'Echo Reply copia entrambi i campi dalla Echo Request corrispondente: l'identificatore aiuta ad associare le risposte al processo ping corretto, il numero di sequenza ad abbinare le risposte alle singole sonde. ICMP non ha porte TCP/UDP, ma i messaggi Echo forniscono i propri campi di identificazione.

## Da TTL a traceroute

Il TTL era pensato per prevenire i loop di instradamento; traceroute lo trasforma in strumento diagnostico.

- **TTL**: ogni router decrementa il TTL di un datagramma IP inoltrato, normalmente di uno.
- **Scadenza del TTL**: quando il TTL arriva a zero, il router scarta il datagramma e normalmente invia un messaggio ICMP Time Exceeded (Type 11, Code 0).
- **Identificazione del router**: la risposta ICMP contiene l'indirizzo IP del router che l'ha generata, permettendo al mittente di identificare quell'hop.
- **Meccanismo di traceroute**: invia pacchetti con valori di TTL crescenti, 1, 2, 3, e così via, facendoli scadere presso router successivi.

Traceroute scopre i router provocando deliberatamente la scadenza dei pacchetti lungo il percorso.

### Scoperta del percorso

Traceroute invia sonde verso la stessa destinazione aumentando progressivamente il loro TTL: ogni sonda scade presso un router successivo, che normalmente risponde con ICMP Time Exceeded (11/0). Alla destinazione, nel traceroute UDP, la destinazione risponde normalmente con ICMP Port Unreachable (3/3). Traceroute misura l'RTT verso ogni hop rispondente, tipicamente inviando tre sonde per valore di TTL.

### Errori ICMP nello spazio utente

Su Linux traceroute può usare un normale socket UDP per inviare le sonde e recuperare le informazioni di errore ICMP: si crea un socket UDP (`SOCK_DGRAM` con `IPPROTO_UDP`), si abilita `IP_RECVERR` per raccogliere gli errori di rete, si imposta il TTL desiderato e si invia una sonda UDP, poi si usa `recvmsg(MSG_ERRQUEUE)` per leggere le informazioni d'errore fornite dal kernel.

```c
int fd = socket(AF_INET, SOCK_DGRAM, IPPROTO_UDP);
int on = 1; setsockopt(fd, IPPROTO_IP, IP_RECVERR, &on, sizeof(on));
int ttl = 1; setsockopt(fd, IPPROTO_IP, IP_TTL, &ttl, sizeof(ttl));
sendto(fd, ...); // Send UDP
recvmsg(fd, &msg, MSG_ERRQUEUE); // Read ICMP msg from the err queue
```

- ICMP Type 11, Code 0: TTL scaduto presso un router intermedio.
- ICMP Type 3, Code 3: destinazione raggiunta, porta UDP non raggiungibile.
- L'indirizzo del router si ottiene dalle informazioni d'errore restituite dal kernel.

Quando un errore ICMP raggiunge il mittente, il suo kernel può tradurlo in un errore di socket riportato all'applicazione tramite `errno`.

| ICMPv4 message | Possible Linux errno | Meaning |
|---|---|---|
| Port Unreachable (3/3) | ECONNREFUSED | Destination UDP port closed |
| Host Unreachable (3/1) | EHOSTUNREACH | Host cannot be reached |
| Network Unreachable (3/0) | ENETUNREACH | Network cannot be reached |
| Fragmentation Needed (3/4) | EMSGSIZE | Packet exceeds the path MTU |

Da notare: `sendto()` può avere successo anche se un errore ICMP arriva dopo; gli errori possono anche originarsi localmente, senza alcun messaggio ICMP; e l'assenza di risposta ICMP non implica consegna riuscita. Gli errori di socket possono esporre i problemi di livello di rete alle applicazioni nello spazio utente.

### Leggere un output di traceroute

```bash
$ traceroute italia.it
traceroute to italia.it (151.101.195.10), 30 hops max, 60 byte packets
1 _gateway (100.75.0.1) 1.785 ms 1.726 ms 2.633 ms
3 212.189.220.46 31.333 ms 212.189.220.218 4.657 ms 212.189.220.46 11.247 ms
6 * * *
```

- Ogni riga rappresenta un hop: tre sonde producono tre misurazioni di RTT; i nomi dei router, quando disponibili, danno informazioni aggiuntive.
- Indirizzi IP diversi allo stesso hop possono indicare percorsi multipli o bilanciamento di carico, come all'hop 3.
- Gli RTT non sono necessariamente crescenti: ogni sonda è una misurazione indipendente di andata e ritorno, influenzata da instradamento, elaborazione e accodamento.
- `* * *` significa nessuna risposta entro il timeout: le tre sonde sono andate in timeout, e il router può stare filtrando o limitando le risposte ICMP.

Quando il percorso tace, non si può dire se i pacchetti siano arrivati: un asterisco indica solo assenza di risposta entro il timeout, perché la sonda o la sua risposta ICMP può essere stata filtrata, perduta o limitata. Asterischi in mezzo seguiti da hop che rispondono mostrano che i pacchetti con TTL più alti hanno raggiunto router più avanti: un hop silenzioso non significa necessariamente un percorso rotto. Gli RTT includono il percorso di ritorno, e le risposte ICMP possono viaggiare su una rotta diversa dalle sonde originali; il NAT può complicare l'interpretazione del percorso, nascondendo o cambiando le informazioni di indirizzamento, ma non necessariamente impedisce a traceroute di funzionare. Traceroute rivela i router che rispondono, non necessariamente il percorso completo fino alla destinazione.

### Sonde UDP contro sonde ICMP

Stesso meccanismo TTL, tipi di sonda e condizioni di terminazione diversi.

- **Sonde UDP** (predefinito su Linux): datagrammi UDP inviati a porte con numeri alti; la destinazione risponde normalmente con ICMP Port Unreachable (3/3). Pacchetto `[header IP | header UDP | dati UDP]`, IPv4 = 17 (UDP).
- **Sonde ICMP Echo** (`traceroute -I`, `tracert` su Windows): inviano Echo Request, simili al ping; la destinazione risponde normalmente con ICMP Echo Reply (0/0). Pacchetto `[header IP | ICMP Echo Request]`, IPv4 = 1 (ICMP).
- **Router intermedi**: in entrambi i casi i router dove il TTL scade rispondono normalmente con ICMP Time Exceeded (11/0).

Le politiche di filtraggio differiscono: sonde UDP e sonde ICMP Echo possono essere trattate diversamente dai firewall.

> [!def] Abbinamento delle risposte alle sonde
> Con sonde UDP, gli errori ICMP citano l'header IP originale e almeno i primi 8 byte del payload, incluse le porte UDP sorgente e destinazione: il kernel può usare queste porte per identificare il socket mittente, anche quando la porta sorgente fu assegnata implicitamente, e porte di destinazione diverse aiutano a distinguere le singole sonde. Con sonde ICMP Echo non ci sono porte UDP: l'Identifier distingue le sessioni Echo e il Sequence Number identifica le singole sonde, e questi campi sono copiati nelle Echo Reply e inclusi nel pacchetto citato negli errori ICMP. Le risposte ICMP trasportano informazioni sufficienti ad associarle alle sonde originali.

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

Oltre alla segnalazione di errori e alla diagnostica di rete, ICMP ha altre funzioni.

- **Fragmentation Needed** (Type 3, Code 4): quando un pacchetto supera l'MTU del collegamento in uscita e il bit DF è impostato, il router lo scarta e riporta al mittente l'MTU supportato.
- **Packet Too Big** (Type 2): i router IPv6 non frammentano mai i pacchetti; se un pacchetto supera l'MTU in uscita, il router lo scarta e riporta l'MTU supportato.
- **Source Quench** (Type 4): originariamente pensato per segnalare congestione, oggi deprecato; la congestione è gestita dai protocolli di trasporto, eventualmente assistiti da ECN.
- **Redirect** (Type 5): informa un host su un router di next hop migliore; spesso disabilitato o limitato per motivi di sicurezza.
- **Router Discovery** (Types 9/10): permette agli host IPv4 di scoprire i router; oggi i default gateway sono comunemente configurati tramite DHCP.

Con IPv6, ICMPv6 supporta inoltre Neighbor Discovery e router discovery, e introduce Packet Too Big (Type 2), essenziale per il Path MTU Discovery proprio perché i router IPv6 non frammentano i pacchetti: quando un pacchetto supera l'MTU in uscita, il router lo scarta e informa il mittente dell'MTU supportato.

## Troubleshooting di rete

L'approccio alla risoluzione dei problemi è bottom-up: si parte dal basso, controllando interfaccia di rete, configurazione IP e default gateway prima di indagare sui servizi remoti. Si usa ICMP per la diagnostica: ping verifica la raggiungibilità, traceroute aiuta a identificare i router rispondenti lungo il percorso. I fallimenti vanno interpretati con cura: risposte ICMP mancanti non indicano necessariamente un problema di connettività, perché firewall e politiche di filtraggio possono impedire le risposte.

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

**TCPdump** è un analizzatore di pacchetti da riga di comando usato per catturare e ispezionare il traffico di rete su un'interfaccia. La **cattura** raccoglie i pacchetti di rete in entrata e in uscita; il **filtraggio** seleziona il traffico per protocolli, indirizzi IP e numeri di porta; l'**ispezione** mostra header, timestamp, indirizzi e opzionalmente i contenuti del payload. L'**analisi offline** salva i pacchetti catturati in un file PCAP per analisi successiva con TCPdump o Wireshark. La cattura richiede di solito privilegi di root o opportune capability Linux.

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

I filtri possono selezionare i messaggi ICMP per tipo: `tcpdump -i any icmp` cattura tutti i messaggi ICMPv4, `tcpdump -nn -v icmp` li ispeziona insieme ai campi dell'header IP, `tcpdump 'icmp[0] == 8'` cattura solo Echo Request, `tcpdump 'icmp[0] == 0'` solo Echo Reply, `tcpdump 'icmp[0] == 11'` i messaggi Time Exceeded e `tcpdump 'icmp[0] == 3'` i Destination Unreachable.

## DHCP: assegnazione automatica degli indirizzi

Dentro un blocco di indirizzi, gli IP devono essere assegnati alle singole interfacce in due modi: manualmente, assegnando gli indirizzi uno a uno agli host, o automaticamente, lasciando che la rete assegni da sola un IP libero agli host in arrivo. Il secondo approccio usa il **DHCP** (Dynamic Host Configuration Protocol). Oltre all'indirizzo IP dell'host, il DHCP fornisce le informazioni necessarie a entrare nella rete, come subnet mask, indirizzo del default gateway per uscire dalla rete e indirizzo del server DNS locale. È un meccanismo plug-and-play, tipicamente usato nelle nostre case.

> [!def] DHCP come protocollo client-server
> Un host appena arrivato (client) contatta un server DHCP per ricevere le informazioni di rete; il servizio DHCP può essere fornito da un computer o dal router stesso. Formalmente, DHCP è un protocollo di livello applicazione.

### I quattro passi dell'ingresso in rete

L'aggiunta di un nuovo host è principalmente un processo in 4 passi.

1. **DHCP server discovery**: il nuovo host invia in broadcast un messaggio DHCP discovery (UDP verso la porta di destinazione 67) per trovare il server DHCP, con IP di destinazione `255.255.255.255` (broadcast), IP sorgente `0.0.0.0` (l'IP non è ancora assegnato) e un transaction ID casuale.
2. **DHCP server offer**: poiché possono esserci più server DHCP, un server che riceve la discovery risponde con un messaggio broadcast (sulla porta di destinazione 68) che offre una possibile configurazione di rete, con il campo yiaddr, Your Internet ADDRess; IP di destinazione `255.255.255.255`, IP sorgente quello del server (ad esempio `223.1.2.5`).
3. **DHCP request**: il nuovo cliente seleziona l'offerta accettata ri-ecoando il messaggio di offerta, e trasmette in broadcast la sua selezione per informare gli altri.
4. **DHCP ACK**: messaggio finale che conferma la transazione; il server trasmette l'ack in broadcast, perché l'IP non è ancora assegnato.

Un host appena connesso non ha un indirizzo IP: come può contattare un server DHCP? Con il broadcast iniziale, il client invia la DHCP Discover da `0.0.0.0:68` verso `255.255.255.255:67`. Le risposte Offer e ACK possono essere in broadcast o unicast, a seconda del flag broadcast del client e delle sue capacità; in unicast il server può usare l'indirizzo MAC del client e l'IP offerto.

### DHCP relay agent

Tutto funziona senza intoppi quando il server DHCP e l'host in arrivo sono nella stessa sottorete. Se un server esiste ma in una sottorete diversa, serve un **DHCP relay agent** che inoltri i messaggi DHCP, e un router può fare questo: configurando il router come relay agent, anche gli host delle sottoreti `223.1.1.0/24` e `223.1.3.0/24` possono essere serviti dallo stesso DHCP.

### Lease e rinnovo

Il DHCP assegna gli indirizzi temporaneamente. Il client rinnova normalmente il proprio **lease** prima della scadenza per continuare a usare l'indirizzo assegnato; se il lease scade senza rinnovo, il client deve smettere di usare quell'indirizzo, che può essere riassegnato.

- **Rinnovo del lease**: il client tenta automaticamente il rinnovo a T1, tipicamente il 50% della durata del lease, usando un DHCP Request in unicast; se non riesce, a T2, tipicamente l'87,5%, trasmette in broadcast un DHCP Request per raggiungere qualunque server DHCP disponibile.
- **Cambio di sottorete**: passare a una sottorete IP diversa richiede normalmente un nuovo indirizzo IP e una nuova configurazione di rete.

> [!warning] Impatto sul TCP
> Una connessione TCP stabilita è identificata da indirizzi IP e numeri di porta sorgente e destinazione: cambiare l'indirizzo IP locale rompe normalmente la connessione.

### Ispezionare la configurazione fornita da DHCP

In Linux il comando `ip` mostra la configurazione di rete fornita dal DHCP.

```bash
$ ip addr show wlp9s0
2: wlp9s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 state UP
    inet 100.103.0.64/16 brd 100.103.255.255 scope global dynamic wlp9s0
       valid_lft 84532sec preferred_lft 84532sec
$ ip route
default via 100.103.0.1 dev wlp9s0 proto dhcp metric 600
100.103.0.0/16 dev wlp9s0 proto kernel scope link src 100.103.0.64
```

- `ip addr show wlp9s0` mostra la configurazione dell'interfaccia Wi-Fi, incluso indirizzo MAC, indirizzo IPv4 `100.103.0.64/16` e indirizzo di broadcast.
- `dynamic` e `valid_lft` indicano che l'indirizzo è configurato dinamicamente e mostrano il tempo di validità rimasto; `preferred_lft` è il tempo di preferenza per nuove connessioni.
- `ip route` mostra le voci principali della tabella di instradamento, incluso il default gateway `100.103.0.1` con preferenza 600, e la rete direttamente connessa `100.103.0.0/16`.
- `proto dhcp` indica che la rotta predefinita è stata installata dalla configurazione DHCP; `kernel` indica che è stata installata dal kernel.

Su Windows il comando `ipconfig /all` mostra le stesse informazioni: `DHCP Enabled: Yes` indica che l'interfaccia ottiene automaticamente le impostazioni IPv4; `IPv4 Address` e `Subnet Mask` identificano l'host e la sua sottorete locale; `Default Gateway` è il router per raggiungere le reti esterne; `DHCP Server` e `DNS Server` mostrano chi fornisce i due servizi, ad esempio lo stesso router di casa; `Lease Obtained` e `Lease Expires` indicano quando il lease attuale è stato ottenuto e quando scade, e il client normalmente lo rinnova prima della scadenza.

## NAT: Network Address Translation

Su Internet ci sono miliardi di dispositivi che dovrebbero avere indirizzi IP univoci per essere raggiungibili da chiunque, ma è davvero necessario che tutti i dispositivi siano visibili a tutti? Far raggiungere dall'esterno tutti i dispositivi di una rete locale presenta problemi chiari: gli indirizzi IP sono finiti; per dispositivi collegati solo localmente è spesso irragionevole, o indesiderabile, esporli tutti su Internet; e gli amministratori locali dovrebbero conoscere perfettamente la struttura del blocco IP per assegnare gli indirizzi liberi, cosa spesso non nelle loro mani, come nelle reti domestiche.

> [!def] NAT
> Il Network Address Translation è un servizio che permette di rimappare gli indirizzi IP dei pacchetti all'interno di una rete in indirizzi diversi (network masquerading). NAT usa una tabella di traduzione per mappare indirizzi IP e porte privati verso un indirizzo IP esterno e numeri di porta; la funzione è tipicamente implementata nei router.

La rete mascherata si chiama anche **rete privata** o realm con indirizzi privati: gli indirizzi IP privati sono validi solo all'interno della rete privata.

### Spazio di indirizzi privato IPv4

La RFC 1918 riserva tre blocchi di indirizzi per le reti private.

| Block | Address range |
|---|---|
| 10.0.0.0/8 | 10.0.0.0 – 10.255.255.255 |
| 172.16.0.0/12 | 172.16.0.0 – 172.31.255.255 |
| 192.168.0.0/16 | 192.168.0.0 – 192.168.255.255 |

- Gli indirizzi sono **riutilizzabili**: reti private diverse possono usare gli stessi indirizzi indipendentemente.
- Non sono **instradabili pubblicamente**: gli indirizzi privati non vengono instradati attraverso l'Internet pubblica.
- Il **NAT** permette agli host con indirizzi privati di comunicare con host dell'Internet pubblica tramite la traduzione degli indirizzi.
- Caso speciale: `127.0.0.0/8` è riservato al loopback, non alle reti private.

### Funzionamento della traduzione

Nell'esempio di un router con NAT che collega una rete a Internet, le quattro interfacce della rete locale hanno tutti la stessa sottorete `10.0.0.0/24`, e il router si comporta come un passatore di messaggi che riscrive gli IP secondo la tabella di traduzione.

- I pacchetti **in uscita** hanno gli indirizzi IP e le porte sorgente riscritti con il singolo IP del lato WAN (ad esempio `138.76.29.7`) e una porta nuova (ad esempio `5001`).
- I pacchetti **in ingresso** hanno gli indirizzi IP e le porte di destinazione riscritti con l'indirizzo IP specifico dell'host sul lato LAN (ad esempio `10.0.0.1`) e la porta iniziale (ad esempio `3345`).

| NAT translation table | |
|---|---|
| WAN side | LAN side |
| 138.76.29.7, 5001... | 10.0.0.1, 3345... |

Il router NAT può preservare la porta sorgente originale o assegnarne una diversa per evitare conflitti quando più host usano la stessa porta. Poiché la porta è di 16 bit, i NAT possono gestire oltre 60.000 connessioni simultanee.

### Basic NAT e NAPT

Il **Basic NAT** traduce gli indirizzi IP e richiede un indirizzo IP esterno diverso per ogni host interno mappato simultaneamente. Il **NAPT** (Network Address and Port Translation) traduce sia gli indirizzi IP sia le porte TCP/UDP, permettendo a più host di condividere un unico indirizzo esterno. In pratica i router domestici usano NAPT, comunemente chiamato semplicemente NAT.

### NAT appartenente a quale livello?

NAT è implementato nei router, ma modifica sia gli indirizzi IP sia le porte del livello di trasporto.

- NAT non è un protocollo di livello applicazione: è una funzione di elaborazione dei pacchetti, tipicamente implementata nei router o nei firewall.
- Il NAT tradizionale opera a livello 3 (Rete): traduce gli indirizzi IP.
- Il NAPT opera anche su informazioni di livello 4 (Trasporto): traduce i numeri di porta TCP/UDP per distinguere le diverse comunicazioni.
- Implicazioni di stratificazione: a differenza di un tradizionale router IP, un router NAPT deve ispezionare e modificare gli header del livello di trasporto.

NAT è una funzione di livello di rete che, nella forma NAPT, attraversa i confini di livello per accedere alle informazioni del livello di trasporto.

> [!info] Come più host condividono un solo indirizzo esterno
> La tabella di traduzione mappa gli indirizzi IP e le porte interni verso un indirizzo IP esterno e numeri di porta. L'elaborazione attraversa i livelli: vengono esaminati gli header TCP/UDP, non solo l'header IP. I pacchetti vengono modificati: si traducono indirizzi IP e, quando serve, porte, aggiornando i checksum interessati. Altri protocolli richiedono trattamento speciale: ICMP Echo usa un Identifier al posto delle porte. NAPT va oltre il comune inoltro IP ispezionando e modificando informazioni sopra il livello di rete.

### Carrier-Grade NAT

Cosa succede se l'indirizzo assegnato a un host o a un router non è né privato (RFC 1918) né pubblicamente instradabile?

- Lo **Shared Address Space** (`100.64.0.0/10`) è riservato all'uso nelle reti dei fornitori di servizio, in particolare per i deploy CGNAT.
- Il **Carrier-Grade NAT** è la traduzione di indirizzi e porte fatta dall'ISP, che permette a più clienti di condividere indirizzi IPv4 pubblici.
- **Double NAT**: un router domestico può eseguire una traduzione, seguita da un'altra presso l'ISP.
- **Connettività in ingresso limitata**: il port forwarding sul solo router di casa è in genere insufficiente quando anche l'ISP fa NAT.

Il CGNAT preserva gli indirizzi IPv4 pubblici condividendoli tra più clienti.

> [!warning] Il costo del NAPT
> I numeri di porta servono normalmente a identificare gli endpoint di trasporto, ma NAPT li usa anche per distinguere le comunicazioni di host diversi; i router devono ispezionare e modificare gli header TCP/UDP, non solo gli header IP. L'operazione è stateful: i router devono mantenere le tabelle di traduzione, e perdere questo stato può rompere le connessioni attive. Gli host dietro NAPT non sono direttamente raggiungibili da Internet senza apposite mappature. Il NAPT preserva gli indirizzi IPv4 pubblici, ma introduce complessità e compromette il principio end-to-end.

### Esempio di configurazione di una LAN

Nell'esempio si vuole creare una nuova sottorete locale (LAN) dentro una rete preesistente (WAN). L'amministratore della WAN fornisce l'IP della WAN `150.100.0.0/16`, l'indirizzo del gateway verso l'esterno `150.100.50.1` e un IP libero per la nostra rete `150.100.50.10`; si usa un router con NAT e si decide che l'IP della nuova LAN sarà `192.168.1.0/24`, riservato alle reti locali.

- **Lato WAN del router**: si specificano l'indirizzo IP del router nella WAN (`150.100.50.10`), la subnet della WAN (mask `255.255.0.0`), il gateway (`150.100.50.1`) e uno o più DNS (ad esempio `8.8.8.8` e, opzionale, `4.4.4.4`); se la WAN ha un servizio DHCP si può anche specificare un IP dinamico.
- **Lato LAN del router**: si assegna un IP all'interfaccia LAN, tipicamente `.1` della rete, cioè `192.168.1.1/24`; se il router fornisce anche il servizio DHCP si specificano l'address pool per gli host DHCP (ad esempio da `192.168.1.100` a `192.168.1.250`), il lease time, cioè il timeout dell'assegnazione dopo il quale l'IP può essere riutilizzato, e il gateway e il DNS da comunicare agli host.
- **Configurazione degli host**: in modalità Automatic (DHCP) l'host ottiene un IP dal pool, tra `192.168.1.100` e `192.168.1.250`; in modalità manuale si specificano indirizzo IP statico dell'host, subnet mask, gateway e DNS.
- Gli host connessi inviano i loro pacchetti al router locale, ignari della WAN esterna, e il router locale è configurato per inoltrarli verso il router della WAN e possibilmente verso Internet. Nella LAN si possono connettere nuovi host con IP manuale, fuori dal pool DHCP, o automatico, dentro il pool.

## IPv6

Nei primi anni 1990 l'**IETF** (Internet Engineering Task Force), ONG fondata nel 1986, iniziò uno sforzo per sviluppare un successore di IPv4 per fronteggiare la carenza di indirizzi a 32 bit. IPv6 fu progettato per garantire più indirizzi, ma fu anche l'occasione per aggiornare altri aspetti di IPv4 sulla base dell'esperienza operativa accumulata. Non è certo quando esattamente gli indirizzi IPv4 disponibili finiranno (si è ipotizzato il 2008 o il 2018, ma ne restano ancora); il 3 febbraio 2011 IANA esaurì il suo pool centrale di indirizzi IPv4 non allocati, distribuendo gli ultimi cinque blocchi /8 ai Regional Internet Registries. Quanto a IPv5: fu proposto nel 1979, basato sullo sperimentale Internet Stream Protocol (ST), e fu abbandonato principalmente per la carenza di indirizzi, essendo ancora basato su indirizzi a 32 bit.

### Vantaggi di IPv6

- **Capacità di indirizzamento espansa**: da 32 a 128 bit, circa 3.4028237e+38 indirizzi, garantendo che il mondo non esaurirà gli IP, tanto che ogni granello di sabbia del pianeta può essere indirizzabile via IP.
- **Header a lunghezza fissa di 40 byte**: alcuni campi di IPv4 sono stati eliminati o resi opzionali.
- **Flow labeling**: i pacchetti di alcune applicazioni, ad esempio streaming audio/video, possono essere raggruppati in un flusso unico con identificazione specifica; il ruolo e l'uso precisi dei flow sono ancora in discussione.
- **Anycast**: un tipo di indirizzo del tutto nuovo, che significa consegnare il pacchetto a uno qualsiasi di un gruppo: lo specchio più vicino, il resolver più vicino.

### Notazione degli indirizzi IPv6

Un indirizzo IPv6 ha otto gruppi di quattro cifre esadecimali separati da due punti: in decimale puntato, sedici byte sarebbero illeggibili. Ad esempio `8000:0000:0000:0000:0123:4567:89AB:CDEF` si scrive `8000::123:4567:89AB:CDEF`.

- Gli **zeri iniziali** dentro un gruppo possono essere omessi, quindi `0123` diventa `123`.
- Una **sequenza di gruppi di zeri** può essere sostituita da `::`, ma solo una volta per indirizzo: due volte renderebbero ambigua la lunghezza.
- Un indirizzo IPv4 può essere scritto dopo una coppia di due punti, come in `::ffff:192.31.20.46`.

La riga `fe80::` vista nella configurazione di rete è uno di questi indirizzi: quella macchina ha avuto un indirizzo IPv6 fin dall'inizio.

### Il datagramma IPv6

I campi del datagramma IPv6 sono i seguenti.

- **Version** (4 bit): identifica il numero di versione IP; IPv6 porta ovviamente il valore 6.
- **Traffic class** (8 bit): come il campo TOS di IPv4, può dare priorità ai datagrammi, ad esempio voice-over-IP rispetto a SMTP.
- **Flow label** (20 bit): identifica un flusso di datagrammi.
- **Payload length** (16 bit): il numero di byte del payload, header di 40 byte escluso.
- **Next header** (8 bit): identifica il protocollo di livello superiore a cui consegnare il contenuto del datagramma, ad esempio TCP o UDP; simile al campo protocol dell'header IPv4.
- **Hop limit** (8 bit): specifica il time-to-live come il campo TTL di IPv4, decrementato a ogni inoltro.
- **Source** e **destination address** (128+128 bit): gli indirizzi IPv6 a 128 bit.
- **Data** (dimensione variabile): la porzione di payload del datagramma.

Cosa resta simile ad IPv4: l'**Hop limit** sostituisce il TTL, che era specificato in secondi ma usato da tutti come contatore di hop, e il nuovo nome è più appropriato. Il **Next header** fa due lavori: nomina il protocollo di trasporto oppure punta al primo di una catena di header opzionali, unendo Upper-layer protocol e Options. Il **Payload length** conta ciò che segue l'header, non l'intero datagramma come in IPv4, quindi un payload può ora arrivare a 65.535 byte interi.

### Cosa manca rispetto a IPv4

- **Campi di frammentazione**: IPv6 non permette frammentazione e riassemblaggio sui router intermedi, ma solo sugli host; se un datagramma ricevuto da un router è troppo grande per essere inoltrato, il router lo scarta semplicemente e invia un messaggio di errore Packet Too Big al mittente, che può quindi reinviare i dati con un datagramma IP più piccolo.
- **Header checksum**: richiede tempo sui router ed è ridondante, perché i protocolli di livello di collegamento tipicamente eseguono il checksum sull'intero pacchetto.
- **Options**: non fanno più parte dell'header IP standard; alcune opzioni possono essere specificate nel campo next header, insieme agli identificatori TCP/UDP.

### Da IPv4 a IPv6: la transizione

Il problema grande di IPv6 è che non è retrocompatibile: i sistemi capaci di IPv4 non sanno gestire datagrammi IPv6.

- **Flag day**: in data prestabilita tutte le macchine di Internet sarebbero state spente e aggiornate da IPv4 a IPv6; un approccio simile fu usato quando fu introdotto TCP, ma fu un caos anche per la piccola rete di allora, e un flag day che coinvolga miliardi di dispositivi è ancora più impensabile oggi.
- **Dual Stack** (coesistenza): host e router supportano sia IPv4 sia IPv6, selezionando il protocollo appropriato per ogni destinazione.
- **Tunneling**: i datagrammi IPv6 possono essere incapsulati dentro datagrammi IPv4 per attraversare reti solo IPv4, con una transizione graduale in cui IPv4 e IPv6 coesistono mentre il deploy di IPv6 si espande.

> [!def] Il tunnel come incapsulamento
> Due router IPv6 con solo IPv4 in mezzo: l'intero datagramma IPv6 diventa il payload di un datagramma IPv4 indirizzato alla fine del tunnel. Nei tunnel configurati i router B ed E sono gli endpoint: B seleziona il tunnel tramite la sua tabella di inoltro IPv6, incapsula il datagramma IPv6 in un datagramma IPv4 con destinazione E e Protocol = 41. I router intermedi C e D inoltrano il pacchetto usando l'indirizzo di destinazione IPv4 esterno, senza elaborare il datagramma IPv6. E riceve il pacchetto IPv4 indirizzato a sé, riconosce Protocol 41, rimuove l'header esterno e inoltra il datagramma IPv6 originale verso F.

La transizione è lenta: circa il 30% degli utenti che accedevano a Google usava IPv6 alla fine del 2020, quasi il 50% nel 2026 (`https://www.google.com/intl/en/ipv6/statistics.html`). I grandi operatori mobili sono stati i principali motori del deploy di IPv6, riducendo la dipendenza dai pochi indirizzi IPv4 pubblici. La migrazione richiede coordinamento tra host, router, reti e fornitori di servizio, mentre i protocolli applicativi possono spesso evolvere con cambi limitati agli endpoint che comunicano: il deploy di IPv6 non è solo un aggiornamento tecnico, ma una transizione graduale a scala di Internet.

## Riepilogo

- Il DHCP assegna dinamicamente indirizzi IPv4 e configurazione di rete (subnet mask, default gateway, server DNS) tramite lo scambio Discover, Offer, Request, ACK.
- I broadcast DHCP sono locali a una sottorete; i relay agent permettono a server centralizzati di servire più sottoreti, e gli indirizzi sono concessi in lease e rinnovati periodicamente.
- Il NAPT, comunemente chiamato NAT, permette a più host privati di condividere un indirizzo IPv4 esterno traducendo indirizzi IP e porte.
- Il NAT richiede stato di traduzione, complica le connessioni in ingresso e ha contribuito a prolungare la vita di IPv4.
- IPv6 fornisce indirizzi a 128 bit, un header base fisso di 40 byte, header di estensione, nessun checksum dell'header e nessuna frammentazione da parte dei router; la migrazione da IPv4 è graduale.
- L'ICMP è il protocollo di controllo di livello di rete: messaggi incapsulati in IP senza porte di trasporto, errori che identificano la loro causa, ping e traceroute come strumenti diagnostici, con feedback non garantito perché i messaggi possono essere soppressi, filtrati o perduti.