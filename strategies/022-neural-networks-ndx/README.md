<div align="center">

# Strategy 22 · Ten neural networks on the Nasdaq-100

**216 Quant Books · Episode 25** · Book 4 · Coqueret and Guida, *Machine Learning for Factor Investing*

**[📖 Full episode on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-25-ten)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2137870600475730415)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The idea

Chapter 7 of *Machine Learning for Factor Investing* builds a small neural network that forecasts stock returns, and leaves a warning next to it: two networks with the same design can end up with very different predictions, because each one starts from random numbers.

So we trained ten and averaged them, and put them in the same portfolio as [strategy 21](../021-boosted-trees-ndx): the half of the Nasdaq-100 with the best forecasts. The rules were fixed before looking at any result, including what would count as a success: beating equal weight, a plain linear model and the boosted trees of strategy 21, all three.

![Ten networks, and none beats equal weight](img/01_curvas.png)

## How it plays

| | |
|---|---|
| **Universe** | The Nasdaq-100 with each year's actual members, including the ones that later disappeared. 85 to 101 stocks a month |
| **Inputs** | 9 of the book's 93: momentum over 12 and 6 months (skipping the last one), volatility over 1 and 3 years, momentum divided by volatility, and average dollar volume over 3, 6 and 12 months. Each month, each input becomes a ranking from 0 to 1 |
| **Target** | The return over the next 12 months, scaled down for the more volatile stocks |
| **Training** | The 60 month-ends that finish 12 months before the decision, so every 12-month return is already known: 5,484 to 5,980 rows. Once a year, at the December close |
| **Model** | 16 neurons (ReLU), 8 (tanh) and 1 output: 305 parameters. RMSprop, learning rate 0.001, 40 passes over the data in batches of 64. Ten networks that differ only in the random seed; the forecast is their average |
| **Rule** | Every month, equal weight in the stocks with a forecast above the median. No shorts, no leverage |
| **Costs** | 10 bp per side |
| **Sample** | January 2013 to December 2025, plus 2026 as unseen data |

The book's network has the same layers, 93 inputs and a one-month target, on about 1,200 US companies. It gets the direction right 54.6% of the time on its test data, the same as the penalized regression of its chapter 5. Ours is our own implementation. On made-up data, it ends up with the same weights as Keras.

## Ten networks, ten portfolios

Same data, same design, and the Sharpe goes from 0.64 to 0.74 depending on the random numbers each network started from. Averaging the ten gives 0.70, slightly better than the typical network alone (0.68). None of the ten beats equal weight.

![Same data, same recipe, ten different starting points](img/03_redes.png)

On which stocks to buy, they mostly agree: any two share 83% of their portfolio, and on 56% of the stocks all ten give the same answer.

## What the networks learned: almost a straight line

What each model likes every December, across volatility and momentum, with volume held in the middle. Gold is buy, blue is avoid, the white line is neutral. Left, the ten networks. Right, a linear model trained on the same rows.

![What the networks and the linear model like, December by December](img/mapa.gif)

The networks draw curves, and the curves change every year. Even so, 69% of what they say about each month's stocks can be written as a straight line (23% for the trees of strategy 21), and they buy the same stocks as the linear model 81% of the time.

![Less memory, a bit more sense, and still not enough](img/02_aprende.png)

They memorized much less than the trees and did a little better on the next 12 months: a rank correlation of 0.07 against 0.01. The linear model got 0.08. All of that is measured on the training target, which scales down volatile stocks. On plain 12-month returns, the networks' forecast scores 0.00.

What they buy: calmer, larger stocks, around the 39th percentile of volatility and the 57th of dollar volume.

## The record

| | Sharpe | CAGR | Vol | Max DD | Traded per month | 2026 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **Ten networks (the strategy)** | **0.70** | **14.2%** | **19.4%** | **−35.1%** | **30%** | **13.9%** |
| Linear model (ridge), same data | 0.69 | 14.4% | 19.8% | −35.1% | 28% | 5.0% |
| Boosted trees ([strategy 21](../021-boosted-trees-ndx)) | 0.72 | 14.7% | 19.5% | −33.2% | 58% | 4.6% |
| One network (the first) | 0.68 | 14.2% | 20.1% | −35.2% | 34% | 12.7% |
| Ten networks with a 1-month target | 0.75 | 14.8% | 18.4% | −29.9% | 34% | 3.8% |
| Ten networks, target not scaled by volatility | 0.62 | 14.0% | 22.9% | −43.0% | 35% | 8.9% |
| Equal weight, reset when the members change | 0.74 | 15.2% | 19.6% | −32.2% | 4% | 18.4% |
| Equal weight, reset every month | 0.73 | 15.0% | 19.8% | −32.6% | 8% | 12.9% |
| QQQ buy and hold | 0.88 | 19.6% | 20.8% | −35.1% | 0% | 3.2% |

