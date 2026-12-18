# Il Livello di Rete: Gestione degli Indirizzi e IPv4 (Lezione 21)

Il compito principale del livello di rete è garantire la consegna *host-to-host* attraverso l'incapsulamento dei segmenti in datagrammi, l'identificazione univoca delle interfacce di rete e l'inoltro (*forwarding*) dei pacchetti lungo i router fino a destinazione.

---

## 1. Indirizzamento IPv4 e Interfacce

L'**Internet Protocol (IP)** è il protocollo fondamentale del livello di rete. Attualmente coesistono due versioni: **IPv4** (ancora ampiamente diffuso) e **IPv6** (progettato per sostituirlo).

*   **Struttura dell'indirizzo IPv4:** È lungo **32 bit** (4 byte), offrendo un totale teorico di $2^{32}$ (circa 4,29 miliardi) indirizzi univoci. Viene rappresentato tramite la notazione **dotted-decimal** (es. `193.32.216.9`), in cui ogni ottetto (byte) è convertito in decimale e separato da un punto.
*   **Associazione all'interfaccia:** Il confine fisico o logico tra un nodo (host o router) e il collegamento (*link*) è detto **interfaccia**. Poiché un router interconnette più reti e possiede diverse interfacce, **un indirizzo IP è tecnicamente associato alla singola interfaccia**, non all'intero dispositivo.

---

## 2. Subnetting e Maschere di Sottorete

Assegnare indirizzi IP in modo casuale renderebbe le tabelle di inoltro dei router gigantesche e prive di logica topologica. Per questo motivo, lo spazio di indirizzamento è strutturato gerarchicamente in **sottoreti (subnet)**.

### Struttura dell'indirizzo e Subnet Mask
Un indirizzo IPv4 è diviso in due porzioni logiche di lunghezza variabile:
1.  **Prefisso di rete (Network/Subnet part):** I bit più significativi (a sinistra) che identificano la sottorete.
2.  **Parte host (Interface part):** I bit meno significativi (a destra) che identificano la specifica interfaccia all'interno della sottorete.

Per distinguere le due parti si utilizza la **Subnet Mask**, una sequenza di 32 bit in cui tutti i bit a `1` devono essere **contigui e posizionati a sinistra** (corrispondenti al prefisso di rete), seguiti da tutti `0`.
*   **Notazione CIDR (Slashed notation):** Indica l'indirizzo base della rete seguito dal numero di bit dedicati al prefisso (es. `193.32.216.0/24`, dove `/24` equivale alla maschera `255.255.255.0`).
*   **Dimensione del blocco:** Dato un prefisso di lunghezza $x$, restano $32 - x$ bit per gli host, generando un blocco di $2^{32-x}$ indirizzi totali (sempre una potenza di 2).

### Indirizzi Speciali e Usabili
All'interno di qualsiasi blocco di indirizzi IPv4, due indirizzi sono riservati e **non possono essere assegnati** alle interfacce:
1.  **Indirizzo di rete (Network Address):** L'indirizzo più basso del blocco, ottenuto ponendo a `0` tutti i bit della parte host (es. `193.32.216.0`). Identifica la sottorete stessa.
2.  **Indirizzo di broadcast diretto:** L'indirizzo più alto del blocco, ottenuto ponendo a `1` tutti i bit della parte host (es. `193.32.216.255`). Un datagramma inviato a questo indirizzo viene recapitato a tutte le interfacce della sottorete.
*   **Indirizzi assegnabili:** In un blocco `/x`, gli indirizzi effettivamente assegnabili agli host sono $2^{32-x} - 2$ (es. 254 in una `/24`, 62 in una `/26`).
*   **Limited Broadcast (`255.255.255.255`):** Identifica tutte le interfacce sulla sottorete locale; i router non inoltrano mai pacchetti con questo indirizzo di destinazione.

### Appartenenza alla stessa sottorete
Due interfacce appartengono alla stessa sottorete se e solo se **coincidono tutti i bit coperti dalla subnet mask** (operazione di AND bit-a-bit tra IP e maschera).
*   *Esempio:* `110.32.100.10` e `110.64.100.11` con maschera `255.224.0.0` (`/11`) sono su **sottoreti diverse**. Nel secondo ottetto, la maschera `224` (`11100000`) confronta i primi 3 bit: `32` (`00100000`) e `64` (`01000000`) differiscono già nel secondo bit.
*   I dispositivi nella stessa sottorete comunicano direttamente senza attraversare router; per comunicare tra sottoreti diverse è necessario attraversare almeno un **router (gateway)**. Anche un collegamento punto-punto tra due router costituisce una sottorete a sé stante.

