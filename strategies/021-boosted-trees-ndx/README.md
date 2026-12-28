<div align="center">

# Strategy 21 · Boosted trees on the Nasdaq-100

**216 Quant Books · Episode 24** · Book 4 · Coqueret and Guida, *Machine Learning for Factor Investing*

**[📖 Full episode on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-24-the)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2137492297021329793)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The idea

*Machine Learning for Factor Investing* goes through the main machine learning models, one chapter each, always on the same job: take what is known about each company today and guess which ones will do better. Most of them barely beat a forecast of zero, and the book says so. Chapter 12 puts the pieces together in a full portfolio backtest: 80 boosted trees, retrained every month, buy the half of the market with the best forecasts and beat equal weight before costs.

We ran the same recipe on the Nasdaq-100, with the inputs that can be computed from price and volume. The rules were fixed before looking at any result, including what would count as a success: beating equal weight, momentum alone and a plain linear model, all three.

![80 trees a month, and the same line as equal weight](img/01_curvas.png)

## How it plays

| | |
|---|---|
| **Universe** | The Nasdaq-100 with each year's actual members, including the ones that later disappeared. 85 to 101 stocks a month |
| **Inputs** | 9 of the book's 93: momentum over 12 and 6 months (skipping the last one), volatility over 1 and 3 years, momentum divided by volatility, and average dollar volume over 3, 6 and 12 months. Each month, each input becomes a ranking from 0 to 1 |
| **Target** | The return over the next 12 months, scaled down for the more volatile stocks |
| **Training** | The 60 month-ends that finish 12 months before the decision, so every 12-month return is already known. Only the best and worst 20% of the rows: about 2,300 |
| **Model** | Boosted regression trees: 80 trees, learning rate 0.3, depth 4, L2 penalty of 1. No randomness. Retrained every month |
| **Rule** | Equal weight in the stocks with a forecast above the median. No shorts, no leverage |
| **Rebalance** | Monthly, at the last close |
| **Costs** | 10 bp per side |
| **Sample** | January 2013 to December 2025, plus 2026 as unseen data |

The book works with about 1,200 US companies and 93 inputs, most of them from financial statements. We don't have those, so this is a smaller test: fewer stocks, fewer inputs, larger companies. The trees are our own implementation. On made-up data, they give the same forecasts as XGBoost for the rows they train on.

## What the trees learned: the past

Show each month's model the rows it studied and its forecasts rank them with a correlation of 0.86 (1 is a perfect ranking, 0 is no idea). Add the middle rows it skipped and it's still 0.63. On the following 12 months, the ones it hadn't seen: 0.01.

![It memorized the past](img/02_aprende.png)

