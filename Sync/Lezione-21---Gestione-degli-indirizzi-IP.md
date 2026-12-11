# Lezione 21 Gestione degli indirizzi IP

## Livello di rete e indirizzamento

Il livello di rete esegue la consegna host-to-host: incapsula i segmenti in datagrammi e li decapsula, identifica gli host mediante indirizzi e inoltra i messaggi verso la destinazione. I **router** inoltrano i datagrammi ai nodi adiacenti e hanno più porte di ingresso/uscita, un modulo di commutazione che connette le porte e un processore di controllo che crea le tabelle di inoltro.

Il protocollo di livello di rete di Internet è l'**Internet Protocol (IP)**, presente come **IPv4**, il più usato, e **IPv6**, la versione più recente proposta per sostituirlo. La funzione principale di IP è identificare gli host sulla rete: l'indirizzamento IP è il processo di assegnazione degli indirizzi ai dispositivi, complesso per il numero di host da indirizzare.

### Formato dell'indirizzo IPv4

Un indirizzo IPv4 si scrive in **notazione dotted-decimal**: ogni byte è espresso in decimale e separato dagli altri da un punto. Ogni dispositivo dell'Internet globale deve avere un indirizzo globalmente univoco; un indirizzo è lungo 32 bit, quindi gli indirizzi possibili sono `2^32`, circa 4 miliardi.

| | Dotted-decimal | Binary |
|---|---|---|
| IP address | 193.32.216.9 | 11000001 00100000 11011000 00001001 |

Il confine tra un host e il suo collegamento fisico si chiama **interfaccia**; un host ha tipicamente un solo collegamento, un router molti. IP richiede che ogni interfaccia capace di inviare e ricevere datagrammi abbia un proprio indirizzo: l'indirizzo IP è associato all'interfaccia, non all'host o al router che la contiene.

### Subnetting

Assegnare indirizzi a caso renderebbe gli host introvabili e costringerebbe i router a tabelle di inoltro enormi. Come nella telefonia, le reti sono divise gerarchicamente in **sottoreti** con prefissi diversi.

> [!def] Suddivisione dell'indirizzo IP
> La porzione a sinistra identifica la sottorete a cui il nodo è connesso; la porzione a destra identifica la singola interfaccia. Il numero di bit di ciascuna porzione non è fisso.

![[45a72d209a52c0bb9ed9f3ef03524363841c18951daa36a525fcc2ba7921469e.jpg|350]]

### Subnet mask

Per distinguere la parte di sottorete dalla parte di interfaccia, ogni indirizzo è associato a una **subnet mask**, che specifica quali bit appartengono alla parte di sottorete. Nella notazione barra, `193.32.216.0/24` indica l'IP della sottorete in cui i 24 bit più a sinistra sono dedicati alla sottorete.

| | Dotted-decimal | Binary |
|---|---|---|
| IP address | 193.32.216.9 | 11000001 00100000 11011000 00001001 |
| Subnet Mask | 255.255.255.0 | 11111111 11111111 11111111 00000000 |

Il prefisso definisce un intervallo: con /24 da `193.32.216.0` a `193.32.216.255`, per un blocco di 256 indirizzi. In generale `32 - x` bit liberi danno `2^(32-x)` indirizzi: 256 per un /24, 512 per un /23, 65536 per un /16. Ogni blocco è una potenza di due, e la notazione lo nomina con l'indirizzo più basso più la lunghezza del prefisso, fissandone entrambi gli estremi.

Poiché la mask identifica un prefisso, tutti gli 1 devono essere i più a sinistra e contigui.

| Dotted-decimal | Binary | |
|---|---|---|
| 255.255.255.0 | 11111111 11111111 11111111 00000000 | SUBNET MASK (/24) |
| 255.255.128.0 | 11111111 11111111 10000000 00000000 | SUBNET MASK (/17) |
| 255.224.0.0 | 11111111 11100000 00000000 00000000 | SUBNET MASK (/11) |
| 255.255.10.0 | 11111111 11111111 00001010 00000000 | NOT A SUBNET MASK |
| 63.255.255.0 | 00111111 11111111 11111111 00000000 | NOT A SUBNET MASK |

### Appartenenza a una sottorete

Due host sono nella stessa sottorete se i loro prefissi di sottorete sono uguali.