### Ispezione delle interfacce da terminale
Su sistemi Linux si utilizza il comando `ip` (che sostituisce il vecchio `ifconfig`; su Windows si usa `ipconfig`):
```bash
$ ip -4 addr show eth0
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP
    inet 217.149.127.10/26 brd 217.149.127.63 scope global eth0
    valid_lft forever preferred_lft forever
```
Da questo output si leggono l'indirizzo IP e il prefisso (`/26`, maschera `255.255.255.192`), l'indirizzo di broadcast (`217.149.127.63`), l'MTU (`1500` byte) e la durata di validità dell'indirizzo (`forever` indica una configurazione statica).

---

## 3. Indirizzamento Classful vs. Classless (CIDR)

### Classful Addressing (Obsoleto)
In passato lo spazio IPv4 era rigido e suddiviso in classi predefinite:
*   **Classe A (`/8`):** Oltre 16 milioni di IP per rete.
*   **Classe B (`/16`):** $65.536$ IP ($65.534$ usabili).
*   **Classe C (`/24`):** $256$ IP ($254$ usabili).

Questo schema causava enormi sprechi: un'organizzazione che necessitava di 300 indirizzi doveva richiedere una Classe B, sprecando oltre 65.000 indirizzi.

### Classless Inter-Domain Routing (CIDR)
Il **CIDR** supera le classi fisse permettendo prefissi di lunghezza arbitraria `a.b.c.d/x`. Un'organizzazione che richiede 300 IP può ricevere un blocco `/23` (512 IP totali), riducendo drasticamente lo spreco.

*   **Aggregazione degli indirizzi (Route Summarization):** Un ISP può raggruppare più blocchi contigui e allineati (es. otto blocchi `/23` da `200.23.16.0/23` a `200.23.30.0/23`) in un unico prefisso più corto (`200.23.16.0/20`) da annunciare al resto di Internet. Questo mantiene ridotte le tabelle di routing globali.
*   **Prefissi sovrapposti e Longest Prefix Matching:** Se un'organizzazione cambia ISP mantenendo il proprio blocco (es. `200.23.18.0/23`), il nuovo ISP annuncerà la rotta specifica `/23` mentre il vecchio continuerà ad annunciare la `/20`. I router risolvono l'ambiguità applicando il **Longest Prefix Matching**: inoltrano il pacchetto verso la voce della tabella di routing che condivide il maggior numero di bit iniziali con l'indirizzo di destinazione.

