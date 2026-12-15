<div align="center">

# Strategy 14 · Timing the S&P 500 with the variance premium

**216 Quant Books · Episode 15** · Book 2 · Paul Söderlind, *Lecture Notes in Empirical Asset Pricing* (2023)

**[📖 Full episode on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-15-variance)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2132981326232076757)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The idea

The VIX is the market's price for the S&P 500's volatility over the next month, and on average it's too high. In Söderlind's notes the VIX follows the volatility that comes next almost one for one, but from above. That gap is the **variance premium**: what investors pay to insure themselves against a fall.

The notes measure the premium but don't link it to stock returns. Our idea: while it's positive, whoever holds the risk gets paid; when it turns negative, the volatility that has just happened is above what the market priced, and it's time to step aside.

![The same Sharpe as SPY, with a smaller fall](img/01_curvas.png)

## How it plays

| | |
|---|---|
| **Assets** | SPY or T-bills |
| **Recent volatility** | Variance of SPY's daily returns over the last 22 sessions, annualised (the book's definition) |
| **Premium** | VIX squared minus that variance |
| **Position** | 100% SPY if the premium is positive, 100% T-bills if not |
| **Rebalance** | Monthly, at the last close of the month |
| **Costs** | Long only, no leverage, 10 bp per side |
| **Sample** | March 1993 to December 2025, plus 2026 as unseen data |

It's almost always invested: the premium was positive at six month-ends out of seven, so it holds SPY 86% of the time and makes 39 round trips in 33 years. It steps out for a month or two at a time.

![The VIX and recent volatility, month by month](img/02_prima.png)

## The record

| | Sharpe | CAGR | Vol | Max DD | Calmar | 2026 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **Variance-premium rule** | **0.52** | **9.9%** | **15.9%** | **−42.9%** | **0.23** | **11.8%** |
| Same premium, sized by terciles | 0.39 | 6.8% | 12.8% | −33.7% | 0.20 | 5.5% |
| 86% SPY, always | 0.51 | 9.7% | 16.1% | −49.3% | 0.20 | 10.6% |
| SPY, buy and hold | 0.51 | 10.7% | 18.7% | −55.2% | 0.19 | 11.7% |

<sub>March 1993 to December 2025, same engine and costs for every line. 2026 is the return from January to 30 October. Calmar = CAGR / |max drawdown|. Sharpe over the T-bill rate.</sub>

Against holding SPY all the time, it earns 0.8 points less a year with a worst fall of −43% instead of −55%. The Sharpe is the same.

## Where it helps and where it hurts

It softened the big bear markets: −23% in 2008 against −37%, because it was in T-bills from October to January; −9.5% in 2022 against −18%; +5.6% in 2018 while SPY lost 4.6%.

![Drawdowns](img/03_caidas.png)

But it's late. Recent volatility only overtakes the VIX once prices have already fallen, and the rule decides at month end. In 2020 it held SPY through the February and March crash, went to T-bills in April and missed the rebound: 0% against +18%. In 2025 it sat through April's fall and was out in May: 10.8% against 17.7%. Its worst fall is the dot-com bust, −43% from 2000 to 2003. It beat SPY in 16 of 33 calendar years.

![Year by year](img/04_anios.png)

## The honest comparison

Being out of the market 14% of the time always cuts the falls. So the fair rival holds the same amount of stocks on average: **86% in SPY all the time** and the rest in T-bills. That one earns 9.7% a year with a Sharpe of 0.51 and a worst fall of −49%. The rule adds 0.1 points a year and 6 points less of fall.

A harder test: keep the same months out of the market but move them to random dates. The typical random version has a Sharpe of 0.46, and **one in six does at least as well as the rule**.

![Against the same exposure and random timing](img/05_comparacion.png)

## Does the premium pick the bad months?

Hardly. After a positive premium, SPY gained 1.0% the next month on average; after a negative one, 0.7%. Stocks fell in about a third of the following months either way (34% against 38%). What changes is the risk: the month after a negative premium, SPY's volatility averaged 23%, against 15%. The rule steps out of rough months, not losing ones.

## What the engine checked

YGGDRASIL runs the same 58 checks on every strategy, and every variant we looked at counts against it: 16 attempts here.

![Checks by block](img/06_motor.png)

