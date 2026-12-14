---
name: SalC1 Data Mining
tagline: 600 GB di dati grezzi, elaborati a blocchi
description: Pipeline di estrazione e analisi su 600 GB di dati binari, dalla decompressione dei chunk in C ai grafici con pandas, NumPy e matplotlib. Il vincolo era non caricarli mai in memoria.
highlight: 600 GB · C e Python · KDE
stack:
  linguaggi: [Python, C]
  dati: [pandas, NumPy, matplotlib]
types: [tool, data-analysis]
priority: 2
status: finished
start_date: 2020-09
end_date: 2021-03
---

Seicento gigabyte di dati grezzi, da leggere senza caricarli in memoria: è questo il vincolo che ha deciso l'architettura del progetto.

## Contesto

Un server Minecraft anarchy è un posto dove i dati si accumulano per anni: file di regione con i mondi, log delle sessioni, kill, morti, chat. Sono dati grezzi, in formati che nessuno ha pensato per essere analizzati: binari compressi, righe di log, identificativi.

Volevo rispondere a domande concrete: chi uccide di più, dove si muore, quanto tempo si passa davvero online, quali zone del mondo sono state generate. Il progetto è la pipeline che porta da quei file ai grafici. I dati grezzi appartengono al proprietario del server e non sono pubblicati: nel repository ci sono il codice che li elabora e i risultati.

## Il mio ruolo

Progetto personale, interamente mio: la decompressione e l'analisi dei file di regione, l'estrazione dei dati, i notebook di analisi e i grafici.

## Screenshot

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/TechAle/salc1-data-mining/master/results/kills/heatMap.png" alt="Mappa di calore delle morti intorno allo spawn" width="300"></td>
    <td><img src="https://raw.githubusercontent.com/TechAle/salc1-data-mining/master/results/kills/top5killers.png" alt="Classifica dei giocatori con più kill" width="430"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="https://raw.githubusercontent.com/TechAle/salc1-data-mining/master/results/session/totalTime/top5TotalTimeAll.png" alt="Classifica del tempo di gioco totale" width="600"></td>
  </tr>
</table>

**Cosa mostrano i grafici**

- **Mappa di calore**: la densità delle morti in un'area di 200 blocchi per lato intorno allo spawn (il punto di partenza della mappa). Più il colore è caldo, più morti ci sono in quella zona.
- **Top 5 killer**: per i primi cinque giocatori, la percentuale di uccisioni sul totale registrato. La barra è la percentuale, il numero accanto la ripete.
- **Tempo di gioco totale**: i minuti passati online dai primi cinque giocatori, con la percentuale sul tempo complessivo di tutti gli utenti.

## Cosa fa

- **Legge i file di regione**: i `.mca` di Minecraft contengono chunk compressi con zlib. I programmi in C li aprono, contano i chunk e misurano quanto occupano.
- **Estrae kill e morti**: da tabelle e log, con arma, uccisore, vittima e coordinate della morte.
- **Analizza le sessioni**: tempo di gioco, tempo AFK, morti per giocatore, protezione del core.
- **Costruisce le classifiche**: i primi cinque per kill, morti, tempo totale, tempo AFK, mob uccisi.
- **Disegna la mappa di calore**: densità delle morti intorno allo spawn, con una stima di densità (KDE, una funzione che misura quanto sono concentrati i punti) invece di un semplice conteggio.
- **Converte la mappa in immagine**: i colori dei blocchi diventano un PNG, con uno script Perl che riproduce la palette del gioco.
- **Risolve gli identificativi**: da UUID a nome utente, con un dizionario salvato su file.

## Architettura

Quattro strati. I **dati grezzi** stanno in `data/`, divisi per tipo. Gli **strumenti di estrazione** sono in C per la parte sui chunk (leggere e decomprimere migliaia di file compressi in Python sarebbe stato lentissimo) e in Python per il resto. Le **tabelle intermedie** sono in pickle, così le analisi non rileggono i file originali a ogni esecuzione. I **notebook** fanno l'analisi: pandas per le aggregazioni, NumPy per gli array, matplotlib e scipy per i grafici e la densità.

## La scala