### Allocazione Gerarchica
La gestione globale degli indirizzi IP e dei nomi a dominio (root zone DNS) è coordinata da **ICANN** (tramite le funzioni **IANA**), che assegna grandi blocchi ai 5 **Regional Internet Registries (RIR)** continentali (es. RIPE NCC per l'Europa). I RIR li distribuiscono agli ISP, i quali a loro volta assegnano sotto-blocchi alle aziende e agli utenti finali.

---

## 4. Struttura del Datagramma IPv4

Un pacchetto a livello di rete IPv4 è chiamato **datagramma**. L'intestazione standard ha una dimensione minima di **20 byte** (in assenza di opzioni).

| Campo | Dimensione | Funzione |
| :--- | :--- | :--- |
| **Version** | 4 bit | Indica la versione del protocollo (`4` per IPv4). |
| **Header Length (IHL)** | 4 bit | Lunghezza dell'header in parole da 32 bit (valore `5` = 20 byte). |
| **Type of Service (TOS)** | 8 bit | Specifica la priorità del pacchetto e include 2 bit per l'ECN (Explicit Congestion Notification). |
| **Datagram Length** | 16 bit | Lunghezza totale del datagramma (header + dati) in byte (max $65.535$ byte, tipicamente $\le 1500$). |
| **Identifier** | 16 bit | Numero progressivo che identifica univocamente il datagramma originale (usato per la frammentazione). |
| **Flags** | 3 bit | Contiene bit di controllo per la frammentazione, tra cui **DF** (*Don't Fragment*) e **MF** (*More Fragments*). |
| **Fragmentation Offset** | 13 bit | Indica la posizione del frammento rispetto all'inizio del payload originale, espressa in unità di **8 byte**. |
| **Time-to-Live (TTL)** | 8 bit | Limita la vita del pacchetto per evitare loop infiniti. Decrementato di 1 da ogni router; se arriva a `0`, il pacchetto viene scartato. |
| **Upper-layer Protocol** | 8 bit | Identifica il protocollo di livello superiore a cui consegnare il payload (es. `1` = ICMP, `6` = TCP, `17` = UDP). |
| **Header Checksum** | 16 bit | Rilevamento errori **solo sull'header IPv4**. Poiché il TTL cambia ad ogni hop, il router deve ricalcolarlo ad ogni inoltro. |
| **Source / Dest IP** | 32 + 32 bit | Indirizzi IPv4 del mittente e del destinatario. |
| **Options** | Variabile | Campi opzionali (raramente usati, eliminati in IPv6 perché rallentano l'elaborazione dei router). |

> **Nota sui Checksum:** Perché IPv4 ha un checksum sull'header se TCP/UDP hanno già il loro? Il checksum IPv4 verifica solo l'integrità dell'intestazione ad ogni salto per evitare che un errore corrompa l'indirizzo di destinazione, mentre i checksum di trasporto verificano l'intero segmento *end-to-end* (rispettando il principio *end-to-end*).

---

## 5. Frammentazione IPv4 e Path MTU Discovery

Ogni protocollo di livello link impone un limite massimo alla dimensione del payload che può trasportare in un singolo frame, definito **Maximum Transmission Unit (MTU)** (es. 1500 byte per Ethernet).

Se un router riceve un datagramma più grande dell'MTU del link di uscita, deve **frammentarlo** in più datagrammi più piccoli:
1.  Tutti i frammenti ereditano lo stesso **Identifier**, **Source IP** e **Destination IP**.
2.  Il campo **Fragment Offset** indica lo spiazzamento dei dati in blocchi da 8 byte (quindi la dimensione del payload di tutti i frammenti tranne l'ultimo deve essere un multiplo di 8).
3.  Il flag **MF (More Fragments)** è impostato a `1` per tutti i frammenti tranne l'ultimo, che ha `MF = 0`.
4.  **Riassemblaggio:** Avviene **esclusivamente sull'host di destinazione** (per non sovraccaricare i router intermedi e permettere ai frammenti di seguire percorsi diversi). L'host ricostruisce il pacchetto quando possiede il frammento con offset `0`, quello con `MF = 0` e tutti i byte intermedi senza buchi.

### Esempio di Frammentazione
Un datagramma di **4.000 byte** (20 byte di header + 3.980 byte di dati) attraversa un link con **MTU = 1.500 byte**. Ogni frammento richiede un proprio header IP da 20 byte, lasciando al massimo $1500 - 20 = 1480$ byte per i dati (nota: $1480$ è divisibile per 8, infatti $1480 / 8 = 185$).

| Frammento | Dati (Byte) | Totale (Byte) | Byte iniziali | Offset ($\div 8$) | Flag MF |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Frammento 1** | 1480 | 1500 | $0 \dots 1479$ | **0** | **1** |
| **Frammento 2** | 1480 | 1500 | $1480 \dots 2959$ | **185** | **1** |
| **Frammento 3** | 1020 | 1040 | $2960 \dots 3979$ | **370** | **0** |

### Svantaggi della Frammentazione e Path MTU Discovery (PMTUD)
La frammentazione è inefficiente: aggiunge overhead di header e amplifica l'impatto della perdita di pacchetti (se si perde un solo frammento su tre, l'intero datagramma viene scartato allo scadere del timer di riassemblaggio, costringendo TCP a ritrasmettere l'intero segmento).

Per evitarla si usa il **Path MTU Discovery (PMTUD)**:
*   Il mittente imposta il bit **DF (Don't Fragment) = 1** nell'header IPv4.
*   Se un router incontra un link con MTU inferiore alla dimensione del pacchetto, non lo frammenta ma lo scarta, inviando al mittente un errore **ICMP Fragmentation Needed (Type 3, Code 4)** contenente l'MTU del link.
*   Il mittente riduce la dimensione dei pacchetti successivi fino a convergere al **Path MTU (PMTU)**, ovvero il più piccolo MTU lungo l'intero percorso.
*   *Limitazione:* Se un firewall blocca i messaggi ICMP lungo il percorso, il mittente non riceve notifica e la connessione si blocca (*PMTUD black hole*).