# Il Livello di Rete: ICMP, Diagnostica, DHCP, NAT e IPv6 (Lezioni 22 e 23)

Questa seconda parte analizza i protocolli di controllo e configurazione che affiancano IPv4 (ICMP, DHCP, NAT), gli strumenti diagnostici di rete e l'evoluzione verso **IPv6**.

---

## 1. Internet Control Message Protocol (ICMP)

IP è un protocollo *best-effort* e non offre garanzie di consegna. L'**ICMP** fornisce un meccanismo di feedback per segnalare errori di instradamento ed eseguire diagnostica di rete.

### Incapsulamento e Struttura
*   **Incapsulamento:** Nonostante sia un protocollo del livello di rete, i messaggi ICMP vengono incapsulati come payload all'interno di normali datagrammi IPv4, identificati dal campo `Protocol = 1`. Non utilizza porte di trasporto.
*   **Intestazione ICMP:** Inizia sempre con tre campi: **Type** (8 bit), **Code** (8 bit) e **Checksum** (16 bit), seguiti da 4 byte specifici per il tipo di messaggio.
*   **Identificazione del pacchetto fallito:** Quando un messaggio ICMP segnala un errore, include al suo interno **l'header IPv4 originale e i primi 8 byte del payload** del datagramma che ha causato il problema. Per TCP e UDP, quei primi 8 byte contengono le porte sorgente e destinazione, consentendo al sistema operativo del mittente di associare l'errore al socket/processo corretto.

### Principali Messaggi ICMPv4
| Type | Code | Descrizione | Utilizzo principale |
| :--- | :--- | :--- | :--- |
| **0** | **0** | Echo Reply | Risposta di `ping` |
| **3** | **0 / 1 / 2 / 3** | Destination Unreachable (Net / Host / Proto / Port) | Errore di consegna (`3/3` usato da `traceroute`) |
| **3** | **4** | Fragmentation Needed (DF bit set) | Path MTU Discovery |
| **4** | **0** | Source Quench | Controllo congestione (deprecato, sostituito da ECN) |
| **5** | **0** | Redirect | Segnala un gateway migliore (spesso disabilitato per sicurezza) |
| **8** | **0** | Echo Request | Richiesta di `ping` |
| **11** | **0** | Time Exceeded (TTL expired) | Scadenza TTL (`traceroute` e prevenzione loop) |

### Regole sul Silenzio ICMP ("No ICMP error $\neq$ consegna riuscita")
Non tutti i pacchetti persi generano un errore ICMP. Gli errori ICMP **non devono mai** essere generati:
1.  In risposta a un altro messaggio di errore ICMP (per evitare tempeste/loop infiniti).
2.  Per pacchetti indirizzati a indirizzi broadcast o multicast.
3.  Per frammenti IPv4 successivi al primo (solo il frammento con `Offset = 0` può generare errori).
Inoltre, router e firewall possono applicare *rate-limiting* o bloccare il traffico ICMP per motivi di sicurezza.

---

## 2. Diagnostica di Rete: Ping, Traceroute e Analisi

### Come funziona `ping`
`ping` verifica la **raggiungibilità a livello IP** e misura il **Round-Trip Time (RTT)** inviando messaggi *Echo Request (8/0)* e attendendo *Echo Reply (0/0)*.
*   **Nessun livello di trasporto:** `ping` costruisce direttamente il pacchetto ICMP senza usare TCP o UDP. Su Linux può usare un raw socket (`SOCK_RAW`, che richiede privilegi di root o la capability `CAP_NET_RAW`) oppure un ping socket (`SOCK_DGRAM` con `IPPROTO_ICMP`, gestito dal kernel anche per utenti non privilegiati).
*   **Demultiplexing senza porte:** Per distinguere più sessioni `ping` simultanee, l'intestazione Echo utilizza un **Identifier (16 bit)** (equivalente a una porta) e un **Sequence Number (16 bit)** per abbinare ogni risposta alla relativa richiesta.
*   **Significato del risultato:** Un `ping` riuscito conferma solo che lo stack di rete dell'host remoto risponde, ma **non garantisce che i servizi applicativi (es. un web server) siano attivi**. L'RTT misurato comprende i ritardi di elaborazione, accodamento, trasmissione e propagazione di andata e ritorno; la deviazione media (`mdev`) evidenzia eventuali congestioni (variazioni del *queuing delay*).

