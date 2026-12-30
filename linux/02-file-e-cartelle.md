# File e cartelle 

| Comando | Cosa fa | Esempio |
|---|---|---|
| `touch` | modifica timestamp dei file | `touch myfile` |
| `mkdir` | crea nuova cartella | `mkdir newcartella` |
| `cp` | copia file/dir in un'altro file/dir | `cp newfile /home/mario/newcartella` |
| `mv` | rinomina file/dir o li sposta | `mv oldfile newfile` |
| `rm` | rimuove file/dir | `rm myfile` |
| `file` | restituisce il tipo del file | `file banana.jpg` |


## touch 
**Cosa fa:** se il file esiste modifica il timestamp del file, altrimenti crea un nuovo file vuoto 
*nota: i timestamp sono visibili con il commando ls* 
```bash
#se myfile non esiste
touch myfile             #Viene creato un nuovo file nella dir corrente
#se myfile esiste 
touch myfile             #Viene modificato il suo timestamp
```

**Opzioni più usate:** 
* `-a`: modifica solo l'orario di accesso; 
* `-m`: modifica solo l'orario di modifica; 
* `-d`: accetta una stringa come input per modificare il timestamp;
* `-r`: assegna a secondo file i timestamp di accesso e modifica del primo;
* `-c`: aggiorna un file solo se esiste (non crea un nuovo file altrimenti).

```bash
touch -a myfile.txt
touch -m myfile.txt
touch -d "2026-06-23 12:30:00" myfile.txt
touch -r myfile1.txt myfile2.txt   
touch -c file_forse_non_esistente.txt    
touch file1.txt file2.txt file3.txt          #Crea più documenti contemporaneamente 
```


## mkdir 
**Cosa fa:** crea una nuova directory  
```bash
mkdir new_directory    #Viene creata "new_directory" nella dir corrente
```
*nota: se esiste già "new_directory", esce un messaggio di errore: mkdir non sostituisce elementi* 

**Opzioni più usate:**
* `mkdir -p percorso/a/b/c`: crea anche le cartelle intermedie mancanti e non dà errore se esistono già;
* `mkdir cartella1 cartella2 cartella3`: crea più cartelle in un solo comando;
* `mkdir -m 755 cartella`: imposta subito i permessi di accesso.


## cp  
**Cosa fa:** copia file e directory lasciando intatta la sorgente  
```bash
#Sintassi
cp origine.txt destinazione.txt 
```

**Caratteri utili:**
- `*`: qualsiasi sequenza di caratteri;
- `?`: qualsiasi carattere singolo;
- `[]`: qualsiasi carattere racchiuso tra le parentesi.
```bash
cp *.jpg /home/images    #Copia tutti i file che finiscono in .jpg in images 
```

**Opzioni più usate:**
* `-r`: copia ricorsivamente una cartella e tutto il suo contenuto/discendenti;
* `-a`: copia ricorsivamente una cartella preservando permessi, date, link simbolici e struttura delle dir;
* `-i`: chiede conferma prima di sovrascrivere un file esistente;
* `-n`: da inserire se la destinazione non deve essere sovrascritta.


## mv
**Cosa fa:** sposta o rinomina file e directory.
```bash
mv origine.txt destinazione.txt
```

**Opzioni più usate:**
* `-i`: chiede conferma prima di sovrascrivere un file esistente;
* `-n`: non sovrascrive mai un file già esistente;
* `-v`: mostra l'operazione eseguita.

```bash
mv bozza.md finale.md           # Rinomina un file
mv note.txt archivio/           # Sposta un file in una cartella
mv vecchia_cartella/ nuova/     # Rinomina o sposta una directory
```


## rm
**Cosa fa:** elimina file o directory (in modo permanente: non passa dal cestino).
```bash
rm file.txt
```

**Opzioni più usate:**
* `-i`: chiede conferma prima di ogni eliminazione;
* `-r`: elimina ricorsivamente una cartella e tutto il suo contenuto;
* `-f`: forza l'eliminazione ignorando i file inesistenti o i prompt (da usare con cautela);
* `-v`: mostra i file rimossi.

```bash
rm appunti.txt                  # Elimina un singolo file
rm -ri cartella_test            # Elimina una cartella chiedendo conferma
```

> **Attenzione:** evita `rm -rf /` o `rm -rf *` senza aver prima verificato il percorso con `pwd`.


## file
**Cosa fa:** determina il tipo di un file (testo, script, binario, immagine, link simbolico...) analizzandone il contenuto e non solo l'estensione.

```bash
file note.txt
```

**Opzioni più utili:**
* `-b`: stampa solo il tipo, senza ripetere il nome del file (modalità breve);
* `-L`: da usare seguito da un symlink: segue il link simbolico e analizza il file di destinazione anziché il link;
* `-i`:  mostra il tipo MIME e il charset (utile per script e controlli di codifica).

```bash
file script.sh                  # Es. Bourne-Again shell script, ASCII text executable
file -b immagine.png            # Es. PNG image data, 1920 x 1080, 8-bit/color RGBA
file -L link_progetto           # Controlla cosa punta davvero il symlink
```
