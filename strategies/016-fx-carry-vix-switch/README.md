<div align="center">

# Strategy 16 · Currency carry with a panic switch

**216 Quant Books · Episode 17** · Book 2 · Paul Söderlind, *Lecture Notes in Empirical Asset Pricing* (2023)

**[📖 Full episode on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-17-currency)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2133523987212947508)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The idea

The carry trade borrows in low-rate currencies and lends in high-rate ones. It pays a little most of the time and then gives back years of gains in a few weeks. In a paper with Christiansen and Ranaldo that his notes cite in the section on regime models, Söderlind shows why: the carry's exposure to the stock market is small in calm times and jumps when markets get volatile.

If the risk arrives with the volatility, step aside when volatility is high. The book doesn't test that as a strategy. We did, on six major currencies against the dollar.

![The switch halves the fall, and the gain over T-bills](img/01_curvas.png)

## How it plays

| | |
|---|---|
| **Universe** | Australian and New Zealand dollars, pound, euro, yen and Swiss franc, each against the US dollar |
| **Carry return** | Daily exchange-rate move plus the 3-month interest-rate gap with the dollar, using the previous month's rates (they are published late) |
| **Position** | Long the 2 currencies with the highest rate gap, short the 2 with the lowest, 25% of capital each |
| **Switch** | If the VIX closes the month above its 80th percentile since 1990, everything goes to cash the next month |
| **Rebalance** | Monthly, at the last close of the month, fixed weights during the month |
| **Costs** | 10 bp per side, no leverage beyond the long-short book |
| **Sample** | June 2002 (when the yen rates start) to December 2025, plus 2026 as unseen data |

The pairs barely change: long the New Zealand dollar in 95% of the months it traded and the Australian dollar in 85%, short the Swiss franc in all of them, with the yen or the euro as the second short. The switch sat out 58 of 283 months (20%): most of late 2008 and 2009, nine months of 2020 and much of 2022. 69 trades in 23 years.

## The record

| | Sharpe | CAGR | Vol | Max DD | Calmar | 2026 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **Carry with the VIX switch** | **0.19** | **2.3%** | **4.3%** | **−10.4%** | **0.23** | **5.3%** |
| Carry, always on | 0.25 | 3.0% | 5.8% | −21.3% | 0.14 | 6.6% |
| Switch on SPY's own volatility | 0.17 | 2.3% | 4.4% | −14.4% | 0.16 | 6.6% |
| Long Aussie dollar only | 0.14 | 2.6% | 12.3% | −40.6% | 0.06 | 6.0% |
| T-bills only | – | 1.6% | 0.1% | 0.0% | – | 3.0% |

<sub>June 2002 to December 2025, same engine and costs for every line. 2026 is the return from January to 23 October, the last day with all six exchange rates. Calmar = CAGR / |max drawdown|. Sharpe over the T-bill rate.</sub>

## Is the book right?

Split the months of the always-on carry into calm ones and stressed ones (the months the switch would sit out). In stressed months the carry's correlation with the S&P 500 goes from 0.43 to 0.71 and its volatility from 4.3% to 7.1% a year: the book is right about the risk. But those months also paid more, 2.9% a year above T-bills against 1.0%, and two in three ended positive. The rebound after a panic comes while the VIX is still high: in 2009 the carry made 14% above T-bills, and the switch was out for 11 of the 12 months.

![Calm and stressed months](img/02_regimen.png)

## Where it helps and where it hurts

In 2008 it lost 5.7% above T-bills against 17.4% for the always-on carry, and its worst fall is half as deep.

![Drawdowns](img/03_caidas.png)

Then it misses the recovery: 2.7% against 14.1% in 2009, 5.3% against 10.5% in 2003. It beat the always-on carry in 2 of 24 years (2008 and 2022), lost in 11 and matched it in the rest. Its own worst fall came in a calm stretch, April 2013 to August 2015, with the switch on.