### Come funziona `traceroute`
`traceroute` sfrutta il campo **TTL** per scoprire il percorso dei router verso una destinazione:
1.  Invia sonde (tipicamente 3 per ogni passo) impostando `TTL = 1`, poi `TTL = 2`, `TTL = 3`, ecc.
2.  Ogni router lungo il percorso decrementa il TTL; quando arriva a `0`, scarta il pacchetto e risponde con **ICMP Time Exceeded (11/0)**, rivelando il proprio indirizzo IP.
3.  **Condizione di terminazione:**
    *   *Sonde UDP (default su Linux):* Inviano datagrammi UDP verso porte alte (presumibilmente chiuse). Quando il pacchetto raggiunge l'host finale, questo risponde con **ICMP Port Unreachable (3/3)**, segnalando la fine del tracciamento. (In spazio utente su Linux si usa `setsockopt` con `IP_RECVERR` e `recvmsg` con `MSG_ERRQUEUE` per leggere gli errori ICMP dal kernel).
    *   *Sonde ICMP (`traceroute -I`, `tracert` su Windows):* Inviano *Echo Request*; la destinazione risponde con *Echo Reply (0/0)*.
*   **Interpretazione dell'output:** Una riga con `* * *` indica il timeout delle 3 sonde (il router filtra ICMP, ma se gli hop successivi rispondono, il percorso non è interrotto). L'opzione `-n` disabilita la risoluzione DNS inversa (PTR), velocizzando l'esecuzione.

### Troubleshooting Bottom-Up e `tcpdump`
Per diagnosticare problemi di rete si procede dal basso verso l'alto:
1.  **Interfaccia attiva?** `ip link`
2.  **Indirizzo IP e Gateway configurati?** `ip addr`, `ip route`
3.  **Gateway raggiungibile?** `ping <IP_gateway>`
4.  **Rete esterna raggiungibile e dove si ferma il traffico?** `ping 8.8.8.8`, `traceroute -n 8.8.8.8`
5.  **Risoluzione DNS funzionante?** `dig <dominio>`
6.  **Porte e servizi attivi?** `ss -tn` (in locale), `nmap` / `nc` (da remoto)
7.  **Ispezione pacchetti a basso livello:** `tcpdump` cattura e filtra il traffico direttamente dall'interfaccia (es. `tcpdump -nn -i any 'icmp[0] == 8'` per catturare solo le *Echo Request*).

---

## 3. Dynamic Host Configuration Protocol (DHCP)

Il **DHCP** è un protocollo *client-server* (formalmente a livello applicazione, trasportato su **UDP porte 67 server / 68 client**) che automatizza l'assegnazione temporanea degli indirizzi IPv4 e dei parametri di rete (subnet mask, default gateway, server DNS).

### Scambio DORA (4 Fasi)
Quando un host si connette senza indirizzo IP, esegue quattro passaggi:
1.  **DHCP Discover:** Il client invia in broadcast (`Src: 0.0.0.0:68`, `Dst: 255.255.255.255:67`) una richiesta contenente un *Transaction ID* casuale per individuare eventuali server DHCP.
2.  **DHCP Offer:** I server disponibili rispondono proponendo un indirizzo IP (campo `yiaddr`) e una durata di affitto (*lease time*).
3.  **DHCP Request:** Il client sceglie una delle offerte ricevute e la trasmette in broadcast per confermare la scelta al server selezionato e informare gli altri.
4.  **DHCP ACK:** Il server conferma definitivamente l'assegnazione dell'indirizzo.

### DHCP Relay e Gestione del Lease
*   **DHCP Relay Agent:** Poiché i pacchetti broadcast non attraversano i router, per servire più sottoreti con un unico server DHCP centralizzato si configura il router affinché agisca da **Relay Agent**, inoltrando le richieste broadcast in unicast verso il server DHCP.
*   **Rinnovo del Lease:** Gli indirizzi sono assegnati a tempo determinato. Al **50% del tempo di lease ($T_1$)** il client contatta in unicast il server per rinnovarlo; se non riceve risposta, all'**87,5% ($T_2$)** invia una richiesta broadcast a qualsiasi server disponibile.
*   **Mobilità e TCP:** Se un dispositivo cambia sottorete ottenendo un nuovo IP, **le connessioni TCP attive si interrompono**, poiché un socket TCP è identificato univocamente dalla quadrupla `(IP sorgente, Porta sorgente, IP destinazione, Porta destinazione)`.

---

## 4. Network Address Translation (NAT / NAPT)

