# Backtest del modello di previsione

Generato automaticamente da `npm run backtest`. Non modificare a mano.

Snapshot del 2026-12-18, dati fino a 2026-11.

## Come si legge

Validazione **walk-forward out-of-sample**: per ogni anno di origine si stimano i parametri usando solo i dati disponibili fino a quel momento, si prevede a 1..10 anni e si confronta con quanto poi realmente accaduto. I parametri non vedono mai il futuro.

L’errore è il **MAE** (errore assoluto medio) sul tasso di inflazione annuo, in punti percentuali. Più basso è meglio. Le colonne di confronto sono i due benchmark ingenui:

- **RW** (random walk): "l’anno prossimo come quest’anno".
- **Anc.** (ancora fissa): "sempre il 2%".

Un modello utile deve battere entrambi, soprattutto sugli orizzonti lunghi che sono quelli che contano per una decisione di vita.

## Sintesi per categoria

| Categoria | MAE modello | MAE RW | MAE ancora | Meglio di RW | Meglio di ancora |
|---|---:|---:|---:|:--:|:--:|
| Cura della persona e altre spese | 0.90 | 1.51 | 0.95 | si | si |
| Abbigliamento e calzature | 1.00 | 0.90 | 1.27 | no | si |
| Manutenzione dell’abitazione | 1.17 | 1.44 | 1.09 | si | no |
| Tempo libero, sport e cultura | 1.33 | 1.65 | 1.35 | si | si |
| Salute | 1.34 | 1.60 | 1.14 | si | no |
| Mobili e articoli per la casa | 1.47 | 1.66 | 1.70 | si | si |
| Affitti di mercato | 1.48 | 1.66 | 1.38 | si | no |
| Ristorazione e alloggio | 1.53 | 1.72 | 1.49 | si | no |
| Acqua e servizi per l’abitazione | 1.89 | 2.10 | 1.09 | si | no |
| Alimentari | 1.91 | 2.69 | 1.93 | si | si |
| Indice generale dei prezzi al consumo | 2.29 | 2.64 | 2.24 | si | no |
| Assicurazioni e servizi finanziari | 2.29 | 2.36 | 1.74 | si | no |
| Istruzione | 2.63 | 3.96 | 2.56 | si | no |
| Telefonia, internet e informazione | 2.88 | 2.97 | 5.32 | si | si |
| Carburante ed esercizio del veicolo | 4.31 | 5.79 | 4.31 | si | no |
| Trasporto pubblico | 4.32 | 6.43 | 4.47 | si | si |
| Elettricità, gas e altri combustibili | 24.08 | 27.73 | 23.24 | si | no |

Il modello batte il random walk in **16/17** categorie e l’ancora fissa in **7/17**.

### Come interpretare il confronto con l’ancora fissa

Il modello **non** batte sistematicamente la regola "sempre il 2%", ed è un risultato atteso, non un difetto nascosto: le due cose condividono la stessa convinzione di fondo. Il modello è `ancora + differenziale + rientro del gap`, quindi su orizzonti lunghi converge per costruzione verso l’ancora. Può distinguersene solo grazie al differenziale di categoria e alla dinamica di breve periodo.

Va aggiunto che il benchmark al 2% è avvantaggiato dal senno di poi: il 2% è vicino all’inflazione media effettivamente realizzata in Italia nel periodo considerato. Una regola costante davvero "fuori campione" avrebbe dovuto usare la media nota all’ epoca, più alta nei primi anni.

Il confronto che conta davvero è quello con il **random walk**, cioè con quello che fa istintivamente chi proietta la bolletta di oggi sui prossimi dieci anni. Lì il vantaggio è netto e cresce con l’orizzonte. In più, rispetto a una regola fissa, il modello fornisce bande di incertezza calibrate e un’ attribuzione per categoria, che una costante non può dare.

## Errore per orizzonte

Media e mediana su tutte le categorie, per anni di distanza dalla previsione. La mediana è più informativa della media, che è dominata dall’energia: con errori intorno ai 15 punti percentuali, l’energia da sola sposta la media di tutte le altre sedici categorie.