Underneath, the carry itself stopped paying. From 2005 to 2008 the two long currencies paid about 6 points more than the two short ones; from 2009 to 2022, between 1 and 3.7 points. In those years the carry stayed within a few points of T-bills either way.

![Year by year, above T-bills](img/04_anios.png)

## The honest comparison

Without its switch the same carry has a Sharpe of 0.25 against 0.19: the switch takes away more return than it saves. Switching on SPY's own recent volatility gives 0.17; a gradual switch that scales down as the VIX rises (the book's logistic transition) gives 0.20. Across the nine combinations of threshold (70th, 80th or 90th percentile) and currencies per side (one to three), the Sharpe runs from 0.07 to 0.25, and the best is the one that switches off least.

Keep the same number of months off but move them to random dates: the typical version has a Sharpe of 0.19, and **about half do at least as well as the rule**. For reference, holding the Australian dollar alone earned 2.6% a year with a Sharpe of 0.14 and a fall of −41%.

![Against leaving it on and random dates](img/05_comparacion.png)

## What the engine checked

YGGDRASIL runs the same 58 checks on every strategy, and every variant we looked at counts against it: 17 attempts here.

![Checks by block](img/06_motor.png)

**Where it does well**
- **The data and the code are clean.** Integrity, sample size, operational limits and the return series all pass.
- **Small falls.** Worst month −3.5% (August 2007), worst quarter −5.0%, worst fall −10%.
- **Independent of stocks.** Correlation with the S&P 500 of 0.19, beta 0.04.
- **No lucky setting.** The chosen threshold sits between its neighbours, and the trading band changes nothing.

**Where it struggles**
- **Too thin.** Sharpe 0.19, and 2.3% a year of which 1.6 is T-bills. The 95% range for its Sharpe runs from −0.16 to 0.55.
- **The switch costs more than it saves.** Left on, 0.25.
- **The timing adds nothing.** The same months off at random dates do as well.
- **A few trades carry it.** Without its 5 best trades the Sharpe is −0.16; without its best year (2005), 0.12; leaving out one currency, as low as 0.08.
- **Sensitive to costs.** At five times the costs, 0.05.
- **Long dry spells.** Rolling one-year Sharpe down to −1.9 in December 2020, positive only 56% of the time.
- **2026 so far.** +5.3% to 23 October, against +6.6% always on and +3.0% for T-bills. The switch sat out April.

## The verdict

**Not accepted by YGGDRASIL.**

The book's observation holds: in stressed markets the currency carry moves with stocks and swings much harder. But stepping aside doesn't pay, because the same stressed months hold the sharpest rebounds, and the switch's timing can't be told apart from luck. Underneath, the carry among the six major currencies has paid little since 2008. A switch can make a strategy safer. It can't make it pay.

**[Open the full visual report](report.html)** (download and open in your browser).

---

## 🇪🇸 Español

**216 libros quant · Episodio 17 · Estrategia 16 de la serie · Libro 2:** Söderlind, *Lecture Notes in Empirical Asset Pricing* (2023).

**La idea.** El carry de divisas pide prestado en las monedas de tipo bajo y presta en las de tipo alto. Gana poco casi siempre y devuelve años de ganancias en unas semanas. En un artículo con Christiansen y Ranaldo que sus notas citan en la parte de modelos de régimen, Söderlind muestra por qué: su exposición a la bolsa es pequeña en calma y se dispara cuando sube la volatilidad. Si el riesgo llega con la volatilidad, la idea es apartarse cuando está alta. El libro no lo prueba como estrategia; nosotros sí, con seis divisas principales frente al dólar.

**Cómo juega.** A cierre de cada mes se ordenan el dólar australiano, el neozelandés, la libra, el euro, el yen y el franco suizo por su diferencial de tipos con el dólar (el del mes anterior). Largo en las dos de tipo más alto y corto en las dos de tipo más bajo, un 25 % cada una. Si el VIX cierra el mes por encima de su percentil 80 desde 1990, todo a liquidez el mes siguiente. 10 pb por lado. Casi siempre está largo en los dólares australiano y neozelandés y corto en el franco suizo y el yen o el euro. Estuvo fuera 58 de 283 meses.

