<div align="center">

# Strategy 19 · Parametric portfolio policy on the Nasdaq-100

**216 Quant Books · Episode 21** · Book 3 · Frey, Scheuch, Voigt and Weiss, *Tidy Finance with Python* (2024)

**[📖 Full episode on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-21-the)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2135692569308709294)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The idea

Forecasting the return and risk of every stock is hopeless when there are thousands of them. Brandt, Santa-Clara and Valkanov (2009) skip that step: write each weight as a simple function of a few stock characteristics and let the data pick the function. *Tidy Finance with Python* runs it on all US stocks with momentum and size, and the data asks for more recent winners and many more small companies. But the book chooses the tilt with the whole sample, so it knows the future when it chooses, and leaves the past-only version as an exercise.

We did the exercise on the Nasdaq-100: the tilt re-estimated every month from past data only, with the rules fixed before looking at any result.

![Better than equal weight, behind QQQ](img/01_curvas.png)

## How it plays

| | |
|---|---|
| **Universe** | The Nasdaq-100 members of each year, with the membership known at the time |
| **Momentum** | Return from 12 months ago to one month ago, skipping the last month, as the book defines it |
| **Size** | Log of the average daily dollar volume over the last year (we have no market caps; it moves closely with company size) |
| **Policy** | Each stock gets 1/N plus θ times its two standardized characteristics, divided by N |
| **Choosing θ** | Every month, the θ with the best average CRRA utility (risk aversion 5, as in the book) on every month since February 2007; at least 36 months of history |
| **No shorts** | Negative weights set to zero and the rest rescaled to 100%, the version the book says can be traded |
| **Rebalance** | Monthly, at the last close of the month |
| **Costs** | 10 bp per side |
| **Sample** | January 2010 to December 2025, plus 2026 as unseen data |

Better than equal weight, behind the index. The tilted portfolio made 17.9% a year with a Sharpe of 0.78, against 14.9% and 0.73 for the same stocks at equal weight. The book's main claim survives: tilting beats not tilting, even with the tilt chosen from past data only. QQQ made 19.2% a year with a Sharpe of 0.89, and the tilt never closed that gap.

Momentum was the easy part: its θ was positive every month, mostly between 1.2 and 1.3 after 2015, far above the book's 0.27. Size is the story. In 2010 to 2013 the policy leaned towards the smaller members, like the book (θ between −0.9 and −1.4). From 2015 on, θ on size was positive, up to 1.6 in 2021: the policy wanted the giants. With the whole sample, the book's way, the answer on the Nasdaq-100 is +1.18 on momentum and +0.99 on size.

![The data changed its mind about size](img/02_theta.png)

![Momentum and size tilts, month by month](img/theta.gif)

In practice, 61 to 90 stocks (74 in a typical month). On average the fifth with the strongest momentum held 47% of the money and the weakest fifth 3%; the largest fifth by size held 33% and the smallest 15%. The heaviest positions over the years were NVIDIA, Tesla, Apple, Amazon and Meta.

![Where the weight goes](img/03_inclinacion.png)

## The record

| | Sharpe | CAGR | Vol | Max DD | 2026 |
|---|:-:|:-:|:-:|:-:|:-:|
| **Tilted to momentum and size** | **0.78** | **17.9%** | **22.7%** | **−38.1%** | **42.4%** |
| Momentum only | 0.77 | 17.2% | 22.1% | −33.5% | 40.0% |
| Size only | 0.76 | 16.9% | 22.0% | −41.5% | 27.5% |
| Equal weight (1/N) | 0.73 | 14.9% | 19.9% | −32.2% | 21.1% |
| QQQ buy and hold | 0.89 | 19.2% | 20.6% | −35.1% | 20.3% |
| *Full-sample θ, the book's way (hindsight)* | *0.84* | *19.9%* | *23.3%* | *−38.8%* | *44.7%* |

<sub>January 2010 to December 2025, same engine and costs for every line. 2026 is the return from January to 28 September, the last day of data. The full-sample line uses information that wasn't available at the time; it's only a contrast. Sharpe over the T-bill rate.</sub>

## Against the book

| Sharpe | Benchmark | Tilted |
|---|:-:|:-:|
| The book (all CRSP stocks, value-weighted benchmark, full-sample θ, no shorts) | 0.46 | 0.64 |
| Us (Nasdaq-100, equal-weight benchmark, past-only θ, 2010-2025, 10 bp per side) | 0.73 | 0.78 |

The tilt helps, as in the book. Even with hindsight, using the full-sample θ, the Sharpe is 0.84, still below QQQ's 0.89.

![The tilt helps, as in the book. Not enough for QQQ](img/05_comparacion.png)

## Where it helps and where it hurts

It shines when the winners keep winning: +69.8% in 2020 against +48.4% for QQQ, +14.2% in 2016 against +7.1%. It suffers when the leaders change suddenly, which is when momentum always suffers. At the end of 2022 it held no NVIDIA, no Meta and no AMD, three of the stocks that had fallen most that year; in 2023 they rose 239%, 194% and 128%, and the portfolio made +30.3% against +54.9% for QQQ.

Its worst fall was −38%, from November 2021 to October 2022, a little deeper than QQQ's −35%. The worst month was April 2022, −14.9%. It beat equal weight in 10 of 16 years and QQQ in 6.

![Drawdowns](img/04_caidas.png)

## What the engine checked

YGGDRASIL runs the same 58 checks on every strategy, and every variant we looked at counts against it: 19 attempts here, including the six earlier Nasdaq-100 strategies of the series.

