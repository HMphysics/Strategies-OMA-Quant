<div align="center">

# Strategy 18 · Mean-variance with a turnover penalty

**216 Quant Books · Episode 20** · Book 3 · Frey, Scheuch, Voigt and Weiss, *Tidy Finance with Python* (2024)

**[📖 Full episode on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-20-the)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2135330304416219550)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The idea

Mean-variance optimization turns noisy estimates into wild portfolios that trade too much. *Tidy Finance with Python* ends with an out-of-sample backtest of a fix taken from Hautsch and Voigt (2019): charge the optimizer for turnover when it chooses, not only afterwards. The book runs it on the ten Fama-French industry portfolios against plain mean-variance and 1/N.

Those portfolios can't be traded, so we rebuilt the backtest on the nine S&P 500 sector ETFs, with the book's own settings.

![The penalty starts at 1/N and never leaves](img/01_curvas.png)

## How it plays

| | |
|---|---|
| **Universe** | The nine sector ETFs: XLB, XLE, XLF, XLI, XLK, XLP, XLU, XLV, XLY |
| **Risk** | Sample covariance of the last 120 monthly returns; expected returns set to zero, as in the book |
| **Starting point** | Last month's weights after a month of price moves (1/N the first month) |
| **Choice** | Minimize risk (risk aversion 2) plus half of 50 bp times the total change in weights; weights add up to one, shorts allowed, as in the book |
| **Rebalance** | Monthly, at the last close of the month |
| **Costs** | 10 bp per side |
| **Sample** | January 2009 (when the 120-month window first fills) to December 2025, plus 2026 as unseen data |

It never traded. In 204 month-ends the optimizer didn't change its weights once: it bought the nine sectors at 1/N in January 2009 and let them run. By September 2026 technology had drifted from 11% to 35% of the portfolio and energy had shrunk to 5%.

The reason is in the units. With monthly data, the risk the optimizer could remove by moving to its preferred mix is small, and the penalty is not: measured the way the book's formula measures both, the penalty was 4.4 times the risk saved in the median month, and larger in all 204 months.

![Turnover at each month end](img/03_rotacion.png)

Without the penalty the same optimizer was short at least one sector every month, held 60% in staples and −20% in industrials on average, reached 217% of capital in gross positions and turned over 11.8% a month.

![Sector weights, with and without the penalty](img/pesos.gif)

## The record

| | Sharpe | CAGR | Vol | Max DD | Turnover a month | 2026 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **With turnover penalty** | **0.74** | **13.6%** | **17.6%** | **−34.5%** | **0.0%** | **17.1%** |
| No penalty | 0.71 | 10.9% | 14.1% | −29.2% | 11.8% | 14.7% |
| 1/N, rebalanced monthly | 0.74 | 13.6% | 17.6% | −34.5% | 2.4% | 17.1% |
| SPY buy and hold | 0.78 | 14.5% | 17.9% | −33.7% | – | 13.7% |

<sub>January 2009 to December 2025, same engine and costs for every line. 2026 is the return from January to 29 October, the last day of data. Turnover is the book's measure: the sum of absolute weight changes at each month end. Sharpe over the T-bill rate.</sub>

## Against the book

| Sharpe, net of costs | Mean-variance | With turnover penalty | 1/N |
|---|:-:|:-:|:-:|
| The book (10 Fama-French industries, 50 bp per unit of turnover) | 0.84 | 0.79 | 0.79 |
| Us (9 sector ETFs, 2009-2025, 10 bp per side) | 0.71 | 0.74 | 0.74 |

The tie between the penalty and 1/N carries over exactly. Plain mean-variance doesn't: first in the book, last here. The chapter's text says plain mean-variance loses money after costs; the table printed with it gives it the best Sharpe of the three. We go by the table.

![The book against the sectors](img/05_libro.png)

## Where it helps and where it hurts

It's the sector index under another name: a correlation of 0.99 with SPY and a beta of 0.98. +31.5% in 2013, −14.5% in 2022. It trails SPY when technology and the largest companies lead, as in 2023 (+20.8% against +26.2%) and 2024 (+17.3% against +24.9%). Its worst fall, −35%, was the Covid crash of February and March 2020, like SPY's.

Plain mean-variance fell less, −29%, thanks to its weight in staples, utilities and health care, but it lagged in every year when SPY made more than 20%.

![Drawdowns](img/04_caidas.png)

![Sector weights at every month end](img/02_pesos.png)

## What the engine checked

YGGDRASIL runs the same 58 checks on every strategy, and every variant we looked at counts against it: 27 attempts here, including the earlier sector strategies from book 1.

