### Modelli OSI e TCP/IP

## Modello OSI 
Il modello OSI è un modello concettuale a 7 livelli che descrive la comunicazione tra i sistemi 

### Livello 7: Applicazione
Punto di contatto tra i software e la rete: fornisce i servizi di rete di cui le applicazioni hanno bisogno per funzionare
>*Quando scrivo un indirizzo web o clicco INVIA su una mail, il programma si appoggia ai protocolli di questo livello per agire*
  
**Protocolli più utili**
- HTTP/HTTPS: navigazione web 
- DNS: tradurre i nomi dei siti in IP numerici
- SMTP: posta elettronica 
- FTP/SFTP: trasferimento file 
- DHCP: assegnazione automatica degli IP ai dispostivi 

### Livello 6: Presentazione 
Fa da "traduttore": converte i dati in un formato comprensibile a entrambe le parti e si occupa di codifica, compressione e cifratura.
Di solito si colloca qui anche TLS, ma nella pratica non corrisponde a un solo livello OSI.

### Livello 5: Sessione 
Si occupa di stabilire, mantenere sincronizzare e chiudere le sessioni di comunicazione tra le applicazioni di dispositivi diversi

**Come lo fa:**
- Determina chi deve trasmettere e quando
- Inserisce dei checkpoint nel trasferimento di file grandi, così se c'è un errore non si riparte dall'inizio

### Livello 4: Trasporto
Usa i numeri di porta per consegnare i dati all'applicazione giusta. TCP garantisce ordine e ritrasmissione; UDP è più leggero e non li garantisce.
Unità dati: segmento TCP e datagramma UDP

### Livello 3: Rete 
Gestisce l'indirizzamento logico (IP) e l'instradamento dei pacchetti tra reti diverse. Riceve i segmenti dal liv 4, li incapsula in pacchetti e decide quale strada far percorrere a ogni pacchetto.

>*Se il pacchetto è troppo grande, viene frammentato. In IPv4 possono farla anche i router, in IPv6 solo il mittente*

### Livello 2: Collegamenti dati 
Organizza i bit in frame e rileva errori e perdite di segnale sul collegamento **locale**.

**Divisione in due sottolivelli**
- LLC (Logical Link Control): fa da interfaccia tra il liv 2 e il liv 3
- MAC (Media Access Control): gestisce l'accesso al mezzo, l'indirizzamento e il controllo degli errori

### Livello 1: Fisico
Si occupa di trasmettere i bit attraverso il mezzo: decide la forma, le sequenze e tutte le procedure elettroniche necessarie per il collegamento.
>*Esempio: cavi, fibra*

## Modello TCP/IP
Modello pratico e funzionale, realmente implementato in tutti i sistemi operativi. 

### Livello 4: Applicazione 
Interagisce con il software e gestisce la formattazione dei dati.  

>*Corrisponde al livello 5, 6, 7 OSI: accorpa Applicazione, Presentazione e Sessione OSI*

### Livello 3: Trasporto
Gestisce la comunicazione affidabile e non affidabile tramite porte e garanzie di recapito (TCP/UDP).

>*Corrisponde al livello 4 OSI*

### Livello 2: Internet 
Si occupa dell'instradamento dei pacchetti tramite IP e gestisce diagnostica base come ICMP

>*Corrisponde al livello 3 OSI*

### Livello 1: Accesso alla rete
Gestisce il trasferimento fisico dei dati su un mezzo trasmissivo e uso MAC 

>*Unisce livello 1,2 OSI: Collegamento dati e Fisico (driver, MAC, ARP, interfacce)*


## Mappa comparativa 

| Livello OSI | Livello TCP/IP | Unità dati (PDU) | Protocolli / concetti tipici | Comandi / verifiche correlate |
|---|---|---|---|---|
| **7. Applicazione** | Applicazione | Dati / Messaggio | HTTP, HTTPS, DNS, SSH, FTP | `ss -tulnp` (porte/processi) |
| **6. Presentazione** | Applicazione | Dati | TLS/SSL, codifica, compressione | `base64`, `xxd` (ispezione dati) |
| **5. Sessione** | Applicazione | Dati | Gestione sessioni, sincronizzazione | `ss -t state established` |
| **4. Trasporto** | Trasporto | Segmento (TCP) / Datagramma (UDP) | TCP, UDP, porte | `ss -tuln`, `traceroute -T -p 443` |
| **3. Rete** | Internet | Pacchetto | IPv4, IPv6, ICMP, routing | `ip addr`, `ip route`, `ping`, `traceroute` |
| **2. Collegamento dati** | Accesso alla rete | Frame | Ethernet, Wi-Fi, MAC, ARP/NDP | `ip link`, `ip neigh` |
| **1. Fisico** | Accesso alla rete | Bit | Cavi, fibra, segnali radio | `ip link show` (stato `UP`/`DOWN`, `mtu`) |
