<div align="center">

# Strategy 13 · Timing Treasury bonds with forward rates

**216 Quant Books · Episode 14** · Book 2 · Paul Söderlind, *Lecture Notes in Empirical Asset Pricing* (2023)

**[📖 Full episode on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-14-timing)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2132412528768737454)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The idea

One of the most quoted results in bond research says the yield curve knows when bonds will pay. Cochrane and Piazzesi (2005) take the one-year rate and four forward rates, and a single combination of them predicts how much Treasuries will beat T-bills over the next year. In Söderlind's notes, with US data from 1964 to 2022, it explains **13 to 14%** of those returns.

All of it in sample. The notes don't test it on years the model hasn't seen, so we turned it into a rule you can trade.

![Almost the same money, with a much smaller fall](img/01_curvas.png)

## How it plays

| | |
|---|---|
| **Assets** | IEF, the 7- to 10-year Treasury ETF, or T-bills |
| **Curve** | Zero-coupon yields from 1 to 5 years (Gürkaynak, Sack and Wright, Federal Reserve) |
| **Forecast** | Regression of the next year's excess return of 2- to 5-year Treasuries on the 1-year yield and the forward rates for years 2 to 5. Every month since 1962, only with years that have already ended |
| **Position** | 100% IEF if the forecast is above zero, 100% T-bills if not |
| **Rebalance** | Monthly, at the last close of the month |
| **Costs** | Long only, no leverage, 10 bp per side |
| **Sample** | September 2002 to December 2025, plus 2026 as unseen data |

It's a patient strategy: 30% of the time in bonds and 15 round trips in 23 years. It can sit in T-bills for years: from May 2005 to April 2009, from May 2017 to February 2021, and from August 2022 to July 2026.

## The record

| | Sharpe | CAGR | Vol | Max DD | Calmar | 2026 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **Forward-rate timing** | **0.45** | **3.3%** | **3.9%** | **−14.4%** | **0.23** | **−0.2%** |
| Same forecast, sized by strength | 0.37 | 2.3% | 1.9% | −8.5% | 0.27 | 3.2% |
| Curve slope only (5y minus 1y) | 0.35 | 3.5% | 5.7% | −18.9% | 0.19 | −1.2% |
| 30% IEF, always | 0.30 | 2.2% | 2.1% | −6.6% | 0.34 | 0.9% |
| IEF, buy and hold | 0.30 | 3.5% | 6.8% | −23.9% | 0.15 | −3.5% |

<sub>September 2002 to December 2025, same engine and costs for every line. 2026 is the return from January to 19 October. Calmar = CAGR / |max drawdown|. Sharpe over the T-bill rate; T-bills alone made 1.6% a year.</sub>

Against holding IEF all the time, it earns almost the same with a worst fall of −14% instead of −24%.

## Where it helps and where it hurts

It beat IEF in 16 of 24 calendar years and more than halved the worst one: −7% in 2022 against −15%. It still bought on the first trading day of that January and sat through seven months of the crash.

![Drawdowns](img/03_caidas.png)

The price is missing most of the best bond years. 2008: +1% against +18%. 2020: 0% against +10%.

![Year by year](img/04_anios.png)

## The honest comparison

Holding fewer bonds always cuts the falls. So the fair rival has the same bonds on average: **30% in IEF all the time** and the rest in T-bills. That one earns 2.2% a year with a worst fall of −7%. The timing adds 1.1 points a year, but it also doubles the fall, because when it buys it goes all in.

The forward rates beat the simpler rules we tried, by little.

![Against simpler rules](img/05_comparacion.png)

## Does the forecast really forecast?

With all the data, the regression explains 16% of the next year's excess return, close to the book's number. Out of sample, with the forecasts the strategy made month by month, **the R² is −47%**: worse than using the plain historical average. After a "buy" month, bonds beat T-bills by 0.6% over the next year. After a "stay out" month, by 0.7%.

![The forecast and what came next](img/02_prevision.png)

The strategy trades a longer bond and decides every month, so a good run is possible even if the one-year forecast fails. With 15 trades, luck is possible too.

## What the engine checked

YGGDRASIL runs the same 58 checks on every strategy, and every variant we looked at counts against it: 16 attempts here.

![Checks by block](img/06_motor.png)

