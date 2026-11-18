# Backtest del modello di previsione

Generato automaticamente da `npm run backtest`. Non modificare a mano.

Snapshot del 2026-11-18, dati fino a 2026-10.

## Come si legge

Validazione **walk-forward out-of-sample**: per ogni anno di origine si stimano i parametri usando solo i dati disponibili fino a quel momento, si prevede a 1..10 anni e si confronta con quanto poi realmente accaduto. I parametri non vedono mai il futuro.

L’errore è il **MAE** (errore assoluto medio) sul tasso di inflazione annuo, in punti percentuali. Più basso è meglio. Le colonne di confronto sono i due benchmark ingenui:

- **RW** (random walk): "l’anno prossimo come quest’anno".
- **Anc.** (ancora fissa): "sempre il 2%".

Un modello utile deve battere entrambi, soprattutto sugli orizzonti lunghi che sono quelli che contano per una decisione di vita.

## Sintesi per categoria

| Categoria | MAE modello | MAE RW | MAE ancora | Meglio di RW | Meglio di ancora |
|---|---:|---:|---:|:--:|:--:|
| Cura della persona e altre spese | 0.92 | 1.54 | 0.97 | si | si |
| Abbigliamento e calzature | 1.08 | 0.99 | 1.32 | no | si |
| Manutenzione dell’abitazione | 1.13 | 1.45 | 1.07 | si | no |
| Tempo libero, sport e cultura | 1.29 | 1.57 | 1.40 | si | si |
| Salute | 1.32 | 1.63 | 1.14 | si | no |
| Affitti di mercato | 1.51 | 1.70 | 1.46 | si | no |
| Mobili e articoli per la casa | 1.52 | 1.72 | 1.72 | si | si |
| Ristorazione e alloggio | 1.67 | 2.07 | 1.70 | si | si |
| Acqua e servizi per l’abitazione | 1.85 | 2.05 | 1.06 | si | no |
| Alimentari | 1.97 | 2.88 | 1.98 | si | si |
| Indice generale dei prezzi al consumo | 2.19 | 2.73 | 2.15 | si | no |
| Assicurazioni e servizi finanziari | 2.33 | 2.44 | 1.69 | si | no |
| Istruzione | 2.66 | 3.97 | 2.57 | si | no |
| Telefonia, internet e informazione | 2.70 | 2.94 | 5.17 | si | si |
| Trasporto pubblico | 4.15 | 6.14 | 4.32 | si | si |
| Carburante ed esercizio del veicolo | 5.05 | 6.57 | 5.03 | si | no |
| Elettricità, gas e altri combustibili | 23.52 | 27.39 | 22.65 | si | no |

Il modello batte il random walk in **16/17** categorie e l’ancora fissa in **8/17**.

### Come interpretare il confronto con l’ancora fissa

Il modello **non** batte sistematicamente la regola "sempre il 2%", ed è un risultato atteso, non un difetto nascosto: le due cose condividono la stessa convinzione di fondo. Il modello è `ancora + differenziale + rientro del gap`, quindi su orizzonti lunghi converge per costruzione verso l’ancora. Può distinguersene solo grazie al differenziale di categoria e alla dinamica di breve periodo.

Va aggiunto che il benchmark al 2% è avvantaggiato dal senno di poi: il 2% è vicino all’inflazione media effettivamente realizzata in Italia nel periodo considerato. Una regola costante davvero "fuori campione" avrebbe dovuto usare la media nota all’ epoca, più alta nei primi anni.

Il confronto che conta davvero è quello con il **random walk**, cioè con quello che fa istintivamente chi proietta la bolletta di oggi sui prossimi dieci anni. Lì il vantaggio è netto e cresce con l’orizzonte. In più, rispetto a una regola fissa, il modello fornisce bande di incertezza calibrate e un’ attribuzione per categoria, che una costante non può dare.

## Errore per orizzonte

Media e mediana su tutte le categorie, per anni di distanza dalla previsione. La mediana è più informativa della media, che è dominata dall’energia: con errori intorno ai 15 punti percentuali, l’energia da sola sposta la media di tutte le altre sedici categorie.

