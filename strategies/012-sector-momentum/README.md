<div align="center">

# Strategy 12 · One-month momentum across S&P 500 sectors

**216 Quant Books · Episode 13** · Book 2 · Paul Söderlind, *Lecture Notes in Empirical Asset Pricing* (2023)

**[📖 Full episode on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-13-sector)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2131428167227482183)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The idea

Chapter 5 of Söderlind's notes shows that portfolios, unlike single stocks, carry their own short-term momentum (Lo and MacKinlay, 1990). With the 25 Fama-French portfolios, daily from 1979 to 2022, buying the 5 that rose most over the last month and selling the 5 that rose least earns about **12% a year**. Before costs, and the book says so.

The natural test with something you can actually trade: the nine sectors of the S&P 500. Do last month's best sectors keep beating the worst ones the following week?

![Losing money, even before costs](img/01_curvas.png)

## How it plays

| | |
|---|---|
| **Universe** | The nine Select Sector SPDR ETFs: XLB, XLE, XLF, XLI, XLK, XLP, XLU, XLV, XLY |
| **Score** | Each sector's return over the last 21 sessions (one month) |
| **Portfolio** | Long the 3 best, short the 3 worst, equal weight. Gross exposure 1 (one sixth of the capital in each position); the 3 in the middle stay out. The rest earns T-bills |
| **Rebalance** | Weekly, at the close of the fifth session. Weights stay fixed between rebalances |
| **Costs** | 10 bp per side |
| **Sample** | February 1999 to December 2025, plus 2026 as unseen data |

It's a busy strategy: it turns over about 33 times its capital a year.

## The record

| | Sharpe | CAGR | Vol | Max DD | 2026 Sharpe |
|---|:-:|:-:|:-:|:-:|:-:|
| **Long-short, 10 bp** | **−0.67** | **−3.7%** | **8.0%** | **−65.7%** | **0.36** |
| Long-short, no costs | −0.26 | −0.5% | 8.0% | −32.7% | 0.75 |
| Long only, 3 best sectors | 0.14 | 2.8% | 18.7% | −65.2% | 2.36 |
| 9 sectors, equal weight | 0.46 | 9.1% | 18.3% | −52.5% | 1.79 |
| SPY, buy and hold | 0.41 | 8.3% | 19.3% | −55.2% | 0.81 |

<sub>February 1999 to December 2025, same engine and costs for every line. 2026 runs from January to October. Sharpe over the T-bill rate.</sub>

It loses 3.7% a year after costs, and even with zero costs it doesn't make money. The costs only make a small loss bigger.

## Why it doesn't work here

The book's effect needs last month's winners to keep winning. Among the big-company sectors they don't: the two best sectors of the last month trail the average the next week by about 9 bp, and the worst one beats it by about 8 bp. A small **reversal**, not momentum.

![Last month's winners don't keep winning](img/03_ranking.png)

The book itself gives the reason. The Fama-French portfolios are heavy in small stocks, and much of their autocorrelation comes from stale prices: small stocks that didn't trade yesterday catch up today. That is visible in the data but you can't trade it. Big sectors don't have it.

Trading more often, like the book's daily experiment, makes it worse: −0.46 before costs and −1.47 after. Monthly it loses least, but it still loses.

![Trade it more often and it gets worse](img/02_frecuencia.png)

Keeping only the long side doesn't rescue it either. Buying the 3 best sectors every week earns 2.8% a year, against 9.1% for simply holding all nine.

![Long only, against the sectors it picks from](img/04_largo.png)

2026 is a good year for it: +5.4% to October for the long-short, though 2005, 2020 and 2024 were better, and +29% for the long-only version against +18% for the nine sectors. One good year doesn't undo 27.

## What the engine checked

YGGDRASIL runs the same 58 checks on every strategy, and every variant we looked at counts against it: 19 attempts here.

![Checks by block](img/05_motor.png)

**What holds**
- **The data and the code are clean.** Integrity, sample size, the return series and the operational limits all pass.
- **It is truly market-neutral.** Correlation with the S&P 500 of −0.23, so the loss isn't the market's fault.
- **Small swings.** Volatility of 8% a year; worst month −9% and worst quarter −14%, both in 2001.