**Resultados 2002-2025.** Sharpe 0,19, 2,3 % al año (1,6 son las letras), volatilidad del 4,3 % y caída máxima del −10 %. El mismo carry siempre encendido da 0,25, 3,0 % y −21 %. En 2008 pierde un 5,7 % sobre las letras frente al 17,4 %, pero en 2009 se pierde el rebote: 2,7 % frente a 14,1 %.

**Lo que no cuadra.** El libro acierta con el riesgo: en los meses de tensión la correlación del carry con el S&P 500 pasa de 0,43 a 0,71. Pero esos meses también rinden más (2,9 % al año sobre las letras frente a 1,0 %), porque el rebote llega con el VIX todavía alto. Si se mueven los mismos meses fuera a fechas al azar, la mitad de las versiones lo hace igual o mejor. Y desde 2009 el diferencial de tipos que paga el carry se quedó entre 1 y 3,7 puntos.

**El motor.** 58 comprobaciones y 17 intentos contados.
- Lo bueno: datos y código limpios, caídas pequeñas, casi independiente de la bolsa y sin un ajuste afortunado.
- Lo malo: rinde muy poco, el interruptor quita más de lo que ahorra, su momento no se distingue del azar, depende de unas pocas operaciones y de los costes, y tiene rachas largas en negativo.

**Veredicto: no aceptada por YGGDRASIL.** En la tensión el carry se mueve con la bolsa, como dice el libro, pero apartarse no compensa: esos meses traen también los rebotes. Y entre las seis divisas principales el carry apenas paga desde 2008. Un interruptor puede hacer más segura una estrategia; no la hace rentable.

---

<div align="center">

**🌳 About YGGDRASIL and OMA Quant**

YGGDRASIL is the audit engine behind this series: the verdict is sealed before the backtest, every strategy faces 58 checks, and every attempt raises the bar.
It's built by **[OMA Quant](https://www.omaquant.com/pricing?cupon=OMAQUANT-10)**, a quantitative research house for independent investors: live strategy signals, macro and derivatives research, market data and research tools.
Run the same engine on your own strategies with **[OMA Lab](https://www.omaquant.com/lab?cupon=OMAQUANT-10)**.

*YGGDRASIL es el motor de auditoría de esta serie: el veredicto se sella antes del backtest, cada estrategia pasa 58 comprobaciones y cada intento sube el listón. Lo construye [OMA Quant](https://www.omaquant.com/pricing?cupon=OMAQUANT-10), una casa de research cuantitativo para inversores independientes.*

📑 **The full report is in [OMA Research](https://www.omaquant.com/research?cupon=OMAQUANT-10)**: every test the engine ran, with its charts, and the discarded variants. · *El informe completo está en OMA Research.*

⭐ **[Star the repo](https://github.com/HMphysics/Strategies-OMA-Quant)** to follow the 216 books · If it's useful, share it: **`OMAQUANT-10`** gives you **[10% off OMA Quant](https://www.omaquant.com/pricing?cupon=OMAQUANT-10)**

</div>

<sub>Book: Paul Söderlind, Lecture Notes in Empirical Asset Pricing (PhD), University of St. Gallen, 2023, free on [the author's website](https://sites.google.com/site/paulsoderlindecon/home/courses). Regime models and the logistic transition are in section 8.8; the paper behind the idea is Christiansen, Ranaldo and Söderlind (2011), "The Time-Varying Systematic Risk of Carry Trade Strategies", Journal of Financial and Quantitative Analysis. Data: Federal Reserve exchange rates (H.10) and OECD 3-month interbank rates, both from FRED, and the 3-month T-bill for the dollar. Interbank rates approximate what a forward contract would pay. In 2026 the UK and euro-area rates stop in January and the last value is carried forward. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
