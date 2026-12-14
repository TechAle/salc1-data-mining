# salc1-data-mining

Estrazione e analisi di circa **600 GB** di dati di un server Minecraft anarchy: file di regione, chunk, kill, morti e sessioni di gioco. I dati non stanno in memoria, quindi tutto è elaborato a blocchi.

Il progetto nasce da una domanda semplice: cosa si può imparare da un server guardando i suoi file? Le risposte sono nei notebook: chi uccide di più, dove si muore, quanto tempo si passa online, quali chunk sono stati generati.

## Cosa c'è dentro

| Cartella | Cosa contiene |
|---|---|
| `data/` | I dati grezzi. Non sono inclusi nel repository: ci sono solo i `readme.md` che spiegano cosa metterci. |
| `notebooks/chunks/` | Decompressione e analisi dei file di regione (`.mca`), con strumenti in C per leggere i chunk compressi con zlib. |
| `notebooks/kill_and_death/` | Analisi di kill e morti: classifiche, armi usate, mappa di calore delle morti vicino allo spawn. |
| `notebooks/session_analysis/` | Tempo di gioco, tempo AFK, morti per giocatore, protezione del core. |
| `notebooks/map_to_png/` | Conversione della mappa del server in un'immagine, con uno script Perl. |
| `notebooks/tps/` | Estrazione dei tick per secondo dai log. |
| `results/` | I grafici prodotti: classifiche, heatmap, tempi. |

## Requisiti

- Python 3.9 o superiore
- Le librerie elencate in `requirements.txt`:

  ```bash
  pip install -r requirements.txt
  ```

- Per la parte sui chunk: un compilatore C (`gcc` o `clang`) e `zlib`.
- Per la mappa in PNG: Perl con il modulo `GD`.

## Come si usa

Il progetto è una raccolta di notebook, non un'applicazione con un comando unico. Il flusso è questo:

1. **Mettere i dati** nelle cartelle sotto `data/`, seguendo i `readme.md` presenti (sessioni, kill, chunk, mondi).
2. **Trasformare i dati in pickle**, dove serve, con i notebook in `notebooks/session_analysis/` e `notebooks/tps/`: i file di partenza sono grandi e i pickle si caricano molto più in fretta.
3. **Aprire il notebook dell'analisi** che interessa e farlo girare dall'inizio:

   ```bash
   jupyter notebook
   ```

   I percorsi nei notebook sono relativi alla cartella `notebooks/`, quindi vanno aperti da lì.
4. **Guardare i risultati** in `results/` o direttamente nel notebook.

Per la parte sui chunk, i programmi C stanno nelle sottocartelle di `notebooks/chunks/` e hanno il loro `readme` o `Makefile`.

## Cosa non funziona (e perché)

Lo dico perché chi prova a farlo girare non perda tempo:

- **I dati non ci sono.** Il repository contiene solo la struttura e i risultati. Senza i file originali i notebook non girano: servono i log del server e i file di regione.
- **`main.py` è un segnaposto.** Doveva diventare il programma che visualizza tutto, e non è mai stato scritto.
- **Alcuni percorsi sono assoluti o legati alla mia macchina.** Nei notebook più vecchi ci sono percorsi e comandi scritti per il mio setup; vanno adattati.
- **`requirements.txt` era vuoto**, ora elenca le librerie usate.

## Risultati

I grafici sono in `results/`:

- `kills/heatMap.png`: dove si muore, intorno allo spawn.
- `kills/top5killers.png`, `top5victims.png`, `top5items.png`, `top5spawn.png`.
- `session/totalTime/`, `session/afk_time/`, `session/deaths/`, `session/mob_kills/`: classifiche per giocatore.

## Crediti

Autore: Alessandro Condello (TechAle).

I dati appartengono a SalC1: il repository contiene il codice di analisi, non i dati del server.

## Licenza

Nessuna licenza esplicita: il codice è pubblicato per consultazione.