<sub>January 2013 to December 2025, same engine and costs for every line. 2026 is the return from January to 14 December, the last day of data. Sharpe over the T-bill rate.</sub>

It beat one of the three things it had to beat, the linear model, by two thousandths (0.696 against 0.694). The networks with a 1-month target, the book's own choice, come out slightly above equal weight. They were on our list of variants from the start, but choosing them now, after seeing the results, would be cheating, and their 2026 is far behind.

![305 parameters, and the same Sharpe as a straight line](img/05_comparacion.png)

## Where it helps and where it hurts

It beat equal weight in 5 of 13 years and QQQ in 4. Its best year against equal weight was 2023, +44.4% against +35.4%. The worst was 2020: +27.0% against +39.5%, with QQQ at +48.4%. The worst month was April 2022, −13.2%, and the worst fall ended in October 2022.

![Calmer stocks, and still the index's falls](img/04_caidas.png)

## What the engine checked

YGGDRASIL runs the same 58 checks on every strategy, and every variant we looked at counts against it: 43 attempts here, including nine earlier strategies of ours on the same stocks or with the same idea.

![Checks by block](img/06_motor.png)

**Where it does well**
- **The data and the code are clean.** No look-ahead: cutting off the future at 15 different dates leaves every earlier decision unchanged.
- **Not a lucky draw.** After counting the 43 attempts, a positive Sharpe survives.
- **No setting breaks it.** More or fewer neurons, 10 passes or 160, slower or faster learning, one network or ten, retraining every month or every year, buying a third or two thirds: 28 variants, all between 0.62 and 0.73.
- **It takes costs and delays.** 0.62 with five times the costs, 0.68 trading a day late.
- **No single stock makes it.** Take out any one and the lowest Sharpe is 0.68, without Netflix.

**Where it struggles**
- **It loses to QQQ.** In Sharpe and return, with a correlation of 0.95 and a beta of 0.89. After adjusting for the index, the alpha is −3.1% a year.
- **It does better without the model.** Replace it with equal weight and the Sharpe goes up, from 0.70 to 0.74. None of the 28 settings reaches that 0.74.
- **The timing isn't the point.** Shuffle the dates of the same weights and they do as well or better more than 99% of the time.
- **Hard stretches.** Its one-year Sharpe fell to −1.1 in November 2022.
- **2026 so far.** +13.9% to 14 December, against +18.4% for equal weight and +3.2% for QQQ. One year is too short to change the verdict, and the engine never sees it before deciding.

## The verdict

**🟡 A middle-ground strategy. It doesn't clear YGGDRASIL's bar, but it isn't a bad strategy either.**

It didn't pass, for two separate reasons:

- **The engine says no.** A Sharpe of 0.70 isn't enough for it, shuffling the dates of the trades doesn't make the result any worse, and QQQ earned more with the same falls. The linear model plays no part in that.
- **Our own test says no too.** Before looking, we wrote down that it had to beat equal weight, the linear model and the trees. It beat the linear model, by two thousandths, and lost to the other two.

It stays in the middle ground because it isn't a bad portfolio: the positive Sharpe isn't luck, it made money in 11 of 13 years, no setting breaks it and no single stock makes it. The trees of [strategy 21](../021-boosted-trees-ndx) had a slightly higher Sharpe, 0.72, but they learned the past by heart and traded 58% of the portfolio every month. The networks memorized much less and traded half as much.

What keeps it below the bar is that most of what the networks learned is a straight line, and a linear regression gets to the same place. With nine price and volume inputs on about a hundred large companies, we didn't find curves that last.

**[Open the full visual report](report.html)** (download and open in your browser).

---

## 🇪🇸 Español

**216 libros quant · Episodio 25 · Estrategia 22 de la serie · Libro 4:** Coqueret y Guida, *Machine Learning for Factor Investing*.

**La idea.** El capítulo 7 construye una red neuronal pequeña que prevé la rentabilidad de cada acción, y avisa de algo: dos redes con el mismo diseño pueden dar previsiones muy distintas, porque cada una empieza con números al azar. Así que entrenamos diez y usamos su media, en la misma cartera que la [estrategia 21](../021-boosted-trees-ndx): la mitad del Nasdaq-100 con mejor previsión. Las reglas se fijaron antes de ver ningún resultado, también lo que contaría como éxito: batir a la vez al 1/N, a un modelo lineal y a los árboles de la estrategia 21.

**Cómo juega.** Miembros reales del Nasdaq-100 de cada año, también los que desaparecieron después.

- **Entradas:** 9 de las 93 del libro (momentum, volatilidad, momentum dividido por volatilidad y volumen en dólares), convertidas cada mes en un puesto de 0 a 1.
- **Qué aprende:** la rentabilidad de los 12 meses siguientes, rebajada para las acciones más volátiles.
- **La red:** 16 neuronas, 8 y una salida; 305 parámetros. Diez redes que solo cambian en los números al azar con los que empiezan.
- **Cuándo:** se entrenan una vez al año, al cierre de diciembre, con 60 meses que acaban 12 meses antes.
- **Regla:** cada mes, a partes iguales, la mitad con mejor previsión. 10 pb por lado.

La red está programada por nosotros. Con datos inventados llega a los mismos pesos que Keras.

**Diez redes, diez carteras.** Mismos datos y mismo diseño, y el Sharpe va de 0,64 a 0,74 según los números con los que empezó cada una. La media de las diez da 0,70. Ninguna bate al 1/N.

**Qué aprendieron: casi una línea recta.**

- El 69 % de lo que dicen las redes sobre las acciones de cada mes cabe en una línea recta. En los árboles era el 23 %.
- Compran las mismas acciones que el modelo lineal el 81 % de las veces.
- Memorizan mucho menos que los árboles y aciertan algo más los 12 meses siguientes (0,07 frente a 0,01). El modelo lineal, 0,08.
- Compran acciones más tranquilas y más grandes que la media del índice.

**Resultados 2013-2025.** Sharpe 0,70, 14,2 % al año y caída máxima del −35 %, cambiando el 30 % de la cartera cada mes. Modelo lineal: 0,69. Árboles: 0,72. A partes iguales: 0,74, 15,2 % y −32 %. QQQ: 0,88, 19,6 % y −35 %. De las tres cosas que tenía que batir, batió una, el modelo lineal, por dos milésimas. En 2026, hasta el 14 de diciembre, +13,9 % frente al +18,4 % del 1/N y el +3,2 % de QQQ.

**Dónde ayuda y dónde no.** Mejor que el 1/N en 5 de 13 años y que QQQ en 4. Lo mejor, 2023: +44,4 % frente a +35,4 %. Lo peor, 2020: +27,0 % frente a +39,5 %, con QQQ en +48,4 %.

**El motor.** 58 comprobaciones y 43 intentos contados.
- Lo bueno: datos y código limpios, no es suerte, aguanta costes y retrasos y no depende de ninguna acción suelta. Las 28 variantes de ajustes quedan entre 0,62 y 0,73.
- Lo malo: pierde con QQQ en Sharpe y rentabilidad, se mueve como el índice (correlación 0,95, alfa −3,1 % al año), sin el modelo sale mejor (0,74, más que cualquiera de las 28 variantes) y los mismos pesos con las fechas barajadas lo hacen igual o mejor más del 99 % de las veces.

**Veredicto: 🟡 estrategia media.** No pasa el listón de YGGDRASIL, pero tampoco es mala.

No pasa por dos motivos distintos:

- **El motor dice que no.** Un Sharpe de 0,70 no le basta, barajar las fechas de las operaciones no empeora el resultado y QQQ ganó más con las mismas caídas. El modelo lineal no cuenta para eso.
- **Nuestra prueba también dice que no.** Antes de mirar escribimos que tenía que batir al 1/N, al modelo lineal y a los árboles. Batió al modelo lineal, por dos milésimas, y perdió con los otros dos.

Se queda en media porque no es una mala cartera: el Sharpe positivo no es suerte, ganó dinero en 11 de 13 años, ningún ajuste la rompe y no depende de ninguna acción suelta. Los árboles de la [estrategia 21](../021-boosted-trees-ndx) tenían un Sharpe algo mayor, 0,72, pero se aprendían el pasado de memoria y cambiaban el 58 % de la cartera cada mes. Las redes memorizan mucho menos y operan la mitad.

Lo que la deja por debajo del listón es que casi todo lo que aprenden es una línea recta, y una regresión lineal llega al mismo sitio. Con nueve entradas de precio y volumen y unas cien empresas grandes, no encontramos curvas que duren.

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

<sub>Book: Guillaume Coqueret and Tony Guida, Machine Learning for Factor Investing, free to read at [mlfactor.com](https://www.mlfactor.com/). The network is the one in chapter 7, placed in the portfolio of chapter 12. Nasdaq-100 instead of about 1,200 US stocks, 9 of the 93 inputs, a 12-month target instead of one month, ten networks instead of one, and our own implementation. Companies that stopped trading have prices adjusted for splits but not dividends. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