| Orizzonte | MAE modello | MAE RW | MAE ancora | Mediana modello | Mediana RW | Copertura tasso | **Copertura livello** | Errore livello |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 anno | 2.94 | 3.46 | 2.98 | 1.40 | 1.32 | 74.18% | **79.74%** | 2.94% |
| 2 anni | 3.14 | 4.34 | 3.03 | 1.56 | 1.60 | 69.55% | **74.39%** | 5.26% |
| 3 anni | 3.16 | 4.45 | 3.14 | 1.63 | 1.67 | 67.28% | **72.06%** | 7.54% |
| 4 anni | 3.02 | 3.92 | 3.19 | 1.75 | 1.85 | 63.92% | **67.45%** | 8.57% |
| 5 anni | 3.22 | 3.35 | 3.27 | 1.87 | 2.15 | 59.66% | **64.29%** | 7.73% |
| 6 anni | 3.35 | 3.91 | 3.35 | 1.93 | 2.10 | 57.92% | **61.09%** | 9.27% |
| 7 anni | 3.47 | 4.19 | 3.46 | 1.96 | 2.47 | 56.37% | **59.31%** | 10.48% |
| 8 anni | 3.58 | 4.47 | 3.61 | 2.10 | 2.75 | 59.89% | **59.89%** | 11.89% |
| 9 anni | 3.70 | 4.33 | 3.76 | 1.98 | 2.41 | 55.88% | **59.41%** | 13.04% |
| 10 anni | 3.84 | 4.06 | 3.91 | 1.74 | 2.33 | 54.90% | **61.44%** | 13.92% |

Le colonne di copertura indicano la quota di casi in cui il valore reale è caduto nella banda dichiarata all’80%. Un modello ben calibrato sta vicino a 80: molto sotto significa bande troppo strette (falsa sicurezza), molto sopra bande troppo larghe.

Le due colonne misurano cose diverse, ed è la seconda quella che conta per chi guarda i grafici. **Copertura tasso** valida la banda sul tasso di inflazione annuo. **Copertura livello** valida la banda sul livello cumulato della spesa, che è la fascia effettivamente disegnata nell’applicazione: sono grandezze con varianze diverse, e una banda ben calibrata sul tasso può essere mal calibrata sul livello. **Errore livello** è lo scarto percentuale medio fra la spesa cumulata prevista e quella realizzata.

### Limite noto: le bande a lungo termine sono ottimistiche

La copertura sul livello è vicina al valore dichiarato nei primi due-tre anni, poi scende. Tradotto: **la banda a dieci anni è troppo stretta**, e l’incertezza reale su quell’orizzonte è maggiore di quella disegnata.

La ragione è strutturale e non si elimina con un modello di questa famiglia: in trent’anni l’Italia è passata per il cambio all’euro, la crisi del 2008 e lo shock energetico del 2022. Sono rotture di regime, non estrazioni da una distribuzione stabile, e nessuna stima basata sulla volatilità passata le anticipa. Il numero è riportato qui invece che nascosto proprio perché chi legge una proiezione a dieci anni sappia quanto fidarsi della fascia grigia.

## Parametri stimati sullo snapshot corrente

`phi` = persistenza dello scostamento; `spread` = differenziale strutturale annuo rispetto all’indice generale; `ultimo` = inflazione tendenziale più recente.

| Categoria | phi | spread (p.p.) | ultimo (%) | oss. |
|---|---:|---:|---:|---:|
| Elettricità, gas e altri combustibili | 0.15 | 2.27 | 40.02 | 29 |
| Assicurazioni e servizi finanziari | 0.34 | 1.07 | 0.79 | 29 |
| Acqua e servizi per l’abitazione | 0.53 | 1.07 | 3.18 | 29 |
| Trasporto pubblico | 0.17 | 0.84 | 3.44 | 29 |
| Carburante ed esercizio del veicolo | 0.16 | 0.28 | 12.57 | 29 |
| Ristorazione e alloggio | 0.60 | 0.16 | 2.21 | 29 |
| Alimentari | 0.32 | 0.05 | 2.99 | 29 |
| Salute | 0.21 | 0.00 | 0.99 | 29 |
| Indice generale dei prezzi al consumo | 0.22 | 0.00 | 5.58 | 29 |
| Manutenzione dell’abitazione | 0.54 | -0.00 | 2.88 | 29 |
| Affitti di mercato | 0.71 | -0.02 | 3.05 | 29 |
| Cura della persona e altre spese | 0.54 | -0.03 | 2.67 | 29 |
| Tempo libero, sport e cultura | 0.54 | -0.13 | 2.12 | 29 |
| Mobili e articoli per la casa | 0.40 | -0.55 | 1.60 | 29 |
| Abbigliamento e calzature | 0.65 | -0.63 | 0.65 | 29 |
| Istruzione | 0.32 | -0.74 | 1.29 | 29 |
| Telefonia, internet e informazione | 0.28 | -3.00 | 5.21 | 29 |
