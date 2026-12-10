<div align="center">

# Strategy 11 · Volatility targeting on the S&P 500

**216 Quant Books · Episode 12** · Book 2 · Paul Söderlind, *Lecture Notes in Empirical Asset Pricing* (2023)

**[📖 Full episode on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-12-volatility)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2130992941028049278)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The idea

Book 2 opens with Paul Söderlind's lecture notes on empirical asset pricing, 399 pages written for PhD students at the University of St. Gallen and free on his website. Most chapters teach how to *test* an idea, not how to trade it.

Chapter 7 is the exception. Volatility comes in clusters and can be forecast well; returns, it seems, don't rise much with it. If that's true, **holding the risk constant** should give a better return per unit of risk. If returns do rise in step with volatility, as one of the book's own models suggests, the trick adds nothing.

![Steadier ride, slightly less money](img/01_curvas.png)

## How it plays

| | |
|---|---|
| **Asset** | SPY, the S&P 500 ETF. The rest in T-bills |
| **Risk forecast** | At the end of every month, a GARCH(1,1) fitted to all daily S&P 500 returns since 1985. Every day the forecast is updated with that day's move and averaged over the next month |
| **Position** | 15% divided by the forecast volatility. Calm markets mean more stock, turbulent ones less. Never more than 1.5× the capital |
| **Borrowing** | The borrowed part pays the T-bill plus 0.5% a year |
| **Band** | Only trade when the target moves more than 10 points from the current position |
| **Costs** | Long only, checked daily, 10 bp per side |
| **Sample** | March 1993 to December 2025, plus 2026 as unseen data |

On average it holds about 100% of its capital in SPY, but the range is wide: from 20% at the worst of 2008 to the 150% cap in calm years like 2017. It borrows in about half the months.

![The position day by day](img/peso.gif)

![How much it holds in SPY](img/02_peso.png)

And it does what it says. Its volatility stays close to the target, 14% a year against the index's 19%. The spikes are the days when the market moved faster than the forecast.

![Realised volatility against the 15% target](img/04_volatilidad.png)

## The record

| | Sharpe | CAGR | Vol | Max DD | Calmar | 2026 Sharpe |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **Vol target, GARCH** | **0.54** | **9.3%** | **14.0%** | **−42.7%** | **0.22** | **0.38** |
| Vol target, EWMA | 0.55 | 9.9% | 14.8% | −42.5% | 0.23 | 0.35 |
| SPY at the same risk | 0.51 | 8.9% | 14.0% | −43.8% | 0.20 | 0.81 |
| SPY, buy and hold | 0.51 | 10.7% | 18.6% | −55.2% | 0.19 | 0.81 |

<sub>March 1993 to December 2025, same engine and costs for every line. 2026 runs from January to October. Calmar = CAGR / |max drawdown|. SPY at the same risk = 75% SPY, 25% T-bills.</sub>

Against holding SPY, it gives up 1.4 points of return a year (9.3% against 10.7%) and cuts the worst fall from −55% to −43%. The Sharpe barely moves: 0.54 against 0.51.

![Drawdowns](img/03_drawdowns.png)

## Where it helps and where it hurts

The crashes tell the story. It cushions them a lot: 2008 costs −36% instead of −55%, and even the fast Covid crash −17% instead of −34%. But volatility is highest right at the bottom, so it holds little stock when the rebound comes: +32% in 2009 against +67%, +23% after Covid against +57%. And in February 2018 it was still heavily loaded after a very calm 2017, so it fell as much as the index.

![Crashes and rebounds](img/05_crisis.png)

## The honest comparison

Cutting risk always cuts the falls. So the fair rival isn't SPY, it's **SPY at the same risk**: 75% in the index and 25% in T-bills, with the same 14% volatility.

Against that one, the volatility target earns 0.4 points more a year (9.3% against 8.9%) with a slightly shallower worst fall (−43% against −44%). That's the whole edge: real, but small.

And the model doesn't matter. A simple moving average of squared returns (EWMA), with nothing to estimate, does as well or a touch better: Sharpe 0.55 and 9.9% a year.

## What the engine checked

YGGDRASIL runs the same 58 checks on every strategy, and every variant we looked at counts against it: 21 attempts here, including earlier volatility-scaling strategies on other assets.

![Checks by block](img/06_motor.png)