**Where it does well**
- **The data and the code are clean.** Integrity, sample size, operational limits and the return series all pass.
- **Robust to its settings.** Measuring volatility over 10, 22 or 44 sessions gives a Sharpe between 0.47 and 0.53.
- **Easy to run.** About twice its capital a year. With five times the costs the Sharpe is still 0.46, and a day late or at the next open barely changes it.
- **A smaller fall than SPY,** with an alpha of 1.4% a year that isn't significant.

**Where it struggles**
- **It adds nothing to holding SPY.** The same Sharpe, less return, and most of the smaller fall comes from holding fewer stocks.
- **The timing doesn't beat chance.** One random calendar in six does as well.
- **A few trades carry it.** Take out the 5 best and the Sharpe drops to 0.16.
- **The less it acts, the better.** Leaving only when the premium is clearly negative: 0.58. Asking for a clearly positive premium to stay in: 0.37.
- **2026 so far.** +11.8% to 30 October, against +11.7% for SPY.

## The verdict

**Not accepted by YGGDRASIL.**

The variance premium is real: the book measures it well, and most of the time the VIX does overstate the volatility that follows. But its sign doesn't tell you when to own stocks. It turns negative once the fall has started, the month after is rough but not usually a loss, and the same months out at random do almost as well. What's left is lower exposure, and you can get that by holding a little less SPY.

**[Open the full visual report](report.html)** (download and open in your browser).

---

## 🇪🇸 Español

**216 libros quant · Episodio 15 · Estrategia 14 de la serie · Libro 2:** Söderlind, *Lecture Notes in Empirical Asset Pricing* (2023).

**La idea.** El VIX es el precio que pone el mercado a la volatilidad del S&P 500 del mes siguiente, y de media se pasa. Esa diferencia es la prima de varianza: lo que se paga por asegurarse contra una caída. El libro la mide, pero no la relaciona con la rentabilidad de las acciones. La hipótesis: con la prima positiva compensa estar invertido; cuando se vuelve negativa, la volatilidad reciente supera a la que se esperaba y conviene salir.

**Cómo juega.** A cierre de cada mes se calcula la varianza anualizada de SPY en las últimas 22 sesiones y se compara con el VIX al cuadrado. Si la prima es positiva, 100 % en SPY el mes siguiente; si no, 100 % en letras. Solo largos, sin apalancar, 10 pb por lado. Está en SPY el 86 % del tiempo y hace 39 operaciones en 33 años.

**Resultados 1993-2025.** Sharpe 0,52, 9,9 % al año y caída máxima del −43 %. Tener SPY siempre da 0,51, 10,7 % y −55 %. Suaviza 2008 (−23 % frente a −37 %) y 2022 (−9,5 % frente a −18 %), pero sale tarde: en 2020 aguantó la caída y se perdió el rebote (0 % frente a +18 %). Frente al rival justo, un 86 % fijo en SPY, gana 0,1 puntos al año con 6 puntos menos de caída.

**Lo que no cuadra.** Tras un mes con la prima negativa, SPY gana de media un 0,7 % al mes siguiente, frente al 1,0 % tras uno positivo: lo que cambia es la volatilidad (23 % frente a 15 %), no el resultado. Y si se mueven los mismos meses fuera a fechas al azar, una de cada seis versiones lo hace igual de bien.

**El motor.** 58 comprobaciones y 16 intentos contados.
- Lo bueno: datos y código limpios, estable con distintas ventanas de volatilidad, barata de operar y con menos caída que SPY.
- Lo malo: no aporta nada sobre tener SPY, el momento de salir no gana al azar, sin sus 5 mejores operaciones el Sharpe baja a 0,16 y cuanto menos actúa, mejor le va.

**Veredicto: no aceptada por YGGDRASIL.** La prima de varianza existe, pero su signo no dice cuándo estar en acciones: se vuelve negativa cuando la caída ya ha empezado. Lo que queda es menos exposición, y eso se consigue teniendo un poco menos de SPY.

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

<sub>Book: Paul Söderlind, Lecture Notes in Empirical Asset Pricing (PhD), University of St. Gallen, 2023, free on [the author's website](https://sites.google.com/site/paulsoderlindecon/home/courses). Variance swaps and the VIX are in section 7.1.2. VIX: Cboe, via Yahoo Finance and FRED. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
