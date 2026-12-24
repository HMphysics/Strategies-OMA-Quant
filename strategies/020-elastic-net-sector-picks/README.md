<div align="center">

# Strategy 20 · Elastic net sector picks

**216 Quant Books · Episode 22** · Book 3 · Frey, Scheuch, Voigt and Weiss, *Tidy Finance with Python* (2024)

**[📖 Full episode on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-22-the)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2136159369024708886)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The idea

*Tidy Finance with Python* has a chapter on machine learning for factor selection. It takes the ten Fama-French industries and explains each one's return over the T-bill with an elastic net. The inputs are the Fama-French and q factors, the 13 market predictors collected by Goyal and Welch, and every product of a factor and a predictor. Ridge, lasso and the mix in between are tuned on rolling windows. It's a model to explain returns, though, not to forecast them: everything enters from the same month, and there is no trading rule.

We turned it into one. Same model, everything lagged by a month, one model per sector of the S&P 500. Each month we hold, at equal weight, the sectors whose forecast for next month is above the T-bill. The rules were fixed before looking at any result.

![Right on top of equal weight](img/01_curvas.png)

## How it plays

| | |
|---|---|
| **Universe** | The nine S&P 500 sector ETFs: XLB, XLE, XLF, XLI, XLK, XLP, XLU, XLV, XLY |
| **Target** | Each sector's return over the T-bill in the next month. One model per sector |
| **Inputs** | 9 of Goyal and Welch's 13 predictors, rebuilt every month (see below), plus two factors: the market (SPY over T-bills) and size (IWM over SPY). Plus the 18 products of a predictor and a factor, as in the book: 29 inputs, all known at the month's close |
| **Model** | Elastic net with standardized inputs and an intercept. The penalty and the ridge/lasso mix are chosen as in the book: 60-month training and 48-month validation windows, 100 penalty values, mixes 0, 0.5 and 1, lowest average error |
| **Refit** | Every December, from December 2009, on all the data since mid-2000 (IWM starts in May 2000) |
| **Rule** | Equal weight in the sectors with a positive forecast. T-bills if there are none |
| **Rebalance** | A decision at every month's last close; it only trades when the set of sectors changes (46 times in 16 years) |
| **Costs** | 10 bp per side |
| **Sample** | January 2010 to December 2025, plus 2026 as unseen data |

Why the intercept: the book leaves it out because it explains returns. To forecast them you need the average. Without it, every forecast swings around zero and the portfolio spends long stretches in cash. We tested the book's version too.

### Rebuilding Goyal-Welch every month

Goyal and Welch publish their sheet once a year, and the latest one ends in December 2025, so with it this strategy couldn't run in 2026. We rebuilt the predictors month by month from public sources that update every month, and used their sheet only to check our versions. This is the correlation with their monthly series from June 2000 to December 2025:

| Predictor | How we rebuild it | Correlation |
|---|---|:-:|
| Dividend-price ratio (dp) | Trailing 12-month SPY dividends over SPY's close | 0.985 |
| Dividend yield (dy) | The same dividends over the previous close | 0.986 |
| Stock variance (svar) | Sum of squared daily SPY returns in the month | 0.990 |
| T-bill rate (tbl) | 3-month T-bill, monthly average | 1.000 |
| Long-term yield (lty) | 20-year Treasury yield at the month's close | 0.990 |
| Term spread (tms) | lty − tbl | 0.994 |
| Long-term bond return (ltr) | Monthly return of a 20-year par bond, priced from the yield | 0.968 |
| Default spread (dfy) | Moody's Baa over the 10-year Treasury, instead of Baa over Aaa | 0.853 |
| Inflation (infl) | Seasonally adjusted CPI, the last one published (they use the raw index) | 0.838 |

Left out: earnings-price, dividend payout, book-to-market and net equity issuance. They need earnings, balance sheets or share issuance that can't be rebuilt every month from public data.

## What the model learned: the average

Almost always all nine. The model held every sector in 121 of 193 months and eight in another 50. The average forecast was +0.63% a month, and the gap between sectors only 0.41 points. The validation kept choosing heavy penalties: ridge, lasso and the half mix each won about a third of the time, but the typical model kept only 3 of its 29 inputs. In 2022, five of the nine sectors had the same forecast every month: their average return in the training years.

![Almost always all nine](img/02_sectores.png)

![The model mostly said "up a bit"](img/03_previsiones.png)