**What doesn't**
- **No edge, before or after costs.** Negative Sharpe, negative alpha (−4.7% a year, clearly below zero), and it beat T-bills in only 7 of 27 years.
- **Not even timing.** Shuffle the same portfolios across the weeks and 82% of the shuffles do at least as well as the real signal.
- **Nothing to choose from.** Every lookback, frequency and portfolio size we tried has a negative Sharpe except the long-only version (0.14).
- **Costs and delays only add to the loss.** At five times our costs the Sharpe is −2.2.

## The verdict

**Not accepted by YGGDRASIL.**

The book's result is real, but it lives in small stocks and before costs. On the nine S&P 500 sectors, one month of momentum doesn't carry into the next week; if anything it reverses a little, and a weekly long-short pays costs on top of that. We don't test the opposite rule: choosing it after seeing this result would be the kind of in-sample mistake the book itself warns about. What it teaches: an effect measured on academic portfolios has to survive two questions before it's a strategy, can you trade those prices, and what does it cost.

**[Open the full visual report](report.html)** (download and open in your browser).

---

## 🇪🇸 Español

**216 libros quant · Episodio 13 · Estrategia 12 de la serie · Libro 2:** Söderlind, *Lecture Notes in Empirical Asset Pricing* (2023).

**La idea.** El capítulo 5 de los apuntes de Söderlind enseña que las carteras, a diferencia de las acciones sueltas, tienen momentum propio a corto plazo (Lo y MacKinlay, 1990). Con las 25 carteras de Fama-French, diarias de 1979 a 2022, comprar las 5 que más subieron el último mes y vender las 5 que menos da un 12 % al año, sin costes. Lo probamos con algo que sí se puede operar: los nueve sectores del S&P 500.

**Cómo juega.** Cada semana, largo en los 3 sectores que más subieron en las últimas 21 sesiones y corto en los 3 que menos, a igual peso y con exposición bruta 1 (una sexta parte del capital en cada posición). 10 pb por lado. Rota unas 33 veces el capital al año.

**Resultados 1999-2025.** Sharpe −0,67, −3,7 % al año y caída máxima del −66 %. Sin costes, −0,5 % al año: tampoco gana. Los dos mejores sectores del último mes quedan unos 9 pb por debajo de la media la semana siguiente y el peor la bate en 8 pb: una pequeña reversión, no momentum. Diaria, como en el libro, es peor (−1,47 con costes). Solo larga, en los 3 mejores, gana un 2,8 % al año frente al 9,1 % de los nueve sectores a igual peso. 2026 es un buen año (+5,4 % hasta octubre), aunque 2005, 2020 y 2024 fueron mejores, y un año no deshace 27.

**El motor.** 58 comprobaciones y 19 intentos contados.
- Lo bueno: datos y código limpios, neutral de verdad frente al mercado (correlación −0,23) y oscilaciones pequeñas (volatilidad del 8 %).
- Lo malo: sin ventaja antes ni después de costes, alfa negativo, solo bate a las letras en 7 de 27 años, barajar las carteras da lo mismo o mejor y ninguna variante tiene Sharpe positivo salvo la solo larga.

**Veredicto: no aceptada por YGGDRASIL.** El resultado del libro existe, pero vive en las acciones pequeñas y antes de costes. En los sectores del S&P 500, un mes de momentum no se traslada a la semana siguiente. No probamos la regla contraria: elegirla después de ver esto sería el error dentro de muestra del que avisa el propio libro. La lección: un efecto medido en carteras académicas tiene que pasar dos preguntas antes de ser una estrategia, si esos precios se pueden operar y cuánto cuesta hacerlo.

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

<sub>Book: Paul Söderlind, Lecture Notes in Empirical Asset Pricing (PhD), University of St. Gallen, 2023, free on [the author's website](https://sites.google.com/site/paulsoderlindecon/home/courses). Short-run momentum across portfolios is section 5.3.1 (Lo and MacKinlay, 1990). The short side ignores ETF borrowing fees. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