![Every December's model: what it studied and the year that came next](img/aprende.gif)

From 2014 to early 2018 the forecasts did have something, 0.09 on average. The models of early 2020 and late 2022 pointed the wrong way. Over the whole period, nothing is left.

Volatility is what the trees use most, 39% of their gain, followed by dollar volume, 34%, which stands in for size. What they end up buying is close to the whole index: around the 44th percentile of volatility, and within four points of the middle on everything else.

![They stare at volatility and buy the calmer names](img/03_compra.png)

## The record

| | Sharpe | CAGR | Vol | Max DD | Traded per month | 2026 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **Boosted trees (the strategy)** | **0.72** | **14.7%** | **19.5%** | **−33.2%** | **58%** | **4.6%** |
| Momentum only, no model | 0.72 | 15.6% | 20.9% | −32.4% | 33% | 12.6% |
| Linear model (ridge), same data | 0.68 | 14.2% | 20.3% | −36.3% | 31% | 10.5% |
| Trees with a 1-month target | 0.69 | 14.0% | 19.4% | −32.0% | 87% | 4.4% |
| Trees without the extremes filter | 0.71 | 14.4% | 19.5% | −32.6% | 59% | 3.5% |
| Equal weight, reset when the members change | 0.74 | 15.2% | 19.6% | −32.2% | 4% | 18.4% |
| Equal weight, reset every month | 0.73 | 15.0% | 19.8% | −32.6% | 8% | 12.9% |
| QQQ buy and hold | 0.88 | 19.6% | 20.8% | −35.1% | 0% | 3.2% |

<sub>January 2013 to December 2025, same engine and costs for every line. 2026 is the return from January to 14 December, the last day of data. Sharpe over the T-bill rate.</sub>

It beat one of the three things it had to beat, the linear model. Sorting by last year's return gives the same Sharpe with little more than half the trading, and equal weight is slightly ahead. These gaps are small: against equal weight, half a point a year, well inside the noise. The one with QQQ isn't: almost five points a year.

![Take the model away and nothing is lost](img/05_comparacion.png)

Our two earlier models for these same stocks, run on these same dates: 0.73 for the four-signal average ([strategy 17](../017-fama-macbeth-ndx)) and 0.80 for the momentum and size tilt ([strategy 19](../019-parametric-portfolio-policy)).

## Where it helps and where it hurts

It beat equal weight in 7 of 13 years and QQQ in 5. Its best years against equal weight were 2025, +22.8% against +17.0%, and 2019, +39.5% against +36.2%. The worst was 2020: +30.5% against +39.5%, with QQQ at +48.4%. The worst month was April 2022, −11.3%, and the worst fall ended in October 2022.

![Same falls as everyone else](img/04_caidas.png)

## What the engine checked

YGGDRASIL runs the same 58 checks on every strategy, and every variant we looked at counts against it: 43 attempts here, including eight earlier strategies of ours on the same stocks or with the same idea.

![Checks by block](img/06_motor.png)

**Where it does well**
- **The data and the code are clean.** No look-ahead: cutting off the future at 15 different dates leaves every earlier decision unchanged.
- **Not a lucky draw.** After counting the 43 attempts, a positive Sharpe survives.
- **Settings barely matter.** More or fewer trees, deeper or shallower, slower or faster learning, three or four years of data instead of five, buying a third or two thirds: 27 variants, all between 0.64 and 0.75. Ten trees do almost as well as 160.
- **It takes costs and delays.** 0.57 with five times the costs, 0.71 trading a day late.
- **No single stock makes it.** Take out any one and the lowest Sharpe is 0.70, without NVIDIA.

**Where it struggles**
- **It loses to QQQ.** In Sharpe and return, with a correlation of 0.95 and a beta of 0.88. After adjusting for the index, the alpha is −2.5% a year.
- **The model does nothing.** Replace it with equal weight and the Sharpe goes up a little, from 0.72 to 0.74.
- **The timing isn't the point.** Shuffle the dates of the same weights and they do as well or better 96% of the time.
- **Hard stretches.** Its one-year Sharpe fell to −1.1 in November 2022.
- **2026 so far.** +4.6% to 14 December, against +18.4% for equal weight and +3.2% for QQQ. One year is too short to change the verdict, and the engine never sees it before deciding.

## The verdict

**Not accepted by YGGDRASIL.**

It isn't a bad portfolio: half of the Nasdaq-100 at equal weight, with the same falls and almost the same return. But the model doesn't earn its place. It had to beat equal weight, momentum alone and a linear model, and it only beat the last one, trading more than half of the portfolio every month. The book's trees had ten times more stocks and inputs to learn from; with nine price and volume inputs on 98 stocks, these learned the past and nothing that carried over.

**[Open the full visual report](report.html)** (download and open in your browser).

---

## 🇪🇸 Español

**216 libros quant · Episodio 24 · Estrategia 21 de la serie · Libro 4:** Coqueret y Guida, *Machine Learning for Factor Investing*.

**La idea.** El libro repasa los modelos de aprendizaje automático, uno por capítulo, siempre para lo mismo: con lo que se sabe hoy de cada empresa, adivinar cuáles irán mejor. Casi ninguno mejora mucho a prever cero, y el propio libro lo dice. En el capítulo 12 lo junta todo en una cartera: 80 árboles encadenados (boosting), reentrenados cada mes, que compran la mitad del mercado con mejor previsión y baten al 1/N antes de costes. Nosotros hicimos la misma receta en el Nasdaq-100, con lo que se puede calcular con precio y volumen. Las reglas se fijaron antes de ver ningún resultado, también lo que contaría como éxito: batir a la vez al 1/N, al momentum solo y a un modelo lineal.

**Cómo juega.** Miembros reales del Nasdaq-100 de cada año, también los que desaparecieron después.

- **Entradas:** 9 de las 93 del libro (momentum, volatilidad, momentum dividido por volatilidad y volumen en dólares), convertidas cada mes en un puesto de 0 a 1.
- **Qué aprende:** la rentabilidad de los 12 meses siguientes, rebajada para las acciones más volátiles, solo con el 20 % mejor y el 20 % peor.
- **Con qué datos:** 60 meses que acaban 12 meses antes de cada decisión, para que todas las rentabilidades ya se conozcan.
- **Regla:** a partes iguales, la mitad con mejor previsión, un mes. 10 pb por lado.

Los árboles son nuestros. Con datos inventados, dan las mismas previsiones que XGBoost en las filas con las que entrenan.

**Qué aprendieron los árboles: el pasado.**

- En las filas que estudió, el modelo ordena las acciones con una correlación de 0,86. En los 12 meses siguientes, 0,01.
- De 2014 a principios de 2018 sí había algo (0,09 de media). Los modelos de principios de 2020 y finales de 2022 apuntaban al revés.
- Lo que más usan es la volatilidad (39 % de la ganancia) y el volumen en dólares (34 %). Lo que compran se parece mucho al índice entero, algo más tranquilo.

**Resultados 2013-2025.** Sharpe 0,72, 14,7 % al año y caída máxima del −33 %, cambiando el 58 % de la cartera cada mes. A partes iguales: 0,74, 15,2 % y −32 %. Momentum solo: 0,72. Modelo lineal: 0,68. QQQ: 0,88, 19,6 % y −35 %. De las tres cosas que tenía que batir, batió una. En 2026, hasta el 14 de diciembre, +4,6 % frente al +18,4 % del 1/N y el +3,2 % de QQQ.

**Dónde ayuda y dónde no.** Mejor que el 1/N en 7 de 13 años y que QQQ en 5. Lo mejor, 2025: +22,8 % frente a +17,0 %. Lo peor, 2020: +30,5 % frente a +39,5 %, con QQQ en +48,4 %.

**El motor.** 58 comprobaciones y 43 intentos contados.
- Lo bueno: datos y código limpios, no es suerte, y los ajustes casi no importan (27 variantes, todas entre 0,64 y 0,75; con 10 árboles rinde casi como con 160). Aguanta costes y retrasos y no depende de ninguna acción suelta.
- Lo malo: pierde con QQQ en Sharpe y rentabilidad, se mueve como el índice (correlación 0,95, alfa −2,5 % al año), sin el modelo sale un poco mejor (0,74) y los mismos pesos con las fechas barajadas lo hacen igual o mejor el 96 % de las veces.

**Veredicto: no aceptada por YGGDRASIL.** No es una mala cartera: medio Nasdaq-100 a partes iguales, con las mismas caídas y casi la misma rentabilidad. Pero el modelo no se gana el sitio. Tenía que batir al 1/N, al momentum solo y a un modelo lineal, y solo batió al último, cambiando más de la mitad de la cartera cada mes. Los árboles del libro tenían diez veces más acciones y más datos de cada una; con nueve entradas de precio y volumen y 98 acciones, estos aprendieron el pasado y nada que sirviera después.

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

<sub>Book: Guillaume Coqueret and Tony Guida, Machine Learning for Factor Investing, free to read at [mlfactor.com](https://www.mlfactor.com/). The strategy follows the portfolio backtest in chapter 12, with the label and sampling choices of chapter 4 and the boosted trees of chapter 6. Nasdaq-100 instead of about 1,200 US stocks, 9 of the 93 inputs, and our own implementation of the trees. Companies that stopped trading have prices adjusted for splits but not dividends. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
