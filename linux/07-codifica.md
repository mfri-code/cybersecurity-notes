# Codifica e trasformazione dati

| Comando | Cosa fa | Esempio |
|---|---|---|
| `base64` | codifica o decodifica dati in formato Base64 | `echo "ciao" \| base64` |
| `tr` | traduce, comprime o elimina caratteri da `stdin` | `tr 'a-z' 'A-Z' < file.txt` |
| `xxd` | crea o ripristina un dump esadecimale di un file | `xxd file.bin` |


## base64
**Cosa fa:** converte dati binari o testo in formato ASCII Base64 (e viceversa), utile per trasportare payload in campi testuali o ispezionare stringhe codificate.
> **Nota:** Base64 **non è cifratura**: chiunque può decodificarlo, quindi non protegge password o dati riservati.
```bash
echo -n "ciao" | base64        #Codifica la stringa in Base64
```

**Opzioni più utili:**
* `-d`: decodifica l'input da Base64;
* `-w N`: imposta la larghezza di riga (usa `-w 0` per disabilitare l'a capo automatico);
* `-i`: ignora i caratteri non alfabetici durante la decodifica.

```bash
echo "Y2lhbw==" | base64 -d
base64 -w 0 certificato.pem > cert.b64
```

> **Attenzione!** `echo "ciao"` aggiunge un carattere di nuova riga (`\n`) in fondo: per ottenere la codifica esatta della sola stringa usa `echo -n` o `printf`.

## tr
**Cosa fa:** legge dallo standard input (`stdin`) e sostituisce, comprime o rimuove singoli caratteri. Non accetta nomi di file come argomenti posizionali (usa `<` o `|`).

`tr` non apre i file da solo: il testo deve arrivare dallo standard input. Questo comando quindi **dà errore**:

```bash
tr note.txt 'a-z' 'A-Z'              # errore
```

Le forme corrette sono:

```bash
tr 'a-z' 'A-Z' < note.txt            # legge il file con <
cat note.txt | tr 'a-z' 'A-Z'        # riceve il testo con la pipe
```

Entrambe mostrano il testo in maiuscolo, senza modificare `note.txt`.

**Opzioni più utili:**
* `-d`: elimina i caratteri specificati;
* `-s`: comprime ripetizioni contigue di un carattere in una sola occorrenza;
* `-c`: inverte l'insieme di caratteri (complemento).

```bash
echo "ciao   mondo" | tr -s ' '   #Rimuove gli spazi presenti nell'input
cat testo.txt | tr -d '\r'        #Rimuove i ritorni a capo CRLF di Windows
```

## xxd
**Cosa fa:** genera un dump esadecimale affiancato dalla rappresentazione ASCII, oppure ricostruisce un file binario a partire dal dump.

```bash
xxd file.bin                   #Mostra offset, esadecimale e ASCII
```

**Opzioni più utili:**
* `-r`: modalità inversa (ricostruisce un binario da un dump esadecimale);
* `-p`: *plain hex* (stampa solo cifre esadecimali continue, senza offset né ASCII);
* `-l N`: limita l'output ai primi `N` byte.

```bash
xxd -l 64 immagine.png
```

**In ambito sicurezza:** 
- `base64` compare spesso in script offuscati o token;
- `tr` ripulisce output e delimitatori nei pipeline di parsing;
- `xxd` rivela *magic bytes* (intestazioni reali dei file) e byte nascosti oltre l'estensione.
