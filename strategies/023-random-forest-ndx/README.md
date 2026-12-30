<div align="center">

# Strategy 23 · A random forest on the Nasdaq-100

**216 Quant Books · Episode 26** · Book 4 · Coqueret and Guida, *Machine Learning for Factor Investing*

**[📖 Full episode on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-26-the)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2138421716355559769)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The idea

The boosted trees of [strategy 21](../021-boosted-trees-ndx) learned the past almost by heart and knew nothing about the year that followed. The classic remedy is a random forest: plant many trees, make sure each one sees something different, and average them. Chapter 6 of *Machine Learning for Factor Investing* builds one.

We put it in the same portfolio: the half of the Nasdaq-100 with the best forecasts. The rules were fixed before looking at any result, including what would count as a success: beating equal weight, a plain linear model and the boosted trees, all three.

![Forty trees, one forest, and the same line as equal weight](img/01_curvas.png)

## How it plays

| | |
|---|---|
| **Universe** | The Nasdaq-100 with each year's actual members, including the ones that later disappeared. 85 to 101 stocks a month |
| **Inputs** | 9 of the book's 93: momentum over 12 and 6 months (skipping the last one), volatility over 1 and 3 years, momentum divided by volatility, and average dollar volume over 3, 6 and 12 months. Each month, each input becomes a ranking from 0 to 1 |
| **Target** | The return over the next 12 months, scaled down for the more volatile stocks. Only the best and worst 20% of the rows are used |
| **Training** | Every month, on the 60 month-ends that finish 12 months before the decision, so every 12-month return is already known: 2,194 to 2,396 rows |
| **Model** | 40 trees. Each one sees half of the rows, without replacement. At every split, 3 of the 9 inputs are drawn and the best is used. At least 2.5% of its rows in every leaf, no depth limit. The forecast is the average of the 40 |
| **Rule** | Every month, equal weight in the stocks with a forecast above the median. No shorts, no leverage |
| **Costs** | 10 bp per side |
| **Sample** | January 2013 to December 2025, plus 2026 as unseen data |

The book's forest also has 40 trees, with 93 inputs and a one-month target, on about 1,200 US companies. It gets the direction right 53.7% of the time on its test data; the single tree a few pages earlier gets 54.2%. The authors prefer forests for a practical reason: a small tree gives the same forecast to many stocks at once, and tied stocks can't be ranked. Ours is our own implementation. On made-up data, it builds the same trees as scikit-learn.

## One tree, forty trees

How the forest of December 2025 was built, across volatility and momentum, with volume held in the middle. Gold is buy, blue is avoid. Left, each tree alone. Right, the average so far.

![Growing a forest, one tree at a time](img/bosque.gif)

One tree sees blocks with hard edges, and the next one draws them somewhere else: two trees of the same forest agree on 61% of what they buy, when a coin would give 50%. Alone, a tree trades 84% of the portfolio every month, and its Sharpe goes from 0.62 to 0.80 depending on which of the 40 you follow (0.71 on average). Together they trade 36% and get 0.75.

## The more it remembers, the less it sees coming

![The more a model remembers, the less it sees coming](img/02_aprende.png)

Rank correlation between the forecast and what happened, on the past each model studied and on the next 12 months: boosted trees 0.63 and 0.01, this forest 0.36 and 0.05, the networks of [strategy 22](../022-neural-networks-ndx) 0.25 and 0.07, the linear model 0.16 and 0.07. All of that is measured on the training target, which scales down volatile stocks. On plain 12-month returns, the forest scores 0.01.

What it looks at: dollar volume (40% of what the trees gained from their splits), volatility (36%) and momentum (24%). What it buys: calmer stocks, around the 40th percentile of volatility, with a bit more momentum and size than the index.

## The record

