# Lezione 20 Rete: gestione degli indirizzi IP

## Livello di rete e indirizzamento

Il compito principale del livello di rete è la consegna host-to-host: incapsula i segmenti in datagrammi e li decapsula, identifica gli host mediante indirizzi e inoltra i messaggi verso l'host desiderato. Dentro la rete i router inoltrano i datagrammi ai nodi adiacenti fino alla destinazione, e dispongono di più porte di ingresso/uscita, di un modulo di commutazione che connette le porte e di un processore di controllo che crea le tabelle di inoltro.

Il protocollo di livello di rete di Internet è l'**Internet Protocol (IP)**, presente in due versioni: **IPv4**, la più usata, e **IPv6**, la più recente proposta per sostituirlo. La funzionalità più importante di IP è identificare gli host sulla rete, e l'indirizzamento IP è il processo di assegnazione degli indirizzi ai dispositivi, reso complesso dalle miliardi di host da indirizzare.

### Formato dell'indirizzo IPv4

Un indirizzo IPv4 si scrive in **notazione dotted-decimal**: ogni byte è espresso in decimale e separato dagli altri da un punto. Ogni dispositivo dell'Internet globale deve avere un indirizzo IP globalmente univoco; poiché un indirizzo è lungo 32 bit (4 byte), gli indirizzi possibili sono $2^{32}$, circa 4 miliardi.

| | Dotted-decimal | Binary |
|---|---|---|
| IP address | 193.32.216.9 | 11000001 00100000 11011000 00001001 |

Host e dispositivi di rete sono connessi mediante collegamenti, cablati o wireless: un host ha tipicamente un solo collegamento, un router può averne molti. Il confine tra host e collegamento fisico si chiama **interfaccia**; poiché IP richiede che ogni interfaccia capace di inviare e ricevere datagrammi abbia un proprio indirizzo, l'indirizzo IP è associato tecnicamente all'interfaccia, non all'host o al router che la contiene.

### Subnetting

Assegnare indirizzi a caso alle interfacce sarebbe imprudente: gli IP non darebbero indicazioni sulla posizione degli host e costringerebbero i router a tabelle di inoltro enormi. L'indirizzamento di rete ricorda quello telefonico: le reti sono divise gerarchicamente in **sottoreti** (subnet) con prefissi diversi.

> [!def] Suddivisione dell'indirizzo IP
> La prima porzione, a sinistra, identifica la sottorete a cui il nodo è connesso; la seconda porzione, a destra, identifica la singola interfaccia. Il numero di bit di ciascuna porzione non è fisso.

### Subnet mask

Per distinguere la parte di sottorete dalla parte di interfaccia, ogni indirizzo IP è associato a una **subnet mask**, che specifica quali bit dell'indirizzo appartengono alla parte di sottorete. Una notazione comune alternativa è quella barra: `193.32.216.0/24` indica l'IP della sottorete in cui i 24 bit più a sinistra sono dedicati alla sottorete.

| | Dotted-decimal | Binary |
|---|---|---|
| IP address | 193.32.216.9 | 11000001 00100000 11011000 00001001 |
| Subnet Mask | 255.255.255.0 | 11111111 11111111 11111111 00000000 |

Il prefisso identifica anche un intervallo di indirizzi, dal minimo al massimo: con prefisso /24 si va da `193.32.216.0` a `193.32.216.255`, per un blocco di $2^8 = 256$ indirizzi. In generale $32 - x$ bit liberi danno $2^{32-x}$ indirizzi, 256 per un /24, 512 per un /23, 65536 per un /16: ogni blocco è una potenza di due, e la notazione nomina il blocco con il suo indirizzo più basso più la lunghezza del prefisso, fissandone così entrambi gli estremi.

Poiché la mask identifica un prefisso, tutti gli 1 devono essere quelli più a sinistra e contigui.