| IP 1 | Subnet Mask 1 | IP 2 | |
|---|---|---|---|
| 231.23.11.117 | 255.255.255.0 | 231.23.11.9 | SAME SUBNET |
| 10.54.32.1 | 255.255.128.0 | 10.54.60.203 | SAME SUBNET |
| 110.32.100.10 | 255.224.0.0 | 110.64.100.11 | DIFFERENT SUBNETS |
| 121.50.79.4 | 255.0.0.0 | 121.10.36.240 | SAME SUBNET |
| 121.50.79.4 | 255.0.0.0 | 120.50.79.5 | DIFFERENT SUBNETS |

Le cifre decimali non sono di alcuna guida: due interfacce condividono una sottorete quando gli indirizzi coincidono sui bit coperti dalla mask. Host su sottoreti diverse comunicano comunque attraverso un router, che è anche il punto in cui un amministratore può filtrare o bloccare.

### Router e gateway

Un router interconnette reti IP diverse mediante più interfacce IP: porte fisiche e interfacce IP logiche non corrispondono necessariamente una a una.

> [!def] Gateway
> Un gateway è un router che fornisce agli host di una sottorete l'accesso ad altre reti IP; una sottorete può avere più gateway.

Non tutti i router fungono da gateway per gli host finali: alcuni inoltrano pacchetti solo tra altri router (router di transito). Oltre a instradare e inoltrare, i gateway domestici e aziendali possono offrire altri servizi: **NAT** (Network Address Translation), assegnazione dinamica degli indirizzi (**DHCP**) e filtraggio del traffico (**Firewall**).

### Esempi di sottoreti

> [!def] Sottorete
> Una sottorete è un gruppo di interfacce di rete i cui indirizzi IP condividono lo stesso prefisso di rete.

Nell'esempio un router con tre interfacce interconnette sette host divisi in tre sottoreti. La sottorete sinistra ha `223.1.1.0/24`, quindi tutte le sue interfacce hanno indirizzi nella forma `223.1.1.XXX`: tre host e il router; le altre due sottoreti hanno `223.1.2.0/24` e `223.1.3.0/24`. In una rete IP tipica i dispositivi della stessa sottorete comunicano senza attraversare un router, mentre tra sottoreti diverse serve l'instradamento.

![[5c1c6dca18e56bf4791556dca87ca33e420a5727b435fc84ac4547bc5dfbe47b.jpg|400]]

Nell'esempio con tre router interconnessi da tre collegamenti punto-punto le sottoreti totali sono 6: tre LAN (`223.1.1.0/24`, `223.1.2.0/24`, `223.1.3.0/24`, ciascuna tra un router e i suoi host) e tre collegamenti router-router (`223.1.9.0/24`, `223.1.8.0/24`, `223.1.7.0/24`). Tipicamente le organizzazioni medie e grandi hanno più sottoreti interconnesse.

![[ea9df2e2bf8729197dd53c6c5c95319787d13595da77aafff6dcfcf355874232.jpg|400]]

### Home router

Un router domestico collega due reti IP diverse: la LAN di casa e la rete dell'ISP, con due interfacce IP logiche ognuna nella propria sottorete.

![[edfaacb04266ae627668d170dc95d98bedd304a5c7f5f98048f4b8791bedaa62.jpg|350]]

Gli **indirizzi IPv4 privati**, ad esempio `192.168.0.0/16`, sono riservati alle reti locali e riutilizzabili in case diverse; sull'interfaccia WAN il router può avere un indirizzo IPv4 pubblico assegnato dall'ISP. Come un solo indirizzo pubblico serva tutti i dispositivi alle sue spalle è compito del Network Address Translation.

### Indirizzi speciali di un blocco

L'indirizzo più basso di un blocco, con bit di host tutti a zero, nomina la sottorete e non è mai assegnato a un'interfaccia. Il più alto, con bit di host tutti a uno, è l'indirizzo di **broadcast**: un datagramma inviato lì è consegnato a ogni interfaccia della sottorete. Della configurazione `brd 217.149.127.63`, dei 64 indirizzi di quel /26 sono assegnabili 62; un /24 ha 254 indirizzi utilizzabili e non 256, e più piccolo è il blocco, più pesano quei due indirizzi.

L'indirizzo `255.255.255.255` è il **limited broadcast**, rivolto a ogni interfaccia della propria sottorete: i router non lo inoltrano.

### Ispezionare la configurazione di rete

Su Linux si ispezionano le interfacce di rete e la loro configurazione IP con il comando `ip` (o il più vecchio `ifconfig`); l'equivalente su Windows è `ipconfig`.

```text
$ ip -4 addr show eth0
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP
    inet 217.149.127.10/26 brd 217.149.127.63 scope global eth0
       valid_lft forever preferred_lft forever
```

Dall'output si leggono i campi seguenti.