| | Sharpe | CAGR | Vol | Max DD | Traded per month | 2026 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **Random forest (the strategy)** | **0.75** | **15.2%** | **19.0%** | **−30.5%** | **36%** | **2.1%** |
| Linear model (ridge), same rows | 0.68 | 14.2% | 20.3% | −36.3% | 31% | 10.5% |
| Boosted trees ([strategy 21](../021-boosted-trees-ndx)) | 0.72 | 14.7% | 19.5% | −33.2% | 58% | 4.6% |
| Ten networks ([strategy 22](../022-neural-networks-ndx)) | 0.70 | 14.2% | 19.4% | −35.1% | 30% | 13.9% |
| One tree (the first) | 0.72 | 14.8% | 19.5% | −30.7% | 84% | 6.0% |
| Forest with a 1-month target | 0.76 | 15.3% | 18.9% | −32.0% | 59% | 15.2% |
| Forest, all rows instead of the extremes | 0.75 | 15.0% | 18.8% | −31.3% | 35% | 7.4% |
| Forest, target not scaled by volatility | 0.67 | 14.6% | 21.6% | −42.5% | 40% | 4.7% |
| Equal weight, reset when the members change | 0.74 | 15.2% | 19.6% | −32.2% | 4% | 18.4% |
| Equal weight, reset every month | 0.73 | 15.0% | 19.8% | −32.6% | 8% | 12.9% |
| QQQ buy and hold | 0.88 | 19.6% | 20.8% | −35.1% | 0% | 3.2% |

<sub>January 2013 to December 2025, same engine and costs for every line. 2026 is the return from January to 14 December, the last day of data. Sharpe over the T-bill rate.</sub>

It beat the three things it had to beat: 0.754 against 0.737 (equal weight), 0.678 (linear model) and 0.719 (boosted trees). It's the first model from this book to do it. The forest with a 1-month target, the book's own choice, comes out slightly higher. It was on our list of variants from the start, and we don't switch to it after seeing the results.

![Ahead of the three it had to beat, by very little](img/05_comparacion.png)

## Twenty more draws

A forest is built on random draws: which rows each tree sees and which inputs it can use. We had written down beforehand that we'd grow it 20 more times with other draws, to see how much of the result was luck.

![Same forest, twenty more draws: a coin toss](img/03_sorteos.png)

The Sharpe goes from 0.71 to 0.78. Ten of the 20 beat equal weight and ten don't. (That is equal weight reset when the members change, the yardstick we had fixed. Reset every month, it scores 0.73 and the forest wins in 17.) The forest does beat the linear model in all 20 and the boosted trees in 18. So averaging trees works better here than chaining them, but the edge over equal weight is a coin toss.

## Where it helps and where it hurts

It beat equal weight in 6 of 13 years and QQQ in 2. Its best year against equal weight was 2015, +9.4% against +3.7%. The worst was 2023: +27.4% against +35.4%, with QQQ at +54.9%. In 2022 it lost 20.1%, against 24.3% for equal weight and 32.6% for QQQ. The worst month was April 2022, −11.0%, and the worst fall was the one of March 2020.

![A little less pain in 2022, the same in 2020](img/04_caidas.png)

## What the engine checked

YGGDRASIL runs the same 58 checks on every strategy, and every variant we looked at counts against it: 47 attempts here, including ten earlier strategies of ours on the same stocks or with the same idea.

![Checks by block](img/06_motor.png)

**Where it does well**
- **The data and the code are clean.** No look-ahead: cutting off the future at 15 different dates leaves every earlier decision unchanged.
- **The positive Sharpe isn't luck.** It survives after counting the 47 attempts. What's luck is the edge over equal weight.
- **No setting breaks it.** Ten trees or 160, one input per question or all nine, bigger or smaller endings, three or four years of data, buying a third or two thirds: 29 variants, all between 0.70 and 0.84.
- **It takes costs and delays.** 0.66 with five times the costs, 0.75 trading a day late.
- **No single stock makes it.** Take out any one and the lowest Sharpe is 0.73, without Tesla.