| Dotted-decimal | Binary | |
|---|---|---|
| 255.255.255.0 | 11111111 11111111 11111111 00000000 | SUBNET MASK (/24) |
| 255.255.128.0 | 11111111 11111111 10000000 00000000 | SUBNET MASK (/17) |
| 255.224.0.0 | 11111111 11100000 00000000 00000000 | SUBNET MASK (/11) |
| 255.255.10.0 | 11111111 11111111 00001010 00000000 | NOT A SUBNET MASK |
| 63.255.255.0 | 00111111 11111111 11111111 00000000 | NOT A SUBNET MASK |

### Appartenenza a una sottorete

Due host stanno nella stessa sottorete se i loro prefissi di sottorete sono uguali.

| IP 1 | Subnet Mask 1 | IP 2 | |
|---|---|---|---|
| 231.23.11.117 | 255.255.255.0 | 231.23.11.9 | SAME SUBNET |
| 10.54.32.1 | 255.255.128.0 | 10.54.60.203 | SAME SUBNET |
| 110.32.100.10 | 255.224.0.0 | 110.64.100.11 | DIFFERENT SUBNETS |
| 121.50.79.4 | 255.0.0.0 | 121.10.36.240 | SAME SUBNET |
| 121.50.79.4 | 255.0.0.0 | 120.50.79.5 | DIFFERENT SUBNETS |

Due interfacce condividono una sottorete quando i loro indirizzi coincidono sui bit coperti dalla mask: le cifre decimali non sono di alcuna guida. Nel terzo esempio 32 e 64 differiscono già nei tre bit coperti dalla mask /11: `224` = `11100000`, `32` = `00100000`, `64` = `01000000`. Host su sottoreti diverse comunicano comunque attraverso un router, che è anche il punto in cui un amministratore può filtrare o bloccare.

### Router e gateway

Un router interconnette reti IP diverse mediante più interfacce IP: porte fisiche e interfacce IP logiche non corrispondono necessariamente una a una, e i router stanno spesso al confine di più sottoreti gestendo i messaggi in entrata e in uscita.

> [!def] Gateway
> Un gateway è un router che fornisce agli host di una sottorete l'accesso ad altre reti IP; una sottorete può avere più gateway.

Non tutti i router fungono da gateway per gli host finali: alcuni inoltrano pacchetti solo tra altri router (router di transito). Oltre a instradamento e inoltro, i router, in particolare i gateway domestici e aziendali, possono offrire altri servizi: **NAT** (Network Address Translation), assegnazione dinamica degli indirizzi IP (**DHCP**) e filtraggio del traffico (**Firewall**).

### Esempi di sottoreti

> [!def] Sottorete
> Una sottorete è un gruppo di interfacce di rete i cui indirizzi IP condividono lo stesso prefisso di rete.

Nel primo esempio un router con tre interfacce interconnette sette host divisi in tre sottoreti, sinistra, destra e giù, collegate ognuna a un'interfaccia del router. Ogni sottorete ha un indirizzo specifico, ad esempio la sottorete sinistra ha `223.1.1.0/24`, quindi tutte le sue interfacce hanno indirizzi nella forma `223.1.1.XXX`: `223.1.1.1`, `223.1.1.2`, `223.1.1.3` (host) e `223.1.1.4` (router); le altre due sottoreti hanno indirizzi `223.1.2.0/24` e `223.1.3.0/24`. In una rete IP tipica i dispositivi nella stessa sottorete comunicano senza attraversare un router, mentre la comunicazione tra sottoreti diverse richiede instradamento.

Nel secondo esempio tre router sono interconnessi da tre collegamenti punto-punto, e ogni router ha tre interfacce IP: due verso gli altri router e una verso una LAN con due host. Le sottoreti totali sono 6: `223.1.1.0/24` (R1-hosts), `223.1.2.0/24` (R2-hosts), `223.1.3.0/24` (R3-hosts), `223.1.9.0/24` (R1-R2), `223.1.8.0/24` (R2-R3), `223.1.7.0/24` (R3-R1). Tipicamente le organizzazioni medie e grandi, come aziende o atenei, hanno più sottoreti interconnesse.

### Home router