- `eth0` è il nome dell'interfaccia di rete.
- `inet 217.149.127.10/26` è l'indirizzo IPv4 con la lunghezza del prefisso (mask `255.255.255.192`).
- `brd 217.149.127.63` è l'indirizzo di broadcast della sottorete.
- `mtu 1500` è la dimensione massima in byte del pacchetto IP per questa interfaccia.
- `qdisc fq_codel` è la disciplina di accodamento dei pacchetti in uscita.
- `valid_lft` e `preferred_lft forever` indicano che l'indirizzo non ha scadenza configurata.

## Assegnazione degli indirizzi su Internet

Suddividere le reti grandi in reti più piccole è fondamentale su Internet, dove miliardi di dispositivi vanno indirizzati con cura per evitare tabelle di inoltro troppo grandi, interfacce con lo stesso indirizzo ed esaurimento degli indirizzi. L'approccio è fornire sottoreti alle organizzazioni, come ISP, aziende e istituzioni, in due modi: indirizzamento **classful**, più vecchio e non più usato, e indirizzamento **classless**, quello attuale.

### Classful addressing

Nell'indirizzamento classful gli indirizzi Internet erano divisi in classi secondo una divisione prestabilita.

| | Format | Example | IPs per network |
|---|---|---|---|
| Class A | a.b.c.d/8 | 10.X.X.X | > 16 million |
| Class B | a.b.c.d/16 | 10.10.X.X | 65535 |
| Class C | a.b.c.d/24 | 10.10.10.X | 254 |

> [!error] Spreco dell'indirizzamento classful
> A un'organizzazione che serviva 300 IP veniva assegnata una classe B, ad esempio 241.115.0.0, con tutti gli IP in essa contenuti: i restanti 65.000 erano sprecati.

### Classless addressing (CIDR)

L'approccio moderno è il **Classless InterDomain Routing (CIDR)**: un'organizzazione riceve indirizzi di rete di qualsiasi forma `a.b.c.d/X`. Per 300 IP necessari si assegna ad esempio `241.115.2.0/23`, che fornisce 512 indirizzi con solo 212 sprecati.

Negli indirizzi CIDR la parte di rete dell'indirizzo si chiama **prefisso** e l'insieme di IP riservato all'organizzazione si chiama **blocco**. I blocchi possono sovrapporsi: la lunghezza `X` del prefisso li discrimina, ad esempio `10.10.10.15/16` appartiene a `10.10.0.0/16`, mentre `10.10.10.14/24` appartiene al blocco più piccolo `10.10.10.0/24`.

> [!info] Prefissi sovrapposti
> Un indirizzo IP può appartenere a più blocchi CIDR annidati: un prefisso più corto identifica un blocco più grande, ad esempio 10.10.10.14 appartiene a 10.10.0.0/16, 10.10.10.0/24 e 10.10.10.0/28. I prefissi sovrapposti spiegano perché i router usano il Longest Prefix Matching nell'inoltro IP.

Dentro un blocco CIDR si possono creare sottoreti interne: ad esempio `241.115.0.0/16` si scompone in `241.115.1.0/24`, `241.115.2.0/24`, `241.115.3.0/24` e così via.

![[a59da29d34b7fef3795429dba7e42f86d455bb345484bffb02320dbf45988327.jpg|350]]

### Aggregazione di indirizzi

Con il CIDR più blocchi di indirizzi contigui e correttamente allineati si rappresentano con un unico prefisso più corto: se i blocchi sono raggiungibili dallo stesso next hop, i router usano una sola voce di inoltro. Un ISP può annunciare il prefisso aggregato verso Internet mantenendo internamente rotte più specifiche. Questo meccanismo, **address aggregation** o route summarization, riduce le tabelle di instradamento e inoltro migliorando la scalabilità di Internet; ad esempio otto blocchi /23 contigui si aggregano in `200.23.16.0/20`.

![[308d3a10bb93a33cc8a84d3c2d631d9443df075062f73249cc6118150b37f508.jpg|400]]

> [!info] Eccezione all'aggregazione
> Se un'organizzazione cambia provider mantenendo i suoi indirizzi, il suo blocco resta dentro il /20 dell'ISP1: l'ISP2 annuncia il /23 più specifico, entrambe le voci corrispondono e vince la più lunga, quindi solo quel traffico prende la nuova rotta. L'aggregazione è incisa, non rotta.

![[f16df32a77252d562cdf5a0a1e3ca95e5357193f40671de17b7bb620d51cdefa.jpg|350]]

### Ottenere un blocco di indirizzi

