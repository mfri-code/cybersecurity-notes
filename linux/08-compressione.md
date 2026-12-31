# Archiviazione e compressione

| Comando | Cosa fa | Esempio |
|---|---|---|
| `tar` | crea o estrae archivi (spesso combinato con compressione) | `tar -czf backup.tar.gz dir/` |
| `gzip` | comprime o decomprime singoli file (`.gz`) | `gzip file.log` |
| `bzip2` | comprime o decomprime singoli file con rapporto più alto (`.bz2`) | `bzip2 -k file.log` |


## tar
**Cosa fa:** raggruppa file e directory in un unico archivio (`.tar`) e può comprimerli o estrarli al volo.

```bash
tar -czf archivio.tar.gz cartella/   #Crea un archivio compresso con gzip
```
> **Nota:** `-f` va messa per ultima nel gruppo di opzioni (`-czf`), perché subito dopo si aspetta il nome dell'archivio.

**Opzioni più utili:**
* `-c`: crea un nuovo archivio;
* `-x`: estrae i file dall'archivio;
* `-t`: elenca il contenuto senza estrarre;
* `-f file`: specifica il nome del file di archivio;
* `-z` / `-j` / `-J`: usa rispettivamente `gzip` (`.tar.gz`), `bzip2` (`.tar.bz2`) o `xz` (`.tar.xz`);
* `-v`: mostra i file elaborati (*verbose*);
* `-C dir`: estrae o opera nella cartella indicata.

```bash
tar -xzf archivio.tar.gz -C /tmp/dest        #estrae (x) dentro la cartella /tmp/dest, che deve già esistere   
tar -tf archivio.tar.gz                      #elenca (t) il contenuto senza estrarre
```

> **Attenzione!** Verifica sempre il contenuto con `tar -tf` prima di estrarre archivi esterni, per evitare percorsi assoluti o sovrascritture inattese.

## gzip
**Cosa fa:** comprime o decomprime **singoli file** sostituendoli con la versione `.gz` (non archivia più file insieme come `tar`).

```bash
gzip app.log                 #Crea app.log.gz e rimuove app.log
```

**Opzioni più utili:**
* `-d` (oppure `gunzip`): decomprime il file `.gz`;
* `-k`: mantiene il file originale durante la compressione/decompressione;
* `-1` .. `-9`: livello di compressione (da veloce a massimo);
* `-c`: scrive l'output su `stdout` (utile con `>`).

```bash
gzip -k app.log                  #crea app.log.gz e conserva l'originale.
gzip -dk app.log.gz              #decomprime conservando il .gz. Se app.log esiste già, chiede se sovrascriverlo.
```

## bzip2
**Cosa fa:** comprime o decomprime singoli file (`.bz2`) usando l'algoritmo Burrows-Wheeler: spesso ottiene file più piccoli di `gzip`, ma è più lento e usa più memoria.

```bash
bzip2 -k dump.sql            #Crea dump.sql.bz2 mantenendo dump.sql
```

**Opzioni più utili:**
* `-d` (oppure `bunzip2`): decomprime il file `.bz2`;
* `-k`: mantiene il file originale;
* `-v`: mostra il rapporto di compressione.

```bash
bzip2 -dk dump.sql.bz2
bzcat dump.sql.bz2 | head -n 20
```

**In ambito sicurezza:** gli archivi possono nascondere file malevoli o dati sottratti. Prima di estrarne uno sconosciuto, controllane il contenuto con `tar -tf` ed estrailo in una cartella isolata. Attenzione anche alle *decompression bomb*, piccoli file che una volta estratti occupano enormi quantità di spazio.