Il totale dei dati era di circa **600 GB**, tra file di regione, log delle sessioni e tabelle di kill. Non è un numero che si può caricare in un DataFrame: la memoria si esaurisce prima, e anche solo aprire un file di regione intero non è gratis.

Da lì sono nate tutte le scelte:

- **Elaborazione a blocchi**: si legge un pezzo, si estrae solo quello che serve, si passa al successivo. Il file originale non viene mai tenuto in memoria per intero.
- **C per la decompressione**: migliaia di blocchi zlib da decomprimere uno per uno, in un ciclo stretto. In Python lo stesso lavoro richiedeva ordini di grandezza in più.
- **Solo i risultati diventano tabelle**: da 600 GB di dati grezzi escono poche decine di megabyte di righe aggregate, ed è quello che pandas carica.
- **Pickle per non ricominciare**: le tabelle intermedie sono salvate, così un'analisi non rilegge i dati originali ogni volta.

## Il progetto in numeri

- **10 notebook** di analisi, ognuno su una domanda.
- **16 grafici** prodotti, divisi tra kill, sessioni e tempi.
- **6 aree di analisi**: chunk, kill e morti, sessioni, mappa, tick per secondo, identificativi.

## Cosa è emerso

Tre risultati che raccontano il dataset meglio di qualsiasi descrizione.

- **Le morti si concentrano vicino allo spawn.** La mappa di calore su un'area di 200 blocchi mostra una sola zona calda al centro: il resto è quasi vuoto.
- **Nessuno domina le kill.** Il primo giocatore ha il 4,3% delle uccisioni, il secondo il 3,9%, il terzo il 2%: una distribuzione piatta, non una classifica con un leader.
- **La scala si vede dai numeri.** Il giocatore con più tempo online ha circa 81.700 minuti, più di 1.300 ore, e vale meno dell'1% del tempo totale registrato. Un singolo record enorme in un dataset molto più grande di lui.

## Perché è interessante

**Il formato è il problema.** Un file di regione è un contenitore binario con offset, lunghezze e blocchi zlib: prima di poter fare una media bisogna saperlo leggere. Ho scritto i programmi in C per questo, e la parte in Python comincia solo quando i dati sono già tabelle.

**La pulizia dei dati è metà del lavoro.** Le coordinate grezze includono valori fuori scala, righe senza arma o senza uccisore, giocatori con nomi duplicati. Ogni grafico nei risultati nasce da un filtro esplicito: niente `dropna` messo lì per far sparire il problema.

**La densità invece del conteggio.** Una mappa di calore delle morti fatta contando i punti in una griglia dipende dalla dimensione della griglia; con una stima di densità il risultato è più onesto, e si vedono le zone dove si muore davvero.

**Pickle per poter lavorare.** Il passaggio da CSV a pickle non è un vezzo: senza, ogni notebook avrebbe ricaricato centinaia di megabyte prima di stampare un grafico.

## Scelte tecniche

- **C per i chunk**: decomprimere migliaia di blocchi zlib in Python richiede troppo tempo e memoria; il C fa quel lavoro e restituisce solo i numeri che servono.
- **Pickle invece di CSV per i dati intermedi**: caricamento molto più rapido e tipi preservati, a costo di un formato non leggibile a occhio.
- **pandas per le tabelle, NumPy per la geometria**: le classifiche sono raggruppamenti, la mappa è un array su griglia, e tenerli separati evita di convertire coordinate in DataFrame a ogni passo.
- **KDE per la mappa di calore**: `scipy.stats.gaussian_kde` su una griglia, invece di contare i punti in celle fisse.
- **Notebook separati per domanda**: chunk, kill, sessioni, mappa. Ogni notebook si può leggere da solo, dall'inizio alla fine.

## Stato e limiti

Progetto concluso: le analisi sono quelle che volevo fare, e i risultati sono nel repository.

I limiti, e sono reali: **i dati non sono inclusi**, perché appartengono al proprietario del server, quindi i notebook non girano senza i file originali; `main.py` è rimasto un segnaposto per una visualizzazione unica che non ho mai scritto; alcuni percorsi nei notebook sono legati alla mia macchina; e non c'è un test, perché ogni analisi era una verifica a sé.