Un router domestico collega due reti IP diverse: la LAN di casa e la rete dell'ISP. Ha tipicamente due interfacce IP logiche, ognuna con un indirizzo della propria sottorete: gli **indirizzi IPv4 privati**, ad esempio `192.168.0.0/16`, sono riservati alle reti locali e riutilizzabili in case diverse, mentre sull'interfaccia WAN il router può avere un indirizzo IPv4 pubblico assegnato dall'ISP. Come un solo indirizzo pubblico serva tutti i dispositivi alle sue spalle è compito del Network Address Translation.

### Indirizzi speciali di un blocco

L'indirizzo più basso di un blocco, con bit di host tutti a zero, nomina la sottorete stessa e non viene mai assegnato a un'interfaccia. Il più alto, con bit di host tutti a uno, è l'indirizzo di **broadcast**: un datagramma inviato lì è consegnato a ogni interfaccia della sottorete. Della configurazione letta, `brd 217.149.127.63`: dei 64 indirizzi di quel /26, 62 sono assegnabili; un /24 ha quindi 254 indirizzi utilizzabili e non 256, e più piccolo è il blocco, più pesano quei due indirizzi.

L'indirizzo `255.255.255.255` è il **limited broadcast**, rivolto a ogni interfaccia della propria sottorete: i router non lo inoltrano.

### Ispezionare la configurazione di rete

Su Linux si possono ispezionare le interfacce di rete e la loro configurazione IP con il comando `ip` (o il più vecchio `ifconfig`); l'equivalente su Windows è `ipconfig`. Il comando `ip addr show` mostra le interfacce con la loro configurazione, indirizzi IP e lunghezze di prefisso.

```bash
$ ip -4 addr show eth0
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP
    inet 217.149.127.10/26 brd 217.149.127.63 scope global eth0
       valid_lft forever preferred_lft forever
```

- `eth0` è il nome dell'interfaccia di rete.
- `inet 217.149.127.10/26` è l'indirizzo IPv4 con la lunghezza del prefisso (subnet mask `255.255.255.192`).
- `brd 217.149.127.63` è l'indirizzo di broadcast della sottorete.
- `mtu 1500` è il Maximum Transmission Unit, cioè la dimensione massima in byte del pacchetto IP per questa interfaccia.
- `qdisc fq_codel` è la disciplina di accodamento usata per gestire i pacchetti in uscita.
- `valid_lft`/`preferred_lft forever` indicano che l'indirizzo non ha un tempo di scadenza configurato.

## Assegnazione degli indirizzi su Internet

Suddividere le reti grandi in reti più piccole è particolarmente importante su Internet, dove miliardi di dispositivi, per non parlare delle interfacce, devono essere connessi. Gli indirizzi IP vanno assegnati con cura per evitare problemi concreti: tabelle di inoltro dei router troppo grandi, interfacce diverse con lo stesso indirizzo, esaurimento degli indirizzi. L'approccio è fornire sottoreti alle organizzazioni, come ISP, aziende e istituzioni, in due modi: indirizzamento classful, più vecchio e non più usato in pratica, e indirizzamento classless, quello attuale.

### Classful addressing

Nell'indirizzamento classful gli indirizzi Internet erano divisi in classi secondo una divisione prestabilita.

| | Format | Example | IPs per network |
|---|---|---|---|
| Class A | a.b.c.d/8 | 10.X.X.X | > 16 million |
| Class B | a.b.c.d/16 | 10.10.X.X | 65535 |
| Class C | a.b.c.d/24 | 10.10.10.X | 254 |

> [!error] Spreco dell'indirizzamento classful
> Se un'organizzazione avesse bisogno di 300 IP, le sarebbe stata assegnata una classe B, ad esempio 241.115.0.0, con tutti gli IP in essa contenuti: servendo solo 300 IP, gli oltre 65.000 restanti sarebbero sprecati.

### Classless addressing (CIDR)

L'approccio moderno, più flessibile, è il **Classless InterDomain Routing (CIDR)**: un'organizzazione può ricevere indirizzi di rete di qualsiasi forma `a.b.c.d/X`. Con 300 IP necessari si può assegnare un `a.b.c.d/23`, ad esempio `241.115.2.0/23`, che fornisce 512 IP con solo 212 sprecati.

