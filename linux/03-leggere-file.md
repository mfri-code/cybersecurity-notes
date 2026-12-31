# Leggere file 

| Comando | Cosa fa | Esempio |
|---|---|---|
| `cat` | stampa o concatena il contenuto dei file | `cat data.txt` |
| `less` | aiuta la navigazione di testi lunghi | `less data.txt` |
| `head` | mostra le prime righe di un file | `head data.txt` |
| `tail` | mostra le ultime righe di un file | `tail data.txt` |


## cat 
**Cosa fa:** stampa il contenuto completo di uno o più file nel terminale, oppure li concatena.

```bash
cat data.txt             #Viene letto il file data.txt e scritto sul terminale
```

**Opzioni più utili:** 
* `-n`: numera tutte le righe nell'output;
* `-b`: numera solo le righe non vuote;
* `-s`: comprime più righe vuote in un'unica riga vuota;
* `-A`: mostra i caratteri non stampabili.

**Concatenazione:** si può reindirizzare l'output con `>` o con `>>`  
1. Se si forniscono più file, il programma li legge uno dopo l'altro e ne scrive il contenuto
   
   ```bash 
   cat dogfile catfile > animals   #concatena il contenuto di dogfile, poi quello di catfile e lo scrive in animals   
   ```  
   *Nota: Con `>`, se `animals` non esiste, viene creato; se esiste già, viene sovrascritto (il vecchio contenuto va perso)*
   
   ```bash 
   cat dogfile catfile >> animals  #aggiunge i contenuti in fondo a un animals già esistente senza cancellarlo
   ```  

 > **Attenzione!** Non mettere `animals` anche tra i file di input: la ridirezione `>` svuota il file di destinazione prima che cat finisca di leggerlo, causando errori o perdita di dati.  

2. Se non si forniscono file di input, si apre un inserimento interattivo dal terminale: tutto ciò che scrivi viene salvato in animals finché non chiudi l'input.
  ```bash
  cat > animals
  cane
  gatto
  # Premi Invio, poi Ctrl+D su una riga vuota per salvare e uscire
  ```
  
## less
**Cosa fa:** visualizza file lunghi in modo interattivo, una schermata alla volta, senza caricarli tutti in memoria

```bash
less data.txt
```

**Opzioni (all'avvio):**
* `-N`: mostra i numeri di riga;
* `+F`: segue il file in tempo reale (simile a `tail -f`).

**Tasti (dentro `less`):**
* `g`: va all'inizio;
* `G`: va alla fine;
* `u`: sale di mezza schermata;
* `d`: scende di mezza schermata;
* `h`: apre la guida;
* `/parola`: cerca in avanti (`n` per il risultato successivo);
* `q`: esce.

```bash
less -N /var/log/syslog   #apre il file di log di sistema /var/log/syslog e attiva i numeri di riga
```

## head
**Cosa fa:** Mostra le prime righe di un file (di default 10)

```bash
head note.md
```

**Opzioni più utili:** 
* `-n 20`: mostra le prime 20 righe.
* `-c 100`: mostra i primi 100 byte.

```bash
head -n 5 file.txt
head -c 100 file1.txt file2.txt
```


## tail
**Cosa fa:** Mostra le ultime righe di un file (di default 10).

```bash
tail note.md
```

**Opzioni più utili:**
* `-n 25`: mostra le ultime 25 righe;
* `-f`: segue le nuove righe aggiunte in tempo reale (`Ctrl+C` per fermare).

```bash
tail -n 15 log.txt
tail -f /var/log/syslog
```

**In ambito sicurezza:** `less`, `head` e `tail` servono ad analizzare i log; con `tail -f` si possono osservare in tempo reale eventi come i tentativi di accesso.
