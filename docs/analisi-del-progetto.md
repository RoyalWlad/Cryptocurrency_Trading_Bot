# Analisi di questo repository (26 dicembre 2026)

Come è stata fatta: sono stati letti tutti i file, i due script sono stati eseguiti davvero in un
ambiente di prova (Python 3.13) e un numero del README è stato confrontato con i dati pubblici di
Binance. Dove una cosa non è stata verificata, è scritto.

## In breve

- Questo repository **non contiene un bot funzionante**. È la copia (fork) di una vetrina di un altro
  autore: un README e due script di esempio. Il README stesso dice che il codice è una versione
  semplificata «non pensata per essere usata direttamente» (`readme.md`, righe 38–39).
- **La strategia non c'è.** In `Backtests/scalping_strategy.py` le cinque funzioni che decidono quando
  e quanto comprare o vendere sono vuote (righe 96–129). Eseguito sul suo periodo completo
  (2 gennaio – 29 giugno 2021, 257.157 barre da un minuto): **0 ordini**, capitale finale 1000,0.
- I risultati del README (+54,49%, 1289 ordini, indice di Sharpe sopra 2) **non si possono riprodurre**
  con questo codice. Sono affermazioni dell'autore originale: qui restano [non verificate].
- L'unica cosa riproducibile è il confronto «compra e tieni»: `Backtests/buy_and_hold.py`, con i dati
  giusti e la data di inizio portata al 2 gennaio 2021, stampa `ROI: 22.01`, come nel README.
- Mancano: i dati (database SQLite), la rete neurale con i suoi pesi, l'elenco delle dipendenze,
  i test, la licenza.

## Che cosa succede eseguendo gli script così come sono

| Script | Risultato |
|---|---|
| `Backtests/scalping_strategy.py` | Si ferma subito: `sqlite3.OperationalError: no such table: BTCUSDT` (cerca `Historical_Data.db`, che non è nel repository). |
| `Backtests/buy_and_hold.py` | Si ferma subito: non trova il database, che ha un percorso fisso **fuori** dal repository (righe 78–79). |

Per farli partire servono: `backtrader 1.9.78.123`, `pandas`, `numpy`, `matplotlib` (provati su
Python 3.13) e un database SQLite con una tabella `BTCUSDT` fatta di barre da un minuto. I dati si
possono scaricare gratis da `https://data-api.binance.vision/api/v3/klines` (provato).

## Difetti trovati nel codice

- `scalping_strategy.py`, riga 145: legge la colonna `datetime`, ma la query la chiama `dateTime`:
  con un database fatto come dice la query, lo script si ferma con un errore.
- `scalping_strategy.py`, righe 88 e 94: `self.buy(target=...)` e `self.sell(target=...)` non
  impostano la quantità dell'ordine (l'argomento giusto è un altro): anche riempiendo le funzioni
  vuote, gli ordini non avrebbero la dimensione voluta.
- `buy_and_hold.py`, righe 59 e 71: la classe usa variabili create fuori da essa (`commission`,
  `cerebro`): funziona solo se il file è lanciato direttamente.
- Entrambi: convertono in numeri solo alcune colonne; chiamano sempre `cerebro.plot()`, che su una
  macchina senza schermo fa terminare lo script con un errore; importano `numpy` senza usarlo.
- Nessun file con le dipendenze, nessuna istruzione per l'uso, nessun test.

## Sui numeri del README

Anche presi per veri, non dimostrano che la strategia funzioni: riguardano un solo titolo e un solo
periodo di sei mesi, senza una prova su dati mai visti prima; la commissione considerata è lo 0,1%
per ordine e non c'è nessuna stima dello slippage (la differenza tra il prezzo atteso e quello
ottenuto); il README stesso dichiara una perdita massima del 33,78% (riga 318).

## Licenza

Nel repository non c'è un file di licenza. In questi casi i diritti restano all'autore originale:
tenere la copia su GitHub è permesso, ma riusare codice, testi o grafici in un prodotto richiede il
suo permesso. (Non è un parere legale.) La libreria `backtrader` usata dagli script ha licenza GPL-3.0.

## Se un giorno vorrai costruire davvero un bot

1. Scrivere una strategia propria, semplice e con i test, invece di partire da questi script.
2. Provarla su dati mai usati per sceglierne i parametri, con commissioni e slippage dichiarati.
3. Solo dopo, farla girare con soldi finti (la «testnet» di Binance) per alcune settimane.
4. Mai chiavi con permesso di prelievo; mai soldi veri prima dei tre passi precedenti.
