# Aiuto e shell

| Comando | Cosa fa | Esempio |
|---|---|---|
| `whatis` | mostra una breve descrizione di un comando dal database `man` | `whatis grep` |
| `alias` | crea o elenca scorciatoie per comandi | `alias ll='ls -la'` |
| `history` | mostra la cronologia dei comandi eseguiti nella shell | `history` |


## whatis
**Cosa fa:** stampa la riga di sintesi (nome e funzione principale) di un comando o di una voce di manuale.

```bash
whatis chmod               #Mostra la descrizione sintetica di chmod
```

**Opzioni più utili:**
* `-w`: accetta wildcard nei nomi (es. `whatis -w "mk*"`);
* `-r`: cerca usando espressioni regolari.

```bash
whatis ls cat grep
whatis -w "ch*"
```

> **Nota:** se il database `man` non è ancora stato indicizzato (o è recente), potresti doverlo aggiornare con `sudo mandb`.

## alias
**Cosa fa:** definisce un nome abbreviato per un comando o una sequenza di comandi nella sessione corrente.

```bash
alias ll='ls -la'          #Crea l'alias ll per elencare i file in dettaglio
```

**Opzioni più utili:**
* `alias` (senza argomenti): elenca tutti gli alias attivi;
* `unalias nome`: rimuove un alias dalla sessione corrente.

```bash
alias gs='git status'
alias ..='cd ..'
unalias ll
```

> **Nota:** gli alias definiti da terminale durano solo per la sessione attuale; per renderli permanenti, aggiungili a `~/.bashrc` o `~/.zshrc` e ricarica il file con `source ~/.bashrc`.

## history
**Cosa fa:** elenca i comandi digitati in precedenza, numerati in ordine cronologico.

```bash
history                    #Mostra la cronologia dei comandi
```

**Opzioni più utili:**
* `history N`: mostra solo gli ultimi `N` comandi;
* `-c`: svuota la cronologia in memoria della sessione corrente (non il file `~/.bash_history`);
* `-a`: salva subito i nuovi comandi nel file di cronologia (`~/.bash_history`).

```bash
history 20               #mostra solo gli ultimi 20 comandi registrati nella cronologia
history | grep sudo      #prende tutta la cronologia della shell e la invia tramite pipe (|) a grep, restituendo solo le righe in cui compare la parola sudo
```

**In ambito sicurezza:**
- `history` aiuta a ricostruire le azioni recenti su un sistema, ma può essere modificata o cancellata e può contenere password scritte nei comandi.
- Un alias malevolo può far eseguire un comando diverso da quello che sembra: controlla con `alias` o `type ls`. Con `\ls` esegui il comando ignorando l'alias.