Negli indirizzi CIDR la parte di rete dell'indirizzo si chiama **prefisso**, e l'insieme di IP riservato all'organizzazione si chiama **blocco**. I blocchi possono sovrapporsi: in tal caso la lunghezza `X` del prefisso discrimina i blocchi diversi, ad esempio `10.10.10.15/16` appartiene al blocco `10.10.0.0/16`, mentre `10.10.10.14/24` appartiene al blocco più piccolo `10.10.10.0/24`.

> [!info] Prefissi sovrapposti
> Un indirizzo IP può appartenere a più blocchi CIDR, ad esempio 10.10.10.14 appartiene a 10.10.0.0/16, 10.10.10.0/24 e 10.10.10.0/28. I blocchi possono essere annidati: un prefisso più corto identifica un blocco più grande. I prefissi sovrapposti spiegano perché i router usano il Longest Prefix Matching nell'inoltro IP.

Dentro un blocco CIDR si possono creare sottoreti interne, cioè sottoreti all'interno di un'organizzazione: ad esempio il blocco `241.115.0.0/16` può essere scomposto in `241.115.1.0/24`, `241.115.2.0/24`, `241.115.3.0/24` e così via.

### Aggregazione di indirizzi

Il CIDR permette a più blocchi di indirizzi contigui e correttamente allineati di essere rappresentati da un unico prefisso più corto. Quando questi blocchi sono raggiungibili attraverso lo stesso next hop, i router possono usare una singola voce di inoltro: un ISP può annunciare un prefisso aggregato verso Internet mantenendo internamente rotte più specifiche. Questo meccanismo, detto **address aggregation** o route summarization, riduce le dimensioni delle tabelle di instradamento e inoltro, migliorando la scalabilità di Internet. Ad esempio otto blocchi /23 contigui vengono aggregati in `200.23.16.0/20`.

> [!info] Eccezione all'aggregazione
> Se un'organizzazione cambia provider mantenendo i suoi indirizzi, il suo blocco resta dentro il /20 dell'ISP1: l'ISP2 annuncia il /23 più specifico, entrambe le voci corrispondono e vince la più lunga, così solo quel traffico prende la nuova rotta. L'aggregazione è incisa, non rotta.

### Ottenere un blocco di indirizzi

Per ottenere un blocco di indirizzi IP da usare nelle sottoreti di un'organizzazione ci sono due vie. La prima è contattare un ISP, che fornisce indirizzi da un blocco più grande già allocato: ad esempio l'ISP può aver ricevuto il blocco `200.23.16.0/20`, ulteriormente separabile in sotto-blocchi di dimensione variabile secondo la sua politica. La seconda è rivolgersi alla **Internet Corporation for Assigned Names and Numbers (ICANN)**, autorità globale senza scopo di lucro responsabile della gestione dello spazio di indirizzi IP, che si vede allocare blocchi anche per gestire i server root del DNS e risolvere le dispute sui nomi di dominio.

> [!info] ICANN, IANA e RIR
> ICANN, attraverso le funzioni IANA, coordina l'allocazione globale dello spazio di indirizzi IP verso cinque Regional Internet Registries (RIR): RIPE NCC, ARIN, APNIC, LACNIC e AFRINIC. Coordina anche aspetti chiave del DNS, inclusa la gestione della root zone, mentre i singoli nomi di dominio sono registrati tramite registrar. Dentro un blocco assegnato, i singoli indirizzi IP vengono assegnati alle interfacce di rete: le interfacce dei router sono spesso configurate staticamente, mentre gli host ottengono comunemente l'indirizzo IPv4 automaticamente tramite DHCP.

## Il datagramma IPv4

Il pacchetto di livello di rete di Internet si chiama **datagramma**. I campi chiave dell'header IPv4 sono i seguenti.