Per ovviare alla scarsità di indirizzi IPv4 pubblici ed evitare di esporre direttamente tutti i dispositivi locali su Internet, la **RFC 1918** riserva tre blocchi di **indirizzi IPv4 privati** (riutilizzabili in ogni rete locale, ma non instradabili sull'Internet pubblica):
*   `10.0.0.0/8` (`10.0.0.0` – `10.255.255.255`)
*   `172.16.0.0/12` (`172.16.0.0` – `172.31.255.255`)
*   `192.168.0.0/16` (`192.168.0.0` – `192.168.255.255`)

*(Nota: `127.0.0.0/8` è riservato al loopback, mentre `100.64.0.0/10` è lo Shared Address Space usato dagli ISP per il **Carrier-Grade NAT / CGNAT**, che introduce un doppio livello di NAT).*

### Funzionamento di NAPT (Network Address and Port Translation)
Nei router domestici e aziendali si utilizza il **NAPT** (comunemente chiamato NAT), che consente a migliaia di host privati di condividere **un unico indirizzo IPv4 pubblico**:
1.  **Traffico in uscita:** Quando un host interno (es. `10.0.0.1:3345`) invia un pacchetto verso Internet, il router NAT riscrive l'IP sorgente con il proprio IP pubblico WAN (es. `138.76.29.7`) e assegna una nuova porta sorgente univoca (es. `5001`), salvando la corrispondenza nella **NAT Translation Table** e ricalcolando i checksum IP e TCP/UDP.
2.  **Traffico in entrata:** Quando arriva la risposta destinata a `138.76.29.7:5001`, il router consulta la tabella e riscrive l'indirizzo di destinazione con `10.0.0.1:3345`, inoltrandolo all'host interno.

### Implicazioni Architetturali
*   **Violazione della stratificazione:** Pur essendo una funzione del livello di rete, il NAPT ispeziona e modifica intestazioni del livello di trasporto (porte TCP/UDP o Identifier ICMP).
*   **Violazione del principio End-to-End:** Il router deve mantenere uno stato (la tabella di traduzione) e gli host dietro NAT non sono raggiungibili direttamente dall'esterno senza configurare regole statiche (*Port Forwarding*).

---

## 5. Il Protocollo IPv6

Sviluppato dall'IETF negli anni '90 per risolvere l'esaurimento degli indirizzi IPv4 (il pool centrale IANA si è esaurito nel febbraio 2011), **IPv6** introduce miglioramenti strutturali significativi.

### Indirizzamento e Notazione
*   **Spazio di indirizzamento:** Passa da 32 a **128 bit** ($2^{128} \approx 3,4 \times 10^{38}$ indirizzi).
*   **Notazione esadecimale:** Scritto in 8 gruppi da 4 cifre esadecimali separati da due punti (es. `8000:0000:0000:0000:0123:4567:89AB:CDEF`).
*   **Regole di abbreviazione:** Gli zeri iniziali in ogni gruppo possono essere omessi (`0123` $\rightarrow$ `123`), e una singola sequenza contigua di gruppi di soli zeri può essere compressa con `::` **una sola volta per indirizzo** (es. `8000::123:4567:89AB:CDEF`). Gli indirizzi link-local iniziano con `fe80::`.
*   **Anycast:** Oltre a Unicast e Multicast (il Broadcast è stato abolito), IPv6 introduce gli indirizzi *Anycast*, che consegnano il pacchetto al nodo topologicamente più vicino tra un gruppo di interfacce che condividono lo stesso indirizzo.

### Header IPv6 (Fisso a 40 Byte)
L'intestazione IPv6 è stata semplificata per velocizzare l'elaborazione hardware nei router:
*   **Campi mantenuti/rinominati:** *Version* (`6`), *Traffic Class* (equivalente a TOS), *Payload Length* (16 bit, conta solo i dati escluso l'header fisso da 40 byte), *Next Header* (indica il protocollo superiore o il primo header di estensione) e *Hop Limit* (equivalente al TTL).
*   **Nuovi campi:** *Flow Label* (20 bit) per identificare flussi di pacchetti appartenenti alla stessa sessione (es. streaming).
*   **Campi rimossi rispetto a IPv4:**
    1.  **Header Checksum:** Rimosso perché ridondante rispetto ai controlli del livello link (CRC) e trasporto, evitando ai router di ricalcolarlo ad ogni hop.
    2.  **Campi di Frammentazione:** **I router IPv6 non frammentano mai i pacchetti**. Se un datagramma supera l'MTU del link di uscita, il router lo scarta e invia un messaggio **ICMPv6 Packet Too Big (Type 2)** al mittente, rendendo il *Path MTU Discovery* obbligatorio.
    3.  **Opzioni nell'header base:** Spostate in eventuali *Extension Headers* concatenati tramite il campo *Next Header*.

### Transizione da IPv4 a IPv6
Poiché IPv6 non è retrocompatibile con IPv4 ed è impensabile spegnere l'intera rete mondiale per un aggiornamento simultaneo (*flag day*), la migrazione avviene gradualmente tramite due tecniche principali:
1.  **Dual Stack:** Nodi e router implementano entrambi gli stack protocollari (IPv4 e IPv6) e scelgono quale usare in base al tipo di indirizzo di destinazione.
2.  **Tunneling:** Per attraversare reti intermedie che supportano solo IPv4, un router di confine incapsula l'intero datagramma IPv6 come payload dentro un datagramma IPv4 (identificato da `Protocol = 41`). All'uscita del tunnel, il router destinatario decapsula il pacchetto e prosegue l'inoltro nativo in IPv6.