# Rete e diagnostica

| Comando | Cosa fa | Esempio |
|---|---|---|
| `ip addr` | mostra o modifica indirizzi IP e interfacce | `ip addr show` |
| `ip link` | controlla lo stato delle interfacce (UP/DOWN) e il loro MAC | `ip link show` |
| `ip route` | visualizza o modifica la tabella di routing | `ip route show` |
| `ip neigh` | mostra i dispositivi vicini e i loro MAC (tabella ARP/NDP) | `ip neigh show` |
| `traceroute` | mostra il percorso dei pacchetti verso un host | `traceroute example.com` |
| `ping` | verifica raggiungibilità e latenza ICMP verso un host | `ping -c 4 1.1.1.1` |
| `ss` | ispeziona socket, porte aperte e connessioni attive | `ss -tulnp` |


## ip addr
**Cosa fa:** mostra o assegna indirizzi IPv4/IPv6, maschere di sottorete e flag alle interfacce di rete (alias comune: `ip a`).

```bash
ip addr show                   #Elenca interfacce e indirizzi assegnati
```

**Opzioni più utili:**
* `show dev eth0`: mostra solo l'interfaccia `eth0`;
* `-br`: vista compatta, una riga per interfaccia (`ip -br addr`);
* `add 192.168.1.50/24 dev eth0`: aggiunge un indirizzo IP all'interfaccia;
* `del 192.168.1.50/24 dev eth0`: rimuove un indirizzo IP.

*Nota: `dev` è l'etichetta di campo (come "nome") quindi viene usata per indicare al parser che il prossimo token sarà il nome dell'interfaccia. `eth0` invece, è il valore concreto (come "Mario").*

```bash
ip -br addr                               #Mostra una vista compatta (brief): una riga per interfaccia con nome, stato (UP/DOWN) e soli indirizzi IP essenziali
sudo ip addr add 10.0.0.20/24 dev eth0    #Assegna l'indirizzo 10.0.0.20 /24 all'interfaccia eth0. Richiede sudo perché modifica la configurazione del kernel.
```

## ip link
**Cosa fa:** gestisce il livello collegamenti delle interfacce (stato amministrativo, MAC address, MTU), senza toccare gli IP.

```bash
ip link show                   #Mostra interfacce, stato UP/DOWN e MAC
```

**Opzioni più utili:**
* `set dev eth0 up` / `down`: attiva o disattiva l'interfaccia;
* `set dev eth0 address AA:BB:CC:DD:EE:FF`: cambia il MAC address (se supportato);
* `-br`: versione compatta su singola riga per interfaccia

```bash
ip -br link
sudo ip link set dev eth0 down     #Disattiva amministrativamente l'interfaccia eth0 (interrompe il traffico su quel link)
sudo ip link set dev eth0 up       #Riattiva l'interfaccia eth0 rendendola nuovamente operativa
```

## ip route
**Cosa fa:** legge o modifica la tabella di routing del kernel, inclusi gateway predefinito e rotte statiche (alias: `ip r`).

```bash
ip route show                  #Mostra tabella di routing e default gateway
```

**Opzioni più utili:**
* `get 8.8.8.8`: simula e mostra quale interfaccia e gateway verrebbero usati per una destinazione;
* `add default via 192.168.1.1`: imposta il gateway predefinito;
* `add 10.10.0.0/16 via 192.168.1.254`: aggiunge una rotta verso una sottorete.

```bash
ip route get 1.1.1.1                               #simula l'instradamento verso 1.1.1.1 e mostra quale interfaccia, IP sorgente e gateway verrebbero usati
sudo ip route add 172.16.0.0/12 via 192.168.1.1    #tutto il traffico verso la rete 172.16.0.0/12 viene inviato al gateway 192.168.1.1
```

## ip neigh
**Cosa fa:** mostra l'associazione tra indirizzi IP e MAC dei dispositivi della rete locale (ARP per IPv4, NDP per IPv6).

```bash
ip neigh show      #Elenca IP vicini, MAC, interfaccia e stato
```
  