Per ottenere un blocco di indirizzi per le sottoreti di un'organizzazione ci sono due vie. La prima è contattare un ISP, che fornisce indirizzi da un blocco più grande già allocato, ad esempio `200.23.16.0/20`, ulteriormente separabile in sotto-blocchi di dimensione variabile secondo la sua politica. La seconda è rivolgersi alla **ICANN** (Internet Corporation for Assigned Names and Numbers), autorità globale senza scopo di lucro che gestisce lo spazio di indirizzi IP e i server root del DNS.

> [!info] ICANN, IANA e RIR
> ICANN, attraverso le funzioni IANA, coordina l'allocazione globale dello spazio di indirizzi verso cinque Regional Internet Registries: RIPE NCC, ARIN, APNIC, LACNIC e AFRINIC. Coordina anche la gestione della root zone del DNS, mentre i singoli nomi di dominio si registrano tramite registrar. Dentro un blocco assegnato, le interfacce dei router sono spesso configurate staticamente, mentre gli host ottengono l'indirizzo IPv4 automaticamente tramite DHCP.

## Il datagramma IPv4

Il pacchetto di livello di rete di Internet si chiama **datagramma**. I campi chiave dell'header IPv4 sono i seguenti.

- **Version** (4 bit): la versione IP del datagramma; il formato dipende dalla versione.
- **Header length** (4 bit): la dimensione dell'header, usata per sapere dove inizia il payload; senza opzioni l'header è di 20 byte.
- **Type of service** (TOS, 8 bit): le proprietà del datagramma, ad esempio real-time o non real-time; due bit portano la notifica di congestione.
- **Datagram length** (16 bit): la lunghezza in byte del datagramma, header più dati; raramente oltre 1500 byte, su un massimo di 65535.
- **Identifier** (16 bit): il numero progressivo che identifica univocamente un datagramma, usato nella frammentazione.
- **Flags** e **fragmentation offset** (3+13 bit): le proprietà e la posizione del frammento, usate nella frammentazione.
- **Time-to-live** (TTL, 8 bit): evita che i datagrammi circolino per sempre; decrementato a ogni router, se arriva a 0 il datagramma va scartato.
- **Upper-layer protocol** (8 bit): il protocollo di trasporto destinatario del payload, ad esempio 6 per TCP e 17 per UDP.
- **Header checksum** (16 bit): il rilevamento errori sul solo header; i router verificano il valore e scartano i datagrammi errati.
- **Source** e **destination IP address** (32+32 bit): gli indirizzi IP sorgente e destinazione.
- **Options** (non fisso): estendono l'header con funzionalità aggiuntive, ma introducono complessità per la dimensione incognita e non esistono in IPv6.
- **Data** (non fisso): il messaggio effettivo, tipicamente un segmento TCP/UDP di livello di trasporto.

### Checksum e verifica degli errori

Il checksum IPv4 copre solo l'header e va ricalcolato e riscritto a ogni router, perché i campi TTL e opzioni possono cambiare.

> [!info] Perché servono anche i checksum di trasporto
> La copertura è diversa: il checksum IPv4 non protegge i dati trasportati, mentre i checksum TCP e UDP coprono anche il payload. L'ambito è diverso: l'integrità dell'header IPv4 è verificata durante l'inoltro, i checksum di trasporto sono verificati end-to-end. Vale il principio end-to-end: le verifiche dei livelli bassi non sostituiscono quelle agli estremi della comunicazione.

IPv6 non ha alcun checksum nell'header, per accelerare l'inoltro: i router non devono verificarlo e aggiornarlo a ogni hop, facendo affidamento sul rilevamento errori del livello di collegamento e sui checksum di trasporto. Anche Ethernet usa un CRC (Cyclic Redundancy Check), ma protegge i singoli frame su ogni collegamento, non l'intero percorso end-to-end.

### Frammentazione IPv4

> [!def] MTU
> Il Maximum Transmission Unit è la quantità massima di dati, cioè la lunghezza massima del frame, che un frame di livello di collegamento può trasportare; ad esempio i frame Ethernet portano fino a 1500 byte di dati.

I datagrammi IP sono incapsulati in frame di livello di collegamento per viaggiare da nodo a nodo, e protocolli di collegamento diversi trasportano dimensioni diverse. Un router che interconnette due collegamenti con MTU diversi può ricevere un datagramma che non entra nel collegamento in uscita: deve allora dividere il payload in più datagrammi IP più piccoli, i **frammenti**, incapsulati nei frame e inoltrati sul collegamento in uscita.

