# Ricerca e elaborazione testo

| Comando | Cosa fa | Esempio |
|---|---|---|
| `find` | cerca file e directory in un percorso | `find . -name "*.md"` |
| `grep` | cerca righe che corrispondono a un pattern | `grep -i "errore" app.log` |
| `sort` | ordina le righe di un testo | `sort nomi.txt` |
| `uniq` | rimuove o conta righe duplicate adiacenti | `uniq -c ordinato.txt` |


## find
**Cosa fa:** cerca file e directory in un percorso in base a nome, tipo, data o permessi.

```bash
find . -name "*.sh"            #Cerca tutti i file che terminano con .sh nella cartella corrente e sottocartelle
```

**Opzioni più utili:**
- `-name "pattern"`: filtra per nome (distingue maiuscole/minuscole);
- `-iname "pattern"`: come `-name`, ma ignora maiuscole/minuscole;
- `-type f`: limita la ricerca ai soli file (`f`);
- `-type d`: limita la ricerca alle sole directory (`d`);
- `-maxdepth N`: limita la profondità delle sottocartelle.

```bash
find ~/progetti -type f -name "*.md"   #Cerca i file che terminano con .md nella cartella progetti
find . -type f -perm -o=w              #Cerca i file che qualsiasi utente può modificare (con i permessi o=w)
```

> **Attenzione!** Evita ricerche ricorsive su intere partizioni di sistema senza filtri o permessi adeguati: l'output può essere enorme e pieno di errori `Permission denied`.

## grep
**Cosa fa:** cerca uno o più pattern (testo o espressioni regolari) dentro file o flussi in ingresso.

```bash
grep "ERROR" /var/log/syslog   #Mostra le righe contenenti ERROR
```

**Opzioni più utili:**
- `-i`: ignora maiuscole e minuscole;
- `-n`: mostra il numero di riga;
- `-r`: cerca ricorsivamente nella cartella indicata e nelle sue sottocartelle;
- `-v`: inverte la corrispondenza (mostra le righe che **non** contengono il pattern).

```bash
grep -in "failed" auth.log
```

## sort
**Cosa fa:** ordina alfabeticamente o numericamente le righe di un file o di una pipe.

```bash
sort animali.txt               #Ordina le righe in ordine alfabetico
```

**Opzioni più utili:**
- `-n`: ordina per valore numerico (non come testo);
- `-r`: inverte l'ordine (decrescente);
- `-u`: mantiene solo le righe uniche durante l'ordinamento;
- `-o file`: scrive il risultato direttamente nel file indicato.

```bash
sort -r nomi.txt
sort -n punteggi.txt
```

## uniq
**Cosa fa:** filtra o conta le righe duplicate **adiacenti** (quasi sempre si usa dopo `sort`).

```bash
sort animali.txt | uniq        #Ordina e rimuove i duplicati
```

**Opzioni più utili:**
- `-c`: prefissa ogni riga con il numero di ripetizioni;
- `-d`: mostra solo le righe che compaiono più di una volta;
- `-u`: mostra solo le righe che compaiono una sola volta.

```bash
sort ip.txt | uniq -c | sort -nr   #Conta gli IP e mostra i più frequenti in cima
#input(ip.txt) 
#  10.0.0.5
#  192.168.1.1
#  10.0.0.5
#  10.0.0.5
#  192.168.1.1
#output:
#  3 10.0.0.5
#  2 192.168.1.1
```

**In ambito sicurezza:** `grep` isola tentativi di accesso o avvisi nei log; combinando `sort` e `uniq -c` si individuano rapidamente IP ripetuti, porte o errori ricorrenti.