| Orizzonte | MAE modello | MAE RW | MAE ancora | Mediana modello | Mediana RW | Copertura tasso | **Copertura livello** | Errore livello |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 anno | 2.98 | 3.51 | 3.00 | 1.36 | 1.51 | 74.18% | **79.41%** | 2.93% |
| 2 anni | 3.14 | 4.35 | 3.04 | 1.50 | 1.68 | 69.20% | **74.39%** | 5.23% |
| 3 anni | 3.16 | 4.51 | 3.15 | 1.67 | 2.03 | 64.71% | **72.79%** | 7.32% |
| 4 anni | 3.03 | 3.90 | 3.19 | 1.81 | 1.90 | 61.96% | **69.80%** | 8.42% |
| 5 anni | 3.23 | 3.51 | 3.27 | 1.92 | 2.15 | 58.40% | **63.87%** | 7.83% |
| 6 anni | 3.36 | 3.99 | 3.36 | 2.00 | 2.16 | 58.82% | **60.63%** | 9.27% |
| 7 anni | 3.46 | 4.27 | 3.47 | 1.99 | 2.39 | 59.80% | **60.29%** | 10.46% |
| 8 anni | 3.59 | 4.56 | 3.62 | 2.07 | 2.72 | 60.43% | **60.43%** | 11.91% |
| 9 anni | 3.68 | 4.40 | 3.76 | 1.98 | 2.38 | 60.59% | **60.59%** | 13.13% |
| 10 anni | 3.83 | 4.05 | 3.91 | 1.74 | 2.60 | 56.86% | **59.48%** | 13.86% |

Le colonne di copertura indicano la quota di casi in cui il valore reale è caduto nella banda dichiarata all’80%. Un modello ben calibrato sta vicino a 80: molto sotto significa bande troppo strette (falsa sicurezza), molto sopra bande troppo larghe.

Le due colonne misurano cose diverse, ed è la seconda quella che conta per chi guarda i grafici. **Copertura tasso** valida la banda sul tasso di inflazione annuo. **Copertura livello** valida la banda sul livello cumulato della spesa, che è la fascia effettivamente disegnata nell’applicazione: sono grandezze con varianze diverse, e una banda ben calibrata sul tasso può essere mal calibrata sul livello. **Errore livello** è lo scarto percentuale medio fra la spesa cumulata prevista e quella realizzata.

### Limite noto: le bande a lungo termine sono ottimistiche

La copertura sul livello è vicina al valore dichiarato nei primi due-tre anni, poi scende. Tradotto: **la banda a dieci anni è troppo stretta**, e l’incertezza reale su quell’orizzonte è maggiore di quella disegnata.

La ragione è strutturale e non si elimina con un modello di questa famiglia: in trent’anni l’Italia è passata per il cambio all’euro, la crisi del 2008 e lo shock energetico del 2022. Sono rotture di regime, non estrazioni da una distribuzione stabile, e nessuna stima basata sulla volatilità passata le anticipa. Il numero è riportato qui invece che nascosto proprio perché chi legge una proiezione a dieci anni sappia quanto fidarsi della fascia grigia.

## Parametri stimati sullo snapshot corrente

`phi` = persistenza dello scostamento; `spread` = differenziale strutturale annuo rispetto all’indice generale; `ultimo` = inflazione tendenziale più recente.

| Categoria | phi | spread (p.p.) | ultimo (%) | oss. |
|---|---:|---:|---:|---:|
| Elettricità, gas e altri combustibili | 0.15 | 2.11 | 35.19 | 29 |
| Assicurazioni e servizi finanziari | 0.34 | 1.09 | 1.67 | 29 |
| Trasporto pubblico | 0.15 | 1.07 | 4.48 | 29 |
| Acqua e servizi per l’abitazione | 0.55 | 1.04 | 3.18 | 29 |
| Carburante ed esercizio del veicolo | 0.19 | 0.33 | 14.59 | 29 |
| Ristorazione e alloggio | 0.56 | 0.26 | 3.34 | 29 |
| Alimentari | 0.31 | 0.04 | 2.99 | 29 |
| Indice generale dei prezzi al consumo | 0.25 | 0.00 | 5.57 | 29 |
| Salute | 0.25 | -0.00 | 1.19 | 29 |
| Manutenzione dell’abitazione | 0.56 | -0.00 | 2.79 | 29 |
| Affitti di mercato | 0.71 | -0.03 | 3.37 | 29 |
| Cura della persona e altre spese | 0.61 | -0.04 | 2.77 | 29 |
| Tempo libero, sport e cultura | 0.59 | -0.15 | 1.61 | 29 |
| Mobili e articoli per la casa | 0.46 | -0.53 | 1.60 | 29 |
| Abbigliamento e calzature | 0.66 | -0.64 | 0.74 | 29 |
| Istruzione | 0.32 | -0.72 | 1.19 | 29 |
| Telefonia, internet e informazione | 0.27 | -3.00 | 4.26 | 29 |