![Checks by block](img/06_motor.png)

**Where it does well**
- **The data and the code are clean.** No look-ahead: the past-only rules give the same weights when the future is cut off.
- **Not a lucky draw.** After counting the 19 attempts, a positive Sharpe survives.
- **Robust to its settings.** Risk aversion from 1 to 10 keeps the Sharpe between 0.75 and 0.80. The rebalancing threshold changes nothing.
- **Costs and delays barely touch it.** 0.72 with five times the costs, 0.78 trading a day late.
- **No single stock makes it.** Without Tesla, 0.74; without MicroStrategy, 0.79.

**Where it struggles**
- **It loses to QQQ.** In Sharpe, return and worst fall, with a correlation of 0.95 and a beta of 1.05. After adjusting for the index, the alpha is −1.6% a year.
- **The timing isn't the point.** The same weights held at random times do as well or better 97.8% of the time.
- **Choosing a variant doesn't carry over.** The settings that looked best in one period tended to rank among the worst in the next.
- **Hard stretches.** Its one-year Sharpe fell to −1.2 in November 2022, and it spent about a year below zero.
- **2026 so far.** +42.4% to 28 September against +20.3% for QQQ, the widest lead over QQQ of any year. Nine months is too short to change the verdict, and the engine never sees it before deciding.

## The verdict

**Not accepted by YGGDRASIL.**

With only past data, a two-number policy improves on equal weight, and it does it with a reasonable portfolio, not a wild one. What it can't do on the Nasdaq-100 is beat the index itself, because the index is already tilted towards the largest winners, and that's exactly what the data asked for. The tilt towards small companies, the book's headline, didn't survive the change of universe: the data abandoned it in 2014.

**[Open the full visual report](report.html)** (download and open in your browser).

---

## 🇪🇸 Español

**216 libros quant · Episodio 21 · Estrategia 19 de la serie · Libro 3:** Frey, Scheuch, Voigt y Weiss, *Tidy Finance with Python* (2024).

**La idea.** Prever la rentabilidad y el riesgo de miles de acciones no tiene arreglo. Brandt, Santa-Clara y Valkanov (2009) se lo saltan: el peso de cada acción es una función sencilla de unas pocas características, y los datos eligen la función. El libro lo hace con todas las acciones de EE. UU., momentum y tamaño, y le sale más peso a las ganadoras recientes y a las pequeñas. Pero elige la inclinación con toda la muestra, así que ya sabe el futuro, y deja como ejercicio la versión solo con el pasado. Nosotros hicimos el ejercicio con el Nasdaq-100.

**Cómo juega.** A cierre de cada mes, los miembros del Nasdaq-100 de ese año. Momentum de 12 meses sin el último; tamaño medido con el volumen medio en dólares del último año, porque no tenemos capitalizaciones. Cada acción recibe 1/N más θ por sus dos características tipificadas, dividido entre N. θ se elige cada mes con la mejor utilidad CRRA media (aversión al riesgo 5, como el libro) de todos los meses desde febrero de 2007, solo con lo que se sabía entonces. Sin cortos. 10 pb por lado.

**Qué eligieron los datos.** El momentum, siempre a favor, mucho más fuerte que en el libro. El tamaño cambió de bando: hacia las pequeñas en 2010-2013, como en el libro, y hacia las grandes desde 2015. Con toda la muestra, θ = (1,18; 0,99): en el Nasdaq-100 la prima de tamaño se la llevaron las grandes.

**Resultados 2010-2025.** Sharpe 0,78, 17,9 % al año y caída máxima del −38 %. El 1/N de las mismas acciones: 0,73, 14,9 % y −32 %. QQQ: 0,89, 19,2 % y −35 %. Solo momentum, 0,77; solo tamaño, 0,76. Con el θ de toda la muestra, como el libro (sabiendo el futuro), 0,84: sigue por debajo de QQQ. En 2026, hasta el 28 de septiembre, +42,4 % frente al +20,3 % de QQQ.

**El motor.** 58 comprobaciones y 19 intentos contados.
- Lo bueno: datos y código limpios, no es suerte, estable con cualquier aversión al riesgo de 1 a 10, aguanta costes y retrasos y no depende de una sola acción.
- Lo malo: pierde con QQQ en Sharpe, rentabilidad y caída, se mueve como el índice (correlación 0,95, beta 1,05, alfa −1,6 % al año), los mismos pesos en fechas al azar lo hacen igual o mejor y la variante que mejor parecía en un periodo no lo era en el siguiente.

**Veredicto: no aceptada por YGGDRASIL.** Con solo el pasado, una política de dos números mejora al reparto a partes iguales, y con una cartera razonable. Lo que no puede es batir al propio índice, que ya está inclinado hacia las grandes ganadoras, justo lo que pedían los datos. La inclinación hacia las pequeñas, el titular del libro, no sobrevivió al cambio de universo: los datos la abandonaron en 2014.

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

<sub>Book: Christoph Frey, Christoph Scheuch, Stefan Voigt and Patrick Weiss, Tidy Finance with Python, Chapman and Hall/CRC (2024), free at [tidy-finance.org](https://www.tidy-finance.org/). The strategy is in the chapter "Parametric Portfolio Policies", based on Brandt, Santa-Clara and Valkanov (2009), "Parametric Portfolio Policies: Exploiting Characteristics in the Cross-Section of Equity Returns", Review of Financial Studies. Nasdaq-100 members instead of all CRSP stocks, equal weight instead of market-cap weight as the starting point, dollar volume instead of market cap for size. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