- **Version number** (4 bit): specifica la versione IP del datagramma, v4 o v6, e il formato dipende dalla versione.
- **Header length** (4 bit): dimensione dell'header, le opzioni sono di dimensione variabile, e serve a sapere dove inizia il payload; senza opzioni l'header è di 20 byte.
- **Type of service** (TOS, 8 bit): identifica proprietà specifiche del datagramma, ad esempio real-time o non real-time; due bit trasportano la notifica di congestione.
- **Datagram length** (16 bit): lunghezza in byte del datagramma, header più dati; i datagrammi sono raramente più grandi di 1500 byte (su un massimo di 65535).
- **Identifier** (16 bit): numero progressivo che identifica in modo univoco un datagramma, usato nella frammentazione.
- **Flags** e **fragmentation offset** (3+13 bit): proprietà e offset del frammento, usati nella frammentazione.
- **Time-to-live** (TTL, 8 bit): evita che i datagrammi circolino per sempre; decrementato a ogni router, se arriva a 0 il router deve scartare il datagramma.
- **Upper-layer protocol** (8 bit): indica il protocollo di livello di trasporto a cui passare il payload, ad esempio 6 per TCP e 17 per UDP; la lista completa dei protocolli è sul sito IANA (`https://www.iana.org/assignments/protocol-numbers/protocolnumbers.xhtml`).
- **Header checksum** (16 bit): rilevamento errori sul solo header, complemento a 1 della somma a byte dell'header; i router verificano questo valore e i datagrammi errati sono tipicamente scartati.
- **Source** e **destination IP address** (32+32 bit): gli indirizzi IP sorgente e destinazione.
- **Options** (dimensione non fissa): permettono di estendere l'header con funzionalità aggiuntive, ma introducono complessità per la dimensione incognita e non sono presenti in IPv6.
- **Data** (dimensione non fissa): contiene il messaggio effettivo, tipicamente un segmento TCP/UDP di livello di trasporto.

### Checksum e verifica degli errori

Il checksum IPv4 copre solo l'header e deve essere ricalcolato e riscritto a ogni router, perché i campi TTL e opzioni possono cambiare.

> [!info] Perché servono anche i checksum di trasporto
> La copertura è diversa: il checksum IPv4 non protegge i dati trasportati, mentre i checksum TCP e UDP coprono anche il payload. L'ambito è diverso: l'integrità dell'header IPv4 è verificata durante l'inoltro, i checksum di trasporto sono verificati end-to-end. Vale il principio end-to-end: il rilevamento errori dei livelli bassi non può sostituire le verifiche agli estremi della comunicazione.

IPv6 non ha alcun checksum nell'header, per accelerare l'inoltro dei pacchetti: i router non devono più verificarlo e aggiornarlo a ogni hop, facendo affidamento sul rilevamento errori del livello di collegamento e sui checksum di trasporto. Anche Ethernet usa un CRC (Cyclic Redundancy Check), ma protegge i singoli frame su ogni collegamento, non l'intero percorso end-to-end.

### Frammentazione IPv4

> [!def] MTU
> Il Maximum Transmission Unit è la quantità massima di dati, cioè la lunghezza massima del frame, che un frame di livello di collegamento può trasportare; ad esempio i frame Ethernet portano fino a 1500 byte di dati.

I datagrammi IP sono prima o poi incapsulati in frame di livello di collegamento per essere trasportati da nodo a nodo, e protocolli di collegamento diversi trasportano datagrammi di dimensioni diverse. Un router che interconnette due collegamenti con MTU diversi può ricevere da un collegamento in ingresso un datagramma che non entra nel collegamento in uscita: il router deve allora dividere il payload del datagramma in due o più datagrammi IP più piccoli, i **frammenti**, che vengono incapsulati nei frame e inoltrati sul collegamento in uscita.

Quando un router frammenta un datagramma copia gli stessi Identification, Source Address e Destination Address in tutti i frammenti, imposta il Fragment Offset (13 bit) per indicare dove inizia ogni frammento nel payload IP originale, in unità di 8 byte, e imposta il flag **More Fragments (MF)** a 1 per tutti i frammenti tranne l'ultimo, che ha MF = 0. Il riassemblaggio avviene alla destinazione, prima di consegnare il payload originale al livello di trasporto.

Esempio: un datagramma di 4000 byte, 20 di header e 3980 di dati, deve uscire su un collegamento con MTU 1500. Ogni frammento porta il proprio header di 20 byte, quindi al massimo 1480 byte di dati, e 1480 = 8 × 185.