**Where it does well**
- **The data and the code are clean.** Integrity, parameter sensitivity, execution stress and operational limits all pass.
- **Not luck.** The deflated Sharpe holds after counting every attempt, and the result barely changes with the settings: other targets, horizons and bands all land close.
- **Cheap to run.** Even at five times our costs it keeps a Sharpe of 0.44, and trading a day late or at the next open changes nothing.
- **Tame.** Worst quarter −15% (late 2018), worst month −10%.

**Where it struggles**
- **The edge is small.** It's still 90% the S&P 500 (correlation 0.90), with an alpha of about 1% a year that isn't statistically different from zero. Against SPY at the same volatility, it can't prove it's better.
- **It's not steady.** It beat T-bills in only 23 of 33 calendar years, and there are full years with a deeply negative Sharpe. Without its best year the Sharpe drops to 0.47.
- **2026 so far.** +6.6% to October against +11.7% for SPY: a fast market that kept it under-invested.
- **The wrong shape for two tests.** The engine counts trades from open to close, and this strategy never closes: it only resizes. So it sees one single trade in 33 years and fails the sample-size and concentration tests by construction. We read those two with nuance; the verdict doesn't depend on them.

## The verdict

**🟡 A middle-ground strategy. It doesn't clear YGGDRASIL's bar and it doesn't convince us, but it isn't a bad strategy either.**

The recipe works as advertised: the risk stays close to 15%, the falls are shallower, and at the same risk it earns a little more than the index. If you hold the S&P 500 and want a smoother ride, this is a clean, cheap way to get it, and you don't need a GARCH to do it. But on the index, timing volatility mostly buys you comfort, not return: it softens the crashes and pays for it in the rebounds. Worth knowing and worth studying, not quite worth our capital.

**[Open the full visual report](report.html)** (download and open in your browser).

---

## 🇪🇸 Español

**216 libros quant · Episodio 12 · Estrategia 11 de la serie · Libro 2:** Söderlind, *Lecture Notes in Empirical Asset Pricing* (2023).

**La idea.** Empieza el libro 2: los apuntes de doctorado de Paul Söderlind (Universidad de St. Gallen), gratis en su web. Su mejor capítulo dice que la volatilidad se prevé bien y que la rentabilidad apenas sube con ella. Si es así, mantener el riesgo constante debería dar más rentabilidad por unidad de riesgo.

**Cómo juega.** Cada mes se ajusta un GARCH(1,1) a todos los retornos diarios del S&P 500 desde 1985 y cada día se actualiza la previsión. La posición en SPY es 15 % dividido entre la volatilidad prevista, con un tope de 1,5 veces el capital; el resto va a letras del Tesoro y lo prestado paga las letras más un 0,5 % al año. Solo opera si el objetivo se mueve más de 10 puntos. 10 pb por lado. De media está invertida al 100 %, pero va del 20 % en lo peor de 2008 al 150 % en la calma de 2017, y se endeuda la mitad de los meses.

**Resultados 1993-2025.** Sharpe 0,54, CAGR del 9,3 %, volatilidad del 14 % y caída máxima del −43 % (el SPY: 0,51, 10,7 %, 19 % y −55 %). En 2008 cae −36 % en vez de −55 %, pero en el rebote de 2009 gana +32 % en vez de +67 %. Frente al rival justo, el SPY al mismo riesgo (75 % índice, 25 % letras), gana 0,4 puntos al año. Y el GARCH no importa: una EWMA sencilla hace lo mismo.

**El motor.** 58 comprobaciones y 21 intentos contados.
- Lo bueno: datos y código limpios, no es suerte, apenas cambia con los parámetros y aguanta costes ×5 (Sharpe 0,44) y el retraso.
- Lo malo: sigue siendo un 90 % S&P 500, el alfa no es significativo, solo bate a las letras en 23 de 33 años y en 2026 va +6,6 % frente al +11,7 % del SPY. Las pruebas de tamaño de muestra y concentración fallan por construcción, porque el motor ve una sola operación en 33 años.

**Veredicto: 🟡 estrategia media.** Hace exactamente lo que promete: riesgo estable y caídas más suaves. Pero en el índice, gestionar la volatilidad compra tranquilidad, no rentabilidad. Para conocerla y estudiarla, sí; para meterle capital, todavía no.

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

<sub>Book: Paul Söderlind, Lecture Notes in Empirical Asset Pricing (PhD), University of St. Gallen, 2023, free on [the author's website](https://sites.google.com/site/paulsoderlindecon/home/courses). Volatility models are chapter 7. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