**Opzioni più utili:**
* `show dev eth0`: filtra i vicini associati a una specifica interfaccia;
* `flush dev eth0`: svuota le voci non permanenti della cache su quell'interfaccia;
* `replace 192.168.1.1 lladdr AA:BB:CC:DD:EE:FF dev eth0 nud permanent`: imposta o aggiorna una voce statica.

```bash
ip neigh show dev eth0
sudo ip neigh flush dev eth0
```
  
Stati frequenti: `REACHABLE` (raggiungibile, confermato di recente), `STALE` (da verificare), `FAILED` (nessuna risposta).

> **Attenzione!** Le modifiche fatte con `ip` sono temporanee e di norma si perdono al riavvio. Disattivare un'interfaccia o cambiare le rotte può interrompere la connessione, anche quella SSH. I nomi delle interfacce (`eth0`) variano da un sistema all'altro.

## traceroute
**Cosa fa:** elenca i router (*hop*) attraversati per raggiungere una destinazione, con i tempi di risposta.

```bash
traceroute -n 1.1.1.1          #Traccia il percorso verso 1.1.1.1 senza risoluzione DNS
```

**Opzioni più utili:**
- `-n`: mostra solo gli IP dei router (evita attese e rumore del reverse DNS);
- `-I`: usa pacchetti ICMP Echo (utile quando le sonde UDP predefinite sono bloccate);
- `-T`: usa TCP SYN (spesso su porta 80 con `-p 80`) per aggirare firewall che filtrano UDP/ICMP;
- `-m N`: imposta il numero massimo di hop (default spesso `30`).

```bash
traceroute -n -T -p 443 example.com     #Traccia il percorso di rete verso example.com sulla porta 443 (HTTPS), senza risolvere i nomi degli hop intermedi.
```

> **Nota:** gli asterischi `* * *` indicano che non è arrivata risposta, non per forza che il percorso è interrotto.

## ping
**Cosa fa:** invia pacchetti ICMP Echo Request per testare connettività di base, perdita pacchetti e *round-trip time*.

```bash
ping -c 4 example.com          #Invia 4 pacchetti e poi si ferma
```

**Opzioni più utili:**
- `-c N`: invia esattamente `N` pacchetti;
- `-i sec`: imposta l'intervallo tra due invii;
- `-W sec`: timeout di attesa per ciascuna risposta;
- `-4` / `-6`: forza IPv4 o IPv6.

```bash
ping -c 3 -W 2 1.1.1.1     #Invia 3 pacchetti verso 1.1.1.1 attendendo al massimo 2 secondi per ciascuna risposta prima di segnarla come timeout
ping -6 -c 3 dns.google    #Forza l'uso di IPv6 (-6) per inviare 3 pacchetti a dns.google
```

> **Nota:** l'assenza di risposta a `ping` non prova che l'host sia spento: molti firewall bloccano ICMP.

## ss
**Cosa fa:** sostituisce il vecchio `netstat` per mostrare socket TCP/UDP, porte in ascolto e sessioni attive interrogate direttamente dal kernel.

```bash
sudo ss -tulnp                  #Molto usato, elenca le porte TCP/UDP in ascolto con processo (PID)
```

**Opzioni più utili:**
- `-t` / `-u`: filtra socket TCP o UDP;
- `-l`: mostra solo i socket in ascolto (`LISTEN`);
- `-n`: non risolve nomi host o servizi (più veloce e chiaro);
- `-p`: mostra processo e PID (spesso richiede `sudo`);
- `-s`: riepilogo statistico dei socket.

```bash
ss -t state established     #Filtra le sole connessioni TCP attualmente attive e completate (ESTABLISHED), escludendo porte solo in ascolto o in chiusura
ss -tuln 'sport = :443'     #Filtra i socket TCP/UDP in ascolto la cui porta sorgente (sport) è 443 (tipicamente HTTPS)
```

**In ambito sicurezza:**
- `ss -tulnp` rivela servizi in ascolto inattesi;
- `ip addr` e `ip route` aiutano a notare interfacce, indirizzi o rotte sospette;
- `ip neigh`, lo stesso MAC associato a più IP (per esempio al gateway e a un altro host) può indicare *ARP spoofing*, ma ha anche cause legittime.
- `ping` è solo un primo controllo: non dice se un servizio funziona.