| | Data | Total | Offset | MF |
|---|---|---|---|---|
| fragment 1 | 1480 | 1500 | 0 | 1 |
| fragment 2 | 1480 | 1500 | 185 | 1 |
| fragment 3 | 1020 | 1040 | 370 | 0 |

Gli offset sono le posizioni in byte divise per otto: 0, 1480/8 = 185, 2960/8 = 370. Tutti e tre portano lo stesso identificatore e la stessa coppia di indirizzi; solo il terzo dichiara che il datagramma finisce lì.

> [!info] Scelta progettuale del riassemblaggio
> Erano possibili due progetti: ricomporre i pezzi al router successivo o portarli all'host di destinazione. IP scelse il secondo: i router solo tagliano, i frammenti sono datagrammi ordinari e vengono instradati indipendentemente. L'host li riconosce per stesso identificatore, stessa sorgente, stessa destinazione, e gli offset dicono dove va ciascuno. Il riassemblaggio è completo quando si hanno offset 0, un frammento con MF = 0 e nessun buco in mezzo.

### Perdita di frammenti

Se tre frammenti partono e uno si perde lungo la strada, non arriva nulla: i due giunti non possono essere consegnati verso l'alto, perché il livello di trasporto si attende un segmento intero, e vengono scartati alla scadenza del timer di riassemblaggio. Con tre frammenti e perdite indipendenti, un tasso di perdita dei frammenti dell'1% produce circa un 3% di perdita dei datagrammi. Per TCP perdere un solo frammento IP può richiedere la ritrasmissione dell'intero segmento, mentre UDP non prevede ritrasmissione automatica, che andrebbe di nuovo frammentata sullo stesso collegamento con le stesse probabilità, aggiungendo un header per pezzo e lavoro forzato al ricevente.

> [!warning] La frammentazione funziona, ma meglio evitarla
> La frammentazione è un meccanismo che funziona, ma che si preferirebbe evitare.

### Path MTU Discovery

In IPv4 il mittente imposta il flag **Don't Fragment (DF)** per impedire ai router di frammentare i suoi datagrammi. Se un pacchetto supera l'MTU del collegamento successivo, il router lo scarta e invia un errore ICMP indicando l'MTU supportato; il mittente può quindi ridurre la dimensione dei pacchetti.

Il **PMTU discovery** consiste nell'usare l'MTU riportato per ridurre i pacchetti: ulteriori errori ICMP possono rivelare MTU più piccoli lungo il percorso. Il **Path MTU (PMTU)** è il più piccolo MTU lungo il percorso e può cambiare se la rotta cambia. In IPv6 i router non frammentano mai i pacchetti: i pacchetti troppo grandi sono scartati e al mittente viene inviato un messaggio ICMPv6 Packet Too Big. Come limite, durante la scoperta del PMTU possono verificarsi perdite di pacchetti e ritardi aggiuntivi, e messaggi ICMP bloccati possono causare problemi di connettività.

## Riepilogo

- Un indirizzo IPv4 è lungo 32 bit ed è assegnato a un'interfaccia di rete; una subnet mask separa il prefisso di rete dalla parte di host.
- Una sottorete è tipicamente composta da interfacce che condividono un prefisso IP e sono raggiungibili senza attraversare un router, inclusi i collegamenti punto-punto.
- Il CIDR permette prefissi di lunghezza variabile: un blocco di indirizzi è identificato dal suo indirizzo di rete e dalla lunghezza del prefisso, nella forma `a.b.c.d/x`.
- L'allocazione gerarchica degli indirizzi abilita l'aggregazione delle rotte: un prefisso può rappresentare molte reti, mentre prefissi più specifici possono introdurre eccezioni tramite longest prefix matching.
- L'header IPv4 è lungo almeno 20 byte e contiene indirizzi, TTL, protocollo, checksum e campi relativi alla frammentazione.
- La frammentazione IPv4 può avvenire quando un datagramma supera l'MTU del collegamento in uscita con DF = 0; il riassemblaggio avviene alla destinazione, mentre il Path MTU Discovery aiuta a evitare la frammentazione.