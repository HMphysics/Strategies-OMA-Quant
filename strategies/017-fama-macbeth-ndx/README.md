<div align="center">

# Strategy 17 · Four stock signals, averaged

**216 Quant Books · Episode 18** · Book 2 · Paul Söderlind, *Lecture Notes in Empirical Asset Pricing* (2023)

**[📖 Full episode on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-18-four)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2133936419139973320)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The idea

Fama and MacBeth (1973) found a simple way to ask what the stock market pays for: every month, regress stock returns on something you knew about each stock a month ago, and average the slopes over the years. Söderlind's notes teach the method, and in another chapter they show that the plain average of several forecasts is hard to beat.

Put the two together and you have a stock picker. The book doesn't build it. We did, on the Nasdaq-100.

![Same return as QQQ, with a rougher ride](img/01_curvas.png)

## How it plays

| | |
|---|---|
| **Universe** | Each year's Nasdaq-100 members, as the index was at the time |
| **Characteristics** | Momentum (last year, skipping the last month), last month's return, beta against QQQ over a year, volatility over three months, each in standard deviations from the average stock |
| **What each one pays** | One Fama-MacBeth regression a month per characteristic; the average of the last 60 monthly premia (36 at the start) |
| **Forecast** | Premium times score for each characteristic, and the plain mean of the four |
| **Position** | The 20% of stocks with the highest forecast, equal weight, long only |
| **Rebalance** | Monthly, at the last close of the month; if a stock stops trading, its weight goes to cash |
| **Costs** | 10 bp per side, no leverage |
| **Sample** | February 2010 (three years of premia) to December 2025, plus 2026 as unseen data |

It holds about 19 stocks at a time and went through 187 names in 16 years, turning over about seven times its capital a year. Mostly chips: NVIDIA 72% of the time, Micron and KLA 51%, Lam Research 48%, Applied Materials 43%; Tesla 45% and Netflix 43%. The average pick sits 0.9 standard deviations above the index in beta, 0.9 in volatility and 0.7 in momentum.

## The record

| | Sharpe | CAGR | Vol | Max DD | Calmar | 2026 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **Four signals, averaged** | **0.71** | **18.9%** | **27.9%** | **−45.3%** | **0.42** | **58.9%** |
| Beta only | 0.68 | 19.1% | 30.3% | −52.9% | 0.36 | 51.8% |
| Momentum only | 0.60 | 13.8% | 24.2% | −36.0% | 0.38 | 41.1% |
| Volatility only | 0.56 | 12.8% | 24.4% | −41.9% | 0.31 | 31.0% |
| Last month only | 0.51 | 11.2% | 23.6% | −42.4% | 0.26 | 30.1% |
| Nasdaq-100, equal weight | 0.73 | 14.9% | 19.9% | −32.2% | 0.46 | 21.1% |
| QQQ buy and hold | 0.89 | 19.2% | 20.6% | −35.1% | 0.55 | 20.3% |

<sub>February 2010 to December 2025, same engine and costs for every line. 2026 is the return from January to 28 September, the last day with prices for single stocks. Calmar = CAGR / |max drawdown|. Sharpe over the T-bill rate.</sub>

## Do the premia exist?

Over 227 months of regressions, 2007 to 2025, beta paid 3.4% a year per standard deviation (t-statistic 1.9), momentum 2.0% (1.3), volatility 1.9% (1.2) and last month's return −0.2% (−0.2). None reaches the usual bar of 2, and the book warns that the bar goes up when you choose among several: to 3.5 for the best of ten.

They don't hold still either. Momentum's five-year average was negative until early 2014 and positive since. Beta's went negative for most of 2015 and 2016 and peaked in 2021, just before the 2022 bear market. Volatility's sank below zero at the end of 2021 and has hovered around it since.

![The four premia over time](img/02_primas.png)

## Where it helps and where it hurts

It has very good years: 46% in 2013 against 37% for QQQ, 21% against 7% in 2016, 40% against 33% in 2017, 38% against 21% in 2025.

![Year by year](img/04_anios.png)

It pays for them in the bad ones: −15% in 2011 against +3.5%, −36% in 2022 against −33%, and 32% in 2023 while the index bounced 55%. It beat QQQ in 7 of 15 full years. Its worst fall, −45%, ran from November 2021 to October 2022, and it fell more than 30% in 2011, 2012, 2020 and 2025 too.

![Drawdowns](img/03_caidas.png)

## The honest comparison

The hypothesis had two halves. The first holds: the average of the four forecasts picks better than any of them alone, 0.71 against 0.68, 0.60, 0.56 and 0.51. The second doesn't: it loses to the equal-weight Nasdaq-100 (0.73) and to QQQ (0.89).

The reason is the tilt: a beta of 1.21 and a correlation of 0.90 with QQQ. Once you account for that beta, the selection adds −2.4% a year, statistically zero.

Shift the whole calendar of monthly baskets by a random amount and the typical version has a Sharpe of 0.87; **72% do at least as well as the rule**. Part of that is hindsight, because a shift can hold tomorrow's winners early, but a selection that knows when to hold each stock should still stand out.

![Against each signal alone, random dates and the index](img/05_comparacion.png)

## What the engine checked

YGGDRASIL runs the same 58 checks on every strategy, and every variant we looked at counts against it: 20 attempts here.