![Checks by block](img/06_motor.png)

**Where it does well**
- **The data and the code are clean.** Integrity and the return series pass.
- **Not a lucky draw.** After counting the 27 attempts, a positive Sharpe survives. It's the market's.
- **Robust to its settings.** Windows from 3 to 10 years, penalties from 10 to 200 bp and risk aversions from 1 to 8 keep the Sharpe between 0.63 and 0.75. From 50 bp up, the answer is always the same: don't trade.
- **Costs and delays don't touch it.** 0.74 with five times the costs, 0.74 trading a day late.

**Where it struggles**
- **It loses to SPY.** 13.6% a year against 14.5%, with a similar worst fall.
- **The optimizer does nothing.** Switch it off and keep 1/N, and the Sharpe is the same to the third decimal.
- **Timing adds nothing.** The same weights held at random times do as well or better 99.7% of the time.
- **Too few decisions to judge.** Nine purchases in January 2009 and nothing after that.
- **Hard stretches.** Worst month −12.6% (March 2020), worst quarter −20.4% (early 2020).
- **2026 so far.** +17.1% to 29 October against +13.7% for SPY, thanks to the weight technology gained along the way.

## The verdict

**Not accepted by YGGDRASIL.**

The idea in the book is sound: charge the optimizer for trading and it stops chasing noise. On monthly sector data it stops completely. What's left is a buy-and-hold of nine sectors bought at 1/N, which is the S&P 500 with a different weighting and a little less return.

**[Open the full visual report](report.html)** (download and open in your browser).

---

## 🇪🇸 Español

**216 libros quant · Episodio 20 · Estrategia 18 de la serie · Libro 3:** Frey, Scheuch, Voigt y Weiss, *Tidy Finance with Python* (2024).

**La idea.** La media-varianza convierte estimaciones ruidosas en carteras extremas que rotan demasiado. *Tidy Finance with Python* acaba con un backtest fuera de muestra de un arreglo de Hautsch y Voigt (2019): cobrarle al optimizador la rotación en el momento de elegir. El libro lo prueba con las 10 industrias de Fama-French, que no se pueden comprar; nosotros, con los 9 ETFs de sectores del S&P 500 y los mismos parámetros del libro.

**Cómo juega.** A cierre de cada mes, covarianza de los últimos 120 meses, rentabilidad esperada cero, aversión al riesgo 2 y una penalización de 50 pb por la rotación. Se permiten cortos y los pesos suman uno. 10 pb por lado. En 204 cierres de mes no cambió los pesos ni una vez: compró el 1/N en enero de 2009 y lo dejó correr. Con datos mensuales, la penalización por moverse fue unas 4,4 veces el riesgo que se ahorraba, y mayor que él todos los meses.

**Resultados 2009-2025.** Sharpe 0,74, 13,6 % al año y caída máxima del −35 %, igual que el 1/N rebalanceado cada mes. Sin la penalización: 0,71, 10,9 % y −29 %, siempre corta en algún sector y con un 12 % de rotación al mes. SPY: 0,78, 14,5 % y −34 %. Es el mismo empate que en el libro entre la penalización y el 1/N; allí la media-varianza sin penalizar ganaba (0,84) y aquí queda la última.

**El motor.** 58 comprobaciones y 27 intentos contados.
- Lo bueno: datos y código limpios, no es suerte, estable con cualquier ventana, penalización o aversión al riesgo razonables y sin que le afecten los costes ni los retrasos.
- Lo malo: pierde con el SPY, el optimizador no decide nada (apagarlo da lo mismo), se mueve como el índice (correlación 0,99) y solo hay nueve compras en 17 años.

**Veredicto: no aceptada por YGGDRASIL.** La idea del libro tiene sentido: si se cobra por operar, el optimizador deja de perseguir ruido. Con datos mensuales de sectores deja de operar del todo, y lo que queda es comprar los nueve sectores al 1/N y mantenerlos, que es el S&P 500 con otro reparto y algo menos de rentabilidad.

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

<sub>Book: Christoph Frey, Christoph Scheuch, Stefan Voigt and Patrick Weiss, Tidy Finance with Python, Chapman and Hall/CRC (2024), free at [tidy-finance.org](https://www.tidy-finance.org/). The backtest is in the chapter "Constrained Optimization and Backtesting"; the turnover penalty follows Hautsch and Voigt (2019), "Large-scale portfolio allocation under transaction costs and model uncertainty", Journal of Econometrics. Sector ETFs instead of the Fama-French industry portfolios. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