**Where it struggles**
- **It loses to QQQ.** In Sharpe and return, with a correlation of 0.95 and a beta of 0.87. After adjusting for the index, the alpha is −1.9% a year.
- **The model adds next to nothing.** Replace it with equal weight and the return is the same, with a Sharpe of 0.74.
- **The timing isn't the point.** Shuffle the dates of the same weights and they do as well or better more than 99% of the time.
- **Hard stretches.** Its one-year Sharpe fell to −1.0 in November 2022.
- **2026 so far.** +2.1% to 14 December, against +18.4% for equal weight and +3.2% for QQQ. The 20 extra draws are between +2% and +8%. One year is too short to change the verdict, and the engine never sees it before deciding.

The best of those 29 variants bought only the top third: 0.84, and 17.2% a year. It's tempting. It's also the winner picked out of 29 after the race, and QQQ is still ahead of it, so it stays where it was, on the list.

## The verdict

**🟡 A middle-ground strategy. It doesn't clear YGGDRASIL's bar, but it isn't a bad strategy either.**

This time there are two answers, and they don't agree:

- **Our own test says yes.** Before looking, we wrote down that it had to beat equal weight, the linear model and the boosted trees. It beat all three.
- **The engine says no.** A Sharpe of 0.75 isn't enough for it, shuffling the dates of the trades doesn't make the result any worse, and QQQ earned 4.4 points more a year. Our test only tells us whether the idea does what it promised. The engine decides whether it's good enough.

The 20 extra draws say how much our yes is worth: quite a lot against the boosted trees, nothing against equal weight.

It stays in the middle ground because it's the best of the three models we've taken from this book. It has the highest Sharpe and the smallest fall, it made money in 11 of 13 years, no setting breaks it and no single stock makes it. What it doesn't do is know something about these stocks that equal weight doesn't.

**[Open the full visual report](report.html)** (download and open in your browser).

---

## 🇪🇸 Español

**216 libros quant · Episodio 26 · Estrategia 23 de la serie · Libro 4:** Coqueret y Guida, *Machine Learning for Factor Investing*.

**La idea.** Los árboles de la [estrategia 21](../021-boosted-trees-ndx) se aprendían el pasado casi de memoria y no sabían nada del año siguiente. El remedio clásico es un random forest: plantar muchos árboles, hacer que cada uno vea algo distinto y quedarse con la media. El capítulo 6 del libro construye uno. Lo pusimos en la misma cartera: la mitad del Nasdaq-100 con mejor previsión. Las reglas se fijaron antes de ver ningún resultado, también lo que contaría como éxito: batir a la vez al 1/N, a un modelo lineal y a los árboles de la estrategia 21.

**Cómo juega.** Miembros reales del Nasdaq-100 de cada año, también los que desaparecieron después.

- **Entradas:** 9 de las 93 del libro (momentum, volatilidad, momentum dividido por volatilidad y volumen en dólares), convertidas cada mes en un puesto de 0 a 1.
- **Qué aprende:** la rentabilidad de los 12 meses siguientes, rebajada para las acciones más volátiles, solo con el 20 % mejor y el 20 % peor.
- **El bosque:** 40 árboles. Cada uno ve la mitad de las filas, en cada pregunta elige entre 3 de las 9 entradas, sorteadas, y ninguna hoja puede tener menos del 2,5 % de sus filas.
- **Cuándo:** se entrena cada mes con 60 meses que acaban 12 meses antes.
- **Regla:** cada mes, a partes iguales, la mitad con mejor previsión. 10 pb por lado.

El bosque está programado por nosotros. Con datos inventados construye los mismos árboles que scikit-learn.

**Un árbol y cuarenta.** Un árbol solo ve bloques con bordes duros, y el siguiente los dibuja en otro sitio: dos árboles del mismo bosque coinciden en el 61 % de lo que compran, cuando al azar sería el 50 %. Por su cuenta, un árbol cambia el 84 % de la cartera cada mes y su Sharpe va de 0,62 a 0,80 según cuál se siga. Juntos cambian el 36 % y dan 0,75.

**Cuanto más recuerda, menos ve venir.** Correlación entre la previsión y lo que pasó, en lo que estudió cada modelo y en los 12 meses siguientes:

- Árboles encadenados: 0,63 y 0,01.
- Este bosque: 0,36 y 0,05.
- Redes de la [estrategia 22](../022-neural-networks-ndx): 0,25 y 0,07.
- Modelo lineal: 0,16 y 0,07.

**Resultados 2013-2025.** Sharpe 0,75, 15,2 % al año y caída máxima del −30,5 %, cambiando el 36 % de la cartera cada mes. A partes iguales: 0,74, 15,2 % y −32,2 %. Modelo lineal: 0,68. Árboles encadenados: 0,72. QQQ: 0,88, 19,6 % y −35,1 %. Batió a las tres cosas que tenía que batir, y es el primer modelo de este libro que lo hace. En 2026, hasta el 14 de diciembre, +2,1 % frente al +18,4 % del 1/N y el +3,2 % de QQQ.

**Veinte sorteos más.** Un bosque se construye con sorteos. Teníamos escrito de antemano que lo plantaríamos otras 20 veces con sorteos distintos, para ver cuánto había de suerte. El Sharpe va de 0,71 a 0,78: diez baten al 1/N y diez no (si el 1/N también se rebalancea cada mes, su Sharpe baja a 0,73 y el bosque gana en 17). Al modelo lineal lo bate en los 20 y a los árboles encadenados en 18. Hacer la media de los árboles funciona aquí mejor que encadenarlos, pero la ventaja sobre el 1/N es una moneda al aire.

**Dónde ayuda y dónde no.** Mejor que el 1/N en 6 de 13 años y que QQQ en 2. Lo mejor, 2015: +9,4 % frente a +3,7 %. Lo peor, 2023: +27,4 % frente a +35,4 %, con QQQ en +54,9 %. En 2022 perdió un 20,1 %, menos que el 1/N (24,3 %) y que QQQ (32,6 %).

**El motor.** 58 comprobaciones y 47 intentos contados.
- Lo bueno: datos y código limpios, el Sharpe positivo no es suerte, aguanta costes (0,66 con cinco veces más) y retrasos, y no depende de ninguna acción suelta. Las 29 variantes de ajustes quedan entre 0,70 y 0,84. La mejor compra solo el tercio de arriba, pero elegirla ahora sería escoger al ganador después de la carrera.
- Lo malo: pierde con QQQ en Sharpe y rentabilidad, se mueve como el índice (correlación 0,95, alfa −1,9 % al año), sin el modelo se gana lo mismo y los mismos pesos con las fechas barajadas lo hacen igual o mejor más del 99 % de las veces.

**Veredicto: 🟡 estrategia media.** No pasa el listón de YGGDRASIL, pero tampoco es mala.

Esta vez hay dos respuestas y no coinciden:

- **Nuestra prueba dice que sí.** Antes de mirar escribimos que tenía que batir al 1/N, al modelo lineal y a los árboles encadenados. Batió a los tres.
- **El motor dice que no.** Un Sharpe de 0,75 no le basta, barajar las fechas de las operaciones no empeora el resultado y QQQ ganó 4,4 puntos más al año. Nuestra prueba solo dice si la idea hace lo que prometía. Si es bastante buena lo decide el motor.

Los 20 sorteos dicen cuánto vale nuestro sí: bastante frente a los árboles encadenados y nada frente al 1/N.

Se queda en media porque es el mejor de los tres modelos que hemos sacado de este libro. Tiene el Sharpe más alto y la caída más pequeña, ganó dinero en 11 de 13 años, ningún ajuste la rompe y no depende de ninguna acción suelta. Lo que no hace es saber de estas acciones algo que el 1/N no sepa.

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

<sub>Book: Guillaume Coqueret and Tony Guida, Machine Learning for Factor Investing, free to read at [mlfactor.com](https://www.mlfactor.com/). The forest is the one in chapter 6, placed in the portfolio of chapter 12. Nasdaq-100 instead of about 1,200 US stocks, 9 of the 93 inputs, a 12-month target instead of one month, and our own implementation. Each tree sees half of the rows, and the leaf size and the number of inputs drawn keep the book's proportions. Companies that stopped trading have prices adjusted for splits but not dividends. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