![Next month's forecast, sector by sector](img/previsiones.gif)

The one big call was leaving Technology out, from December 2009 to the end of 2014: 60 months. Its average return over the training years, 2000 to 2009, was negative because of the dot-com bust. Financials were out for 23 months, mostly in 2010 to 2014. Every other sector, hardly ever.

## The record

| | Sharpe | CAGR | Vol | Max DD | 2026 |
|---|:-:|:-:|:-:|:-:|:-:|
| **Elastic net, everything (the strategy)** | **0.72** | **12.4%** | **16.3%** | **−35.8%** | **16.7%** |
| Factors only, no Goyal-Welch | 0.72 | 12.7% | 16.7% | −36.0% | 19.7% |
| Goyal-Welch only, no factors | 0.72 | 12.5% | 16.5% | −35.8% | 20.4% |
| Mean only, no inputs at all | 0.72 | 12.7% | 16.6% | −35.2% | 17.8% |
| Equal weight, bought in December 2009 and held | 0.72 | 12.7% | 16.6% | −34.6% | 16.5% |
| The book's fit, no intercept | 0.56 | 10.3% | 18.2% | −44.3% | 5.1% |
| SPY buy and hold | 0.77 | 13.9% | 17.2% | −33.7% | 13.7% |

<sub>January 2010 to December 2025, same engine and costs for every line. 2026 is the return from January to 29 October, the last day of data. The equal-weight line is never rebalanced: it's the 1/N of December 2009 left to drift. Sharpe over the T-bill rate.</sub>

Take the inputs away and nothing changes. With only the two factors, only the Goyal-Welch predictors, or no inputs at all, the Sharpe stays at 0.72. Without the intercept, the book's way, the forecasts swing around zero: 32 months entirely in T-bills, and three sectors or fewer in 83 of 193 months. That costs it: 0.56.

![Take the variables away and nothing changes](img/05_comparacion.png)

## Where it helps and where it hurts

2022 was its best relative year: −3.7%, against −13.1% for equal weight and −18.2% for SPY. Not because the model saw it coming. At the end of October 2021 Energy came back in and the portfolio went back to equal weight in all nine, about 11% each. The 1/N left alone since 2009 had drifted by then into 21% Technology, 18% Consumer Discretionary and 3% Energy, the sector that led 2022. In 2023 it made +11.2%, against +18.7% and +26.2%. In 2020, +10.1% against +15.7% and +18.3%.

It beat equal weight in 4 of 16 years and SPY in 4. Its worst fall was −35.8%, in February and March 2020, the same weeks as everyone else; the worst month was March 2020, −13.6%.

![Same falls as the market](img/04_caidas.png)

## What the engine checked

YGGDRASIL runs the same 58 checks on every strategy, and every variant we looked at counts against it: 22 attempts here, including the six earlier strategies of the series on the same nine sectors.

![Checks by block](img/06_motor.png)

**Where it does well**
- **The data and the code are clean.** No look-ahead: cut off the future at 15 different dates and the earlier decisions don't change.
- **Not a lucky draw.** After counting the 22 attempts, a positive Sharpe survives.
- **Settings barely matter.** Training on all the history or on the last 10 or 15 years, refitting every 6, 12 or 24 months, or a different entry level, one at a time: between 0.65 and 0.73, except with the strictest entry, 0.54.
- **Costs and delays barely touch it.** 0.69 at five times the costs, 0.73 trading a day late.
- **No single sector makes it.** Leave any one of the nine out and the Sharpe stays between 0.68 (without Technology) and 0.76.

**Where it struggles**
- **It adds nothing to equal weight.** Remove the macro inputs, the factors or the model itself, and the result is the same.
- **It loses to SPY.** In Sharpe, return and worst fall, with a correlation of 0.96 and a beta of 0.91. After adjusting for the index, the alpha is −0.4% a year.
- **The timing isn't the point.** Shift the same weights in time and they do as well or better about one time in seven.
- **Hard stretches.** Its one-year Sharpe fell as low as −1.0.
- **2026 so far.** +16.7% to 29 October, against +16.5% for equal weight and +13.7% for SPY. Ten months is too short to change the verdict, and the engine never sees it before deciding.

## The verdict

**Not accepted by YGGDRASIL.**

It isn't a bad strategy: it earns what the nine sectors earn at equal weight, with the same falls. But the machine learning doesn't add anything. On monthly sector returns, the validation keeps choosing to shrink the forecast to each sector's past average, which leaves you holding everything. The only time it did take a strong view, keeping Technology out for five years because of the dot-com bust, came from that average too.

**[Open the full visual report](report.html)** (download and open in your browser).

---

## 🇪🇸 Español

**216 libros quant · Episodio 22 · Estrategia 20 de la serie · Libro 3:** Frey, Scheuch, Voigt y Weiss, *Tidy Finance with Python* (2024).

**La idea.** El libro tiene un capítulo de aprendizaje automático para elegir factores. Explica la rentabilidad en exceso de diez industrias con un Elastic Net. Las entradas son los factores de Fama-French y los q, los 13 predictores de mercado de Goyal y Welch y todos los productos entre factores y predictores. Ridge, lasso o la mezcla se eligen con ventanas móviles. Pero es un modelo para explicar, no para prever: todo entra del mismo mes y no hay regla de compra. Nosotros la pusimos: el mismo modelo, todo retrasado un mes, un modelo por sector del S&P 500. Cada mes, a partes iguales en los sectores con previsión positiva sobre las letras. Las reglas se fijaron antes de ver ningún resultado.

**Cómo juega.** Los nueve ETF de sectores. 29 entradas conocidas al cierre de cada mes:

- 9 predictores de Goyal-Welch.
- El mercado (SPY menos letras) y el tamaño (IWM menos SPY).
- Sus 18 productos.

Con término independiente, porque para prever hace falta la media. La penalización y la mezcla se eligen como en el libro: 60 meses de entrenamiento, 48 de validación, 100 penalizaciones y mezclas de 0, 0,5 y 1. Reajuste cada diciembre desde 2009, con todo el pasado desde mediados de 2000. Letras si ningún sector sale positivo. 10 pb por lado.

**Goyal-Welch rehecho.** Su hoja sale una vez al año y acaba en diciembre de 2025, así que con ella la estrategia no podría funcionar en 2026. Rehicimos cada mes nueve de sus predictores con fuentes públicas y usamos su hoja para comprobarlo. Correlaciones de 2000 a 2025:

- 1,00 en las letras y 0,99 en el bono a 20 años y la varianza.
- 0,985 en dividendos sobre precio y 0,97 en la rentabilidad del bono.
- 0,85 en el diferencial de crédito y 0,84 en la inflación.

Fuera quedan beneficios sobre precio, reparto de dividendos, valor contable sobre precio y emisiones netas.

**Qué aprendió el modelo: la media.**

- Tuvo los nueve sectores en 121 de 193 meses y ocho en otros 50.
- La validación elige mucha penalización: el modelo típico se queda con 3 de sus 29 entradas. En 2022, cinco sectores tienen la misma previsión todos los meses, su media del entrenamiento.
- La única decisión fuerte fue dejar fuera tecnología de diciembre de 2009 a finales de 2014: su media de 2000 a 2009 era negativa por las puntocom.

**Resultados 2010-2025.** Sharpe 0,72, 12,4 % al año y caída máxima del −36 %. Sin las variables macro, sin los factores o sin ninguna entrada, también 0,72. El 1/N comprado en 2009 y dejado correr: 0,72, 12,7 % y −35 %. SPY: 0,77, 13,9 % y −34 %. Sin término independiente, como el libro, 0,56: se queda en letras 32 meses. En 2026, hasta el 29 de octubre, +16,7 % frente al +16,5 % del 1/N y el +13,7 % de SPY.

**Dónde ayuda y dónde no.** En 2022, −3,7 % frente al −13,1 % del 1/N y el −18,2 % de SPY. No lo vio venir: en octubre de 2021 volvió energía y la cartera regresó a los nueve a partes iguales, mientras el 1/N dejado desde 2009 tenía un 21 % en tecnología y un 3 % en energía. En 2023, +11,2 % frente a +18,7 % y +26,2 %. Mejor que el 1/N en 4 de 16 años y que SPY en 4.

**El motor.** 58 comprobaciones y 22 intentos contados.
- Lo bueno: datos y código limpios, no es suerte, estable al cambiar la ventana, la frecuencia de reajuste o el umbral de entrada (entre 0,65 y 0,73, salvo con la entrada más estricta, 0,54), aguanta costes y retrasos y no depende de un solo sector.
- Lo malo: no aporta nada sobre el 1/N (quitar cualquier pieza da lo mismo), pierde con SPY en Sharpe, rentabilidad y caída, se mueve como el índice (correlación 0,96, alfa −0,4 % al año) y los mismos pesos desplazados en el tiempo lo hacen igual o mejor una de cada siete veces.

**Veredicto: no aceptada por YGGDRASIL.** No es una mala estrategia: gana lo que ganan los nueve sectores a partes iguales, con las mismas caídas. Pero el aprendizaje automático no añade nada. Con rentabilidades mensuales de sectores, la validación acaba encogiendo la previsión hasta la media de cada sector, y eso es tenerlos todos. Incluso su única apuesta fuerte, cinco años sin tecnología por las puntocom, salía de esa media.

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

<sub>Book: Christoph Frey, Christoph Scheuch, Stefan Voigt and Patrick Weiss, Tidy Finance with Python, Chapman and Hall/CRC (2024), free at [tidy-finance.org](https://www.tidy-finance.org/). The model is in the chapter "Factor Selection via Machine Learning". Predictors from Welch and Goyal (2008), "A Comprehensive Look at the Empirical Performance of Equity Premium Prediction", Review of Financial Studies, with Amit Goyal's updated data used only as a check. Nine S&P 500 sector ETFs instead of ten Fama-French industries, everything lagged one month, an intercept added, 9 of the 13 predictors rebuilt from monthly public data, and the market and size factors approximated with ETFs (no value or q factors). Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