**Where it does well**
- **The data and the code are clean.** Integrity, operational limits and the return series all pass.
- **The timing beats chance.** Move the same in-and-out periods around the calendar at random and fewer than 3% of the shuffles do as well.
- **Easy to run.** It turns over 1.3 times its capital a year, and trading a day late or at the next open doesn't hurt it.
- **Better than its own bond.** More Sharpe and a smaller fall than IEF, with an alpha of 1.1% a year that falls just short of being significant.

**Where it struggles**
- **15 trades.** Too few to tell skill from luck. Take out the 5 best and the Sharpe drops to 0.13.
- **The deflated Sharpe falls just short** once the 16 attempts are counted.
- **It depends on where you draw the line.** Ask for one more point of forecast before buying and the Sharpe is 0.40. Accept one less and it drops to 0.25.
- **2026 so far.** It stayed in T-bills until July, bought bonds in August and gave back the year's gains: −0.2% to 19 October, against −3.5% for IEF and +2.9% for T-bills.

## The verdict

**🟡 A middle-ground strategy. It doesn't clear YGGDRASIL's bar and it doesn't convince us, but it isn't a bad strategy either.**

It does something useful: nearly the return of holding Treasuries, with a much smaller worst fall and less than a third of the time at risk. But the forecast behind it fails on its own target, and 15 trades can't prove that the rest is skill. A famous in-sample result is a good reason to test an idea, not a reason to trade it.

**[Open the full visual report](report.html)** (download and open in your browser).

---

## 🇪🇸 Español

**216 libros quant · Episodio 14 · Estrategia 13 de la serie · Libro 2:** Söderlind, *Lecture Notes in Empirical Asset Pricing* (2023).

**La idea.** Uno de los resultados más citados sobre bonos dice que la curva de tipos sabe cuándo van a pagar. Cochrane y Piazzesi (2005) combinan el tipo a un año y cuatro tipos forward para prever cuánto ganarán los bonos del Tesoro a las letras en el año siguiente. En los apuntes de Söderlind explica el 13-14 % de esa rentabilidad, pero siempre dentro de muestra. Aquí lo convertimos en una regla que se puede operar.

**Cómo juega.** A cierre de cada mes se estima la regresión con todos los datos desde 1962, usando solo años ya terminados. Si la previsión es positiva, 100 % en IEF (bonos del Tesoro a 7-10 años); si no, 100 % en letras. Solo largos, sin apalancar, 10 pb por lado. Pasa el 30 % del tiempo en bonos y hace 15 operaciones en 23 años.

**Resultados 2002-2025.** Sharpe 0,45, 3,3 % al año y caída máxima del −14 %. Tener IEF siempre da 0,30, 3,5 % y −24 %. En 2022 pierde un −7 % en vez de un −15 %, pero se pierde casi todo 2008 (+1 % frente a +18 %). Frente al rival justo, un 30 % fijo en IEF, gana 1,1 puntos más al año con el doble de caída.

**Lo que no cuadra.** Dentro de muestra la regresión explica el 16 %. Fuera de muestra, el R² es del −47 %: prevé peor que la media histórica. Tras una señal de compra los bonos ganan a las letras un 0,6 % en el año siguiente; tras una de quedarse fuera, un 0,7 %.

**El motor.** 58 comprobaciones y 16 intentos contados.
- Lo bueno: datos y código limpios, el momento de entrar y salir gana al azar, es barata de operar y mejora a su propio bono.
- Lo malo: solo 15 operaciones (sin las 5 mejores, el Sharpe baja a 0,13), el Sharpe deflactado se queda a las puertas, depende de dónde se ponga el umbral de compra y en 2026 va −0,2 % frente al +2,9 % de las letras.

**Veredicto: 🟡 estrategia media.** Da casi la rentabilidad de los bonos con bastante menos caída. Pero la previsión que la sostiene falla en su propio objetivo, y con 15 operaciones no se puede demostrar que el resto no sea suerte.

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

<sub>Book: Paul Söderlind, Lecture Notes in Empirical Asset Pricing (PhD), University of St. Gallen, 2023, free on [the author's website](https://sites.google.com/site/paulsoderlindecon/home/courses). The Cochrane-Piazzesi factor is section 11.2.3. Yields: Gürkaynak, Sack and Wright (Federal Reserve), posted a few days after each date. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
