# Navigazione

| Comando | Cosa fa | Esempio |
|---|---|---|
| `pwd` | mostra in quale cartella sei | `pwd` |
| `cd` | cambia cartella | `cd Documenti` |
| `ls` | elenca i file | `ls -la` |

## pwd
**Cosa fa:** mostra la directory corrente (=print working directory)
```bash
pwd
# Esempio: /home/mario/progetti
```

**Opzioni:** 
*  `-L`: mostra il percorso logico (Logical) per raggiungere la dir corrente, includendo eventuali link simbolici (è spesso il comportamento predefinito);
*  `-P`: mostra il percorso fisico (Physical), risolvendo i link simbolici.

```bash
mkdir progetto_v1                    # crea la cartella vera
ln -s progetto_v1 link_progetto      # crea un link simbolico
cd link_progetto

pwd -L    # /home/mario/link_progetto
pwd -P    # /home/mario/progetto_v1
```

## cd
**Cosa fa:** modifica la directory corrente (=change directory) 
```bash
cd /home/mario/progetti
# entra in /home/mario/progetti
```

**Scorciatoie:** 
* `cd ..`: va nella directory padre (superiore);
* `cd ~` (oppure semplicemente `cd`): torna alla dir home;
* `cd -`: torna nella dir precedente.

```bash
pwd                     # /home/mario
cd Documenti/app        # entra in /home/mario/Documenti/app
cd ..                   # torna in /home/mario/Documenti
cd -                    # torna in /home/mario/Documenti/app
cd ~                    # torna in /home/mario
```

## ls 
**Cosa fa:** mostra i file e le dir presenti nella dir corrente (si può specificare anche una dir diversa)
```bash
ls 
#Esempio: Documenti  Scaricati  script.sh
```

**Opzioni più usate:** 
*  `-l`: mostra permessi, proprietario, gruppo, dimensione e data di modifica;
*  `-la`: mostra anche i file nascosti;
*  `-r`: inverte l'ordinamento;
*  `-t`: ordina per data di modifica;
*  `-S`: ordina per dimensione;
*  `-lh`: mostra i file in dimensioni leggibile dall'uomo;
*  `-lah`: mostra i dettagli e i file nascosti;
*  `-ld nomecartella`: mostra dettagli della dir (non del contenuto).

```bash
ls -la /home/mario
#Output: drwxr-xr-x 5 mario mario 4096 dic 30 09:10 .
#        drwxr-xr-x 4 root  root  4096 nov 10 18:00 ..
#        -rw------- 1 mario mario  812 dic 28 21:15 .bash_history
```
**In ambito sicurezza:** `ls -la` mostra anche i file nascosti e i permessi di lettura, scrittura ed esecuzione: aiuta a scoprire file sospetti o accessibili a troppi utenti.