Quando un router frammenta un datagramma copia gli stessi Identification, Source Address e Destination Address in tutti i frammenti, imposta il Fragment Offset (13 bit) con la posizione del frammento nel payload originale, in unità di 8 byte, e imposta il flag **More Fragments (MF)** a 1 per tutti i frammenti tranne l'ultimo, che ha MF = 0. Il riassemblaggio avviene alla destinazione, prima di consegnare il payload originale al livello di trasporto.

![[dc32bc58b3ca8b377d71a20b32890653d2cfceee59b78e9e31d2df3a0de6c5d2.jpg|400]]

Esempio: un datagramma di 4000 byte, 20 di header e 3980 di dati, deve uscire su un collegamento con MTU 1500. Ogni frammento porta il proprio header di 20 byte, quindi al massimo 1480 byte di dati, e 1480 = 8 × 185.

| | Data | Total | Offset | MF |
|---|---|---|---|---|
| fragment 1 | 1480 | 1500 | 0 | 1 |
| fragment 2 | 1480 | 1500 | 185 | 1 |
| fragment 3 | 1020 | 1040 | 370 | 0 |

Gli offset sono le posizioni in byte divise per otto: 0, 1480/8 = 185, 2960/8 = 370. Tutti e tre i frammenti portano lo stesso identificatore e la stessa coppia di indirizzi; solo il terzo dichiara che il datagramma finisce lì.

> [!info] Scelta progettuale del riassemblaggio
> IP scelse di riassemblare solo all'host di destinazione: i router solo tagliano, i frammenti sono datagrammi ordinari instradati indipendentemente. L'host li riconosce per stesso identificatore, stessa sorgente, stessa destinazione, e gli offset dicono dove va ciascuno. Il riassemblaggio è completo quando si hanno offset 0, un frammento con MF = 0 e nessun buco in mezzo.

### Perdita di frammenti

Se tre frammenti partono e uno si perde, non arriva nulla: i due giunti non sono consegnabili verso l'alto, perché il livello di trasporto attende un segmento intero, e vengono scartati alla scadenza del timer di riassemblaggio. Con tre frammenti e perdite indipendenti, un tasso di perdita dell'1% produce circa un 3% di datagrammi persi. Per TCP perdere un solo frammento IP può richiedere la ritrasmissione dell'intero segmento; UDP non ritrasmette automaticamente, e il segmento andrebbe di nuovo frammentato sullo stesso collegamento con le stesse probabilità, aggiungendo un header per pezzo e lavoro al ricevente.

> [!warning] La frammentazione funziona, ma meglio evitarla
> La frammentazione è un meccanismo che funziona, ma che si preferirebbe evitare.

### Path MTU Discovery

In IPv4 il mittente imposta il flag **Don't Fragment (DF)** per impedire ai router di frammentare i suoi datagrammi: se un pacchetto supera l'MTU del collegamento successivo, il router lo scarta e invia un errore ICMP con l'MTU supportato, e il mittente riduce la dimensione dei pacchetti. Il **PMTU discovery** usa l'MTU riportato, con ulteriori errori ICMP che possono rivelare MTU più piccoli; il **Path MTU (PMTU)** è il più piccolo MTU lungo il percorso e può cambiare se la rotta cambia. In IPv6 i router non frammentano mai i pacchetti: quelli troppo grandi sono scartati e al mittente viene inviato un messaggio ICMPv6 Packet Too Big. Come limiti, durante la scoperta del PMTU possono verificarsi perdite e ritardi, e messaggi ICMP bloccati possono causare problemi di connettività.

## Riepilogo

- Un indirizzo IPv4 è lungo 32 bit ed è assegnato a un'interfaccia di rete; una subnet mask separa il prefisso di rete dalla parte di host.
- Una sottorete è composta da interfacce che condividono un prefisso IP e sono raggiungibili senza attraversare un router, inclusi i collegamenti punto-punto.
- Il CIDR permette prefissi di lunghezza variabile: un blocco è identificato da indirizzo di rete e lunghezza del prefisso, nella forma `a.b.c.d/x`.
- L'allocazione gerarchica abilita l'aggregazione delle rotte: un prefisso rappresenta molte reti, mentre prefissi più specifici introducono eccezioni tramite longest prefix matching.
- L'header IPv4 è lungo almeno 20 byte e contiene indirizzi, TTL, protocollo, checksum e campi di frammentazione.
- La frammentazione può avvenire quando un datagramma supera l'MTU in uscita con DF = 0; il riassemblaggio avviene alla destinazione, e il Path MTU Discovery aiuta a evitarla.