![Checks by block](img/06_motor.png)

**Where it does well**
- **The data and the code are clean.** Integrity, sample size and the return series all pass.
- **Not a lucky draw.** Even after counting the 20 attempts, a positive Sharpe survives. It's just the market's, not the rule's.
- **Robust to its settings.** From the best 10% to the best 50%, the Sharpe stays between 0.63 and 0.71.
- **Not carried by a few trades.** Without its 5 best trades, 0.65; without its best year (2020), 0.65; no single stock takes it below 0.68.
- **It survives costs and delays.** 0.61 with five times the costs, 0.70 trading a day late.

**Where it struggles**
- **It loses to QQQ.** Same return, 28% volatility against 21%, ten points more of worst fall.
- **The selection adds nothing.** Equal weight in every stock does slightly better per unit of risk.
- **It's the index in disguise.** Correlation of 0.90 with QQQ.
- **Hard stretches.** Worst month −18% (May 2012), worst quarter −26% (spring 2022), rolling one-year Sharpe down to −1.2 in November 2022.
- **2026 so far.** +59% to 28 September against +20% for QQQ, with the same tilt to fast stocks, and −20% in July alone.

## The verdict

**🟡 A middle-ground strategy. It doesn't clear YGGDRASIL's bar and it doesn't convince us, but it isn't a bad strategy either.**

Both lessons in the book hold: Fama-MacBeth tells you honestly what each characteristic has paid, and averaging forecasts beats picking one. The rule is simple, it isn't a fluke and over 16 years it has kept pace with QQQ. But the average of four weak signals is still a weak signal, and here it mostly says "buy the stocks that move more". That earns what the index earns, with deeper falls.

**[Open the full visual report](report.html)** (download and open in your browser).

---

## 🇪🇸 Español

**216 libros quant · Episodio 18 · Estrategia 17 de la serie · Libro 2:** Söderlind, *Lecture Notes in Empirical Asset Pricing* (2023).

**La idea.** Fama y MacBeth (1973) encontraron una forma sencilla de preguntar qué paga la bolsa: cada mes, una regresión de las rentabilidades de las acciones sobre algo que ya se sabía de cada una un mes antes, y la media de las pendientes a lo largo de los años. Los apuntes de Söderlind enseñan el método y, en otro capítulo, que la media simple de varias previsiones es difícil de batir. Juntando las dos cosas sale un selector de acciones. El libro no lo construye; nosotros sí, en el Nasdaq-100.

**Cómo juega.** A cierre de cada mes se mide en cada miembro del Nasdaq-100 su momentum de un año (sin el último mes), la rentabilidad del último mes, la beta frente a QQQ y la volatilidad de tres meses. Cada característica se multiplica por lo que ha pagado de media en los últimos 60 meses y se promedian las cuatro previsiones. Se compra el 20 % con mejor previsión, a peso igual, durante un mes. 10 pb por lado. Lleva unas 19 acciones, sobre todo de semiconductores: NVIDIA estuvo el 72 % del tiempo.

**Resultados 2010-2025.** Sharpe 0,71, 18,9 % al año, volatilidad del 28 % y caída máxima del −45 %. QQQ da 0,89, 19,2 %, 21 % y −35 %. El Nasdaq-100 a peso igual, 0,73, 14,9 % y −32 %.

**Lo que no cuadra.** Promediar funciona: la media de las cuatro bate a cada señal sola (0,68, 0,60, 0,56 y 0,51). Pero ninguna de las cuatro primas es clara: la mayor, la de la beta, paga un 3,4 % al año por desviación típica con un estadístico t de 1,9. La cartera acaba comprando las acciones que más se mueven (beta 1,21, correlación 0,90 con QQQ) y, descontada esa beta, la selección no aporta nada. Si se mueven las mismas carteras a fechas al azar, el 72 % de las versiones lo hace igual o mejor.

**El motor.** 58 comprobaciones y 20 intentos contados.
- Lo bueno: datos y código limpios, resultado estable al cambiar el tamaño de la cartera, sin depender de unas pocas operaciones y resistente a costes y retrasos.
- Lo malo: pierde con QQQ, la selección no aporta, se mueve como el índice y cae más que él.

**Veredicto: 🟡 estrategia media.** No pasa el listón de YGGDRASIL ni nos acaba de convencer, pero tampoco es mala: es sencilla, no es cuestión de suerte y en 16 años ha seguido el ritmo de QQQ. El libro acierta en las dos lecciones, medir lo que paga cada característica y promediar en vez de elegir. Pero la media de cuatro señales débiles sigue siendo débil: aquí casi siempre dice «compra lo que más se mueve», y eso gana lo mismo que el índice con caídas más hondas.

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

<sub>Book: Paul Söderlind, Lecture Notes in Empirical Asset Pricing (PhD), University of St. Gallen, 2023, free on [the author's website](https://sites.google.com/site/paulsoderlindecon/home/courses). Fama-MacBeth regressions are in sections 8.9 and 10.8, choosing and averaging forecasts in 5.5 to 5.7. Original paper: Fama and MacBeth (1973), "Risk, Return, and Equilibrium: Empirical Tests", Journal of Political Economy. Index membership by year: survivorship bias is reduced but not fully removed, and stocks that left the index are adjusted for splits but not for dividends. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
