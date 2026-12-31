# Utenti e permessi

| Comando | Cosa fa | Esempio |
|---|---|---|
| `su` | avvia una shell come un altro utente | `su - mario` |
| `sudo` | esegue un comando con privilegi amministrativi | `sudo apt update` |
| `chmod` | modifica i permessi di lettura, scrittura ed esecuzione | `chmod 755 script.sh` |
| `chown` | cambia proprietario e/o gruppo di file o cartelle | `chown mario:staff file.txt` |


## su
**Cosa fa:** apre una sessione con l'ID di un altro utente, o avvia la nuova shell di login.

```bash
su - alice                 #Avvia una shell di login come utente alice
```

La presenza del trattino `-` forza l'avvio di una nuova shell di connessione con l'adeguamento delle impostazioni predefinite in base alle preferenze dell'utente.  
  
Per questi motivi è consigliabile, se si accede come utente "root", utilizzare il comando:  
`su -`  
Invece del comando:  
`su`

**Per ritornare alla shell precedente:**  
Digitare il comando `exit` o premere i tasti `CTRL-D` per chiudere la shell e ritornare a quella precedente.  

**Opzioni più utili:**
* `-`: avvia una shell di login completa (carica variabili d'ambiente e directory home dell'utente target);
* `-c "comando"`: esegue un singolo comando come altro utente e poi esce.

```bash
su -           # passa a root, con ambiente di login
su - alice     # diventa alice, con il suo ambiente
su alice       # diventa alice, mantenendo gran parte dell'ambiente attuale
```

> **Attenzione!** Evita di restare in una shell `root` più del necessario: un errore di battitura ha effetto sull'intero sistema.  
> Su Ubuntu, anche in WSL, root di solito non ha una password, quindi `su -` fallisce: usa `sudo -i`

## sudo
**Cosa fa:** esegue un singolo comando con i privilegi dell'utente amministratore (di solito `root`), usando la password del tuo utente.

```bash
sudo cat /var/log/auth.log       #Legge un file di log protetto
```

**Opzioni più utili:**
* `-i`: apre una shell interattiva come `root`;
* `-u utente`: esegue il comando nei panni di un altro utente;
* `-l`: elenca i comandi che il tuo utente è autorizzato a eseguire con `sudo`;
* `-k`: invalida subito la cache delle credenziali `sudo`.

```bash
sudo -u www-data ls /var/www
```

## chmod
**Cosa fa:** cambia i permessi (`r` lettura, `w` scrittura, `x` esecuzione) di file o directory tramite notazione simbolica o numerica (ottale).

```bash
chmod +x script.sh         #Rende eseguibile script.sh
```

**Opzioni più utili:**
* `-R`: applica i permessi in modo ricorsivo a cartelle e contenuti;
* `-v`: mostra un messaggio per ogni file elaborato, anche se i permessi non cambiano;
* `-c`: mostra un messaggio solo per i file i cui permessi cambiano.

**Notazione rapida:**
- Simbolica: `u` (proprietario), `g` (gruppo), `o` (altri), `a` (tutti), con `+`, `-`, `=`.
- Ottale: `4` = `r`, `2` = `w`, `1` = `x` (es. `644` = `rw-r--r--`, `755` = `rwxr-xr-x`).

```bash
chmod 600 chiave_ssh
chmod -R 755 cartella_web    #Attenzione: chmod -R 755 rende eseguibili tutti i file della cartella
```

## chown
**Cosa fa:** assegna un nuovo proprietario e, opzionalmente, un nuovo gruppo a file o directory.

```bash
sudo chown mario note.md        #Imposta mario come proprietario
```

**Opzioni più utili:**
* `-R`: modifica proprietario e gruppo ricorsivamente su cartelle e file;
* `--reference=file`: copia proprietario e gruppo da un file di riferimento.

```bash
sudo chown mario:sviluppo app.py               #imposta mario come utente proprietario e sviluppo come gruppo associato. I due punti fanno da separatore
sudo chown -R www-data:www-data /var/www/sito
```

**In ambito sicurezza:** 
- `sudo` limita l'elevazione ai soli comandi necessari;
- `chmod 600` protegge chiavi e segreti;
- `chown` impedisce che servizi o utenti non autorizzati scrivano su file sensibili.
