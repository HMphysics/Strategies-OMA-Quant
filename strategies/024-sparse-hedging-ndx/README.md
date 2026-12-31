<div align="center">

# Strategy 24 · Sparse hedging on the Nasdaq-100

**216 Quant Books · Episode 27** · Book 4 · Coqueret and Guida, *Machine Learning for Factor Investing*

**[📖 Full episode on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-27-what)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2138593177346981962)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The idea

The last three strategies from this book asked a machine which stocks would go up. This one asks how much of each stock the others already tell you. If three stocks move together, owning plenty of all three is owning one thing three times. A stock that goes its own way earns a bigger place.

It comes from chapter 5 of *Machine Learning for Factor Investing*, which builds on Stevens (1998) and Goto and Xu (2015): the minimum variance portfolio can be built by regressing each stock on all the others, and a penalty on those regressions keeps most of the noise out. The rules were fixed before looking at any return, including what would count as a success: less volatility than equal weight, less than the book's classic minimum variance, and a Sharpe no lower than equal weight's.

![Same destination as equal weight, with fewer bumps](img/01_curvas.png)

## How it plays

| | |
|---|---|
| **Universe** | The Nasdaq-100 with each year's actual members, including the ones that later disappeared, and with 60 full months of history: 85 to 98 stocks a month |
| **Regressions** | Every month, each stock's last 60 monthly returns are explained with all the others through an elastic net, with the book's settings: mix 0.1 and penalty 0.1, on glmnet's scale. On average, 27 neighbors survive |
| **Weight** | Proportional to (1 − sum of the coefficients) ÷ variance of what's left unexplained. A stock that exaggerates its neighbors, with coefficients that add up to more than 1, would be negative: it stays at zero and the rest is scaled to 100% |
| **Rule** | Rebalanced every month. No shorts, no leverage |
| **Costs** | 10 bp per side |
| **Sample** | February 2010 to December 2025, plus 2026 as unseen data |

Differences with the book: it allows shorts, uses a growing window and works on a much wider set of US stocks. Ours is our own implementation. On made-up data it gives the same coefficients as scikit-learn, and with no penalty it returns the exact minimum variance portfolio.

## Who explains whom

31 December 2025. Stocks that move alike sit close together. The lines are the neighbors each one needs: gold when they move the same way, blue when they pull the other way.

![Who moves with whom in the Nasdaq-100](img/vecinas.gif)

Nvidia's 41 neighbors explain 75% of it, and it exaggerates them: when all of them move 1%, the regression expects about 1.5%. It gets nothing. PepsiCo has 19 neighbors that explain 37%, and what's left is quiet. It's the biggest position, 4.8%.

The portfolio holds about 73 stocks and never gave any of them more than 7%. ADP, Costco, Paychex and Microsoft were in it all 192 months. Nvidia, 33, never with more than 0.6%.

## Fewer neighbors, better answers

![Asking more stocks explains the past better, not the next month](img/03_vecinas.png)

How much of each stock's moves its neighbors explain, in the five years studied and in the month after: with 2 neighbors, 19% and 10%. With 8, 36% and 21%. With 15, 47% and 27%. With 27, the book's setting, 58% and 30%. With 42, 67% and 30%. With all of them, 78% and 27%.

## The record

| | Sharpe | CAGR | Vol | Max DD | Traded per month | 2026 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **A few neighbors (the strategy)** | **0.85** | **15.1%** | **16.7%** | **−31.0%** | **9%** | **13.8%** |
| No neighbors (inverse variance) | 0.81 | 15.1% | 17.7% | −31.1% | 7% | 13.7% |
| All the neighbors (ridge) | 0.82 | 14.4% | 16.4% | −30.4% | 14% | 14.4% |
| Classic minimum variance, the book's | 0.78 | 14.0% | 16.8% | −30.3% | 13% | 15.8% |
| Equal weight, reset when the members change | 0.75 | 15.1% | 19.5% | −30.8% | 5% | 13.2% |
| Equal weight, reset every month | 0.76 | 15.4% | 19.7% | −31.1% | 7% | 13.1% |
| QQQ buy and hold | 0.89 | 19.2% | 20.6% | −35.1% | 0% | 3.2% |

<sub>February 2010 to December 2025, same engine and costs for every line. 2026 is the return from January to 14 December, the last day of data. Sharpe over the T-bill rate.</sub>

![Three points less volatility for the same return](img/02_volatilidad.png)

It met its three conditions. Resampling the history 2,000 times, it has less volatility than equal weight every time, less than the classic portfolio 87% of the time and a better Sharpe than equal weight 92% of the time. Of the 2.8 points of volatility it saves against equal weight, 1.8 come from giving more to calm stocks and 1.0 from the neighbors.

**Against the book's table.** It measures monthly volatility, with shorts: 4.18% for equal weight, 3.35% for the classic portfolio, 2.67% for this one. We ran that version outside the engine, ignoring the cost of borrowing: 4.70%, 3.65% and 3.76%. The classic ends up a touch calmer here, with 35% of the portfolio in shorts instead of 10%, more than twice the trading and a Sharpe of 0.75 against 0.85.

## Where it helps and where it hurts

![Calmer than equal weight in 16 years out of 16](img/04_anios.png)

Calmer than equal weight in all 16 years. More profitable in 8, and more than QQQ in 4. In 2022 it lost 11.9%, against 22.4% for equal weight and 32.6% for QQQ. In the panic of March 2020 it fell 31%, the same as equal weight. And it misses the parties: in 2020 it made 21.2%, against 37.5% and 48.4%, and in 2023, 20.4% against 35.5% and 54.9%.

![It softened 2022. It did nothing for March 2020](img/05_caidas.png)

## What the engine checked

YGGDRASIL runs the same 58 checks on every strategy, and every variant we looked at counts against it: 32 attempts here, including twelve earlier strategies of ours on the same stocks or with the same idea.

![Checks by block](img/06_motor.png)

**Where it does well**
- **The data and the code are clean.** No look-ahead: cutting off the future leaves every earlier decision unchanged.
- **The positive Sharpe isn't luck**, even after counting the 32 attempts.
- **No setting breaks it.** More neighbors or fewer, a higher or lower penalty, three, four or five years of data: 15 variants, all between 0.81 and 0.86, all above equal weight.
- **Every piece does something.** Take out the neighbors, the sparsity or the whole model, and the Sharpe drops each time.
- **It takes costs and delays.** 0.82 with five times the costs, 0.84 trading a day late.
- **No single stock makes it.** Take out any one and the lowest Sharpe is 0.83, without Costco.

**Where it struggles**
- **It loses to QQQ.** Four points a year less and a slightly lower Sharpe. Beta of 0.73 and an alpha of +0.6% a year, too small to tell from zero.
- **There's no timing in it.** Shuffle the dates of the same weights and they do as well or better 86% of the time.
- **It moves with the market.** A correlation of 0.91 with QQQ.
- **Lately it has been harder.** From 2020 to 2025 its Sharpe is 0.53, against 0.56 for equal weight.
- **2026 so far.** +13.8% to 14 December, against +13.2% for equal weight and +3.2% for QQQ. One year is too short to change the verdict.

## The verdict

**🟡 A middle-ground strategy. It doesn't clear YGGDRASIL's bar, but it's the best we've taken from this book.**

Two answers again:

- **Our own test says yes.** It had to be calmer than equal weight and than the classic portfolio without giving up Sharpe. It was, and calmer than equal weight in every year of the sample.
- **The engine says no.** It asks whether you'd be better off here than in the index, and QQQ earned more, with a slightly better Sharpe. Moving less than the market isn't the same as knowing something the market doesn't.

Over the same years, 2013 to 2025, its Sharpe is 0.86, against 0.75 for the forest ([strategy 23](../023-random-forest-ndx)), 0.72 for the boosted trees ([21](../021-boosted-trees-ndx)) and 0.70 for the networks ([22](../022-neural-networks-ndx)). A small part of that is the list: asking for five years of history leaves a slightly better group of stocks, with equal weight at 0.77 instead of 0.74. To own these stocks, it's a better way than equal weight. To beat the index, it isn't enough.

**[Open the full visual report](report.html)** (download and open in your browser).

---

## 🇪🇸 Español

**216 libros quant · Episodio 27 · Estrategia 24 de la serie · Libro 4:** Coqueret y Guida, *Machine Learning for Factor Investing*.

**La idea.** Las tres estrategias anteriores de este libro le preguntaban a una máquina qué acciones iban a subir. Esta pregunta cuánto de cada acción cuentan ya las demás. Si tres acciones se mueven juntas, tener mucho de las tres es tener lo mismo tres veces. La que va a su aire se gana más sitio. Sale del capítulo 5, que sigue a Stevens (1998) y a Goto y Xu (2015): la cartera de mínima varianza se puede construir explicando cada acción con todas las demás, y una penalización en esas regresiones deja fuera la mayor parte del ruido. Las reglas se fijaron antes de ver ninguna rentabilidad, también lo que contaría como éxito: menos volatilidad que el 1/N, menos que la mínima varianza clásica del libro y un Sharpe no inferior al del 1/N.

**Cómo juega.** Miembros reales del Nasdaq-100 de cada año, también los que desaparecieron después, con 60 meses completos de historia.

- **Regresiones:** cada mes, las 60 últimas rentabilidades mensuales de cada acción se explican con todas las demás mediante un elastic net con los valores del libro (mezcla 0,1 y penalización 0,1). De media quedan 27 vecinas.
- **Peso:** proporcional a (1 − suma de coeficientes) ÷ varianza de lo que queda sin explicar. Las que exageran a sus vecinas, con coeficientes que suman más de 1, se quedan a cero.
- **Regla:** se rehace cada mes, sin cortos ni apalancamiento. 10 pb por lado.

Está programado por nosotros. Con datos inventados da los mismos coeficientes que scikit-learn.

**Quién explica a quién.** Al cierre de 2025, las 41 vecinas de Nvidia explican el 75 % de lo que hace, y Nvidia las exagera: si todas se mueven un 1 %, la regresión espera un 1,5 %. Se queda fuera. PepsiCo tiene 19 vecinas que explican el 37 %, y lo que sobra es tranquilo: es la posición más grande, un 4,8 %. La cartera lleva unas 73 acciones. ADP, Costco, Paychex y Microsoft estuvieron los 192 meses; Nvidia, 33 y nunca con más del 0,6 %.

**Menos vecinas, mejores respuestas.** Con todas las vecinas se explica el 78 % de los cinco años estudiados y el 27 % del mes siguiente. Con 27, las del libro, el 58 % y el 30 %. Con 2, el 19 % y el 10 %.

**Resultados 2010-2025.** Sharpe 0,85, 15,1 % al año, volatilidad del 16,7 % y caída máxima del −31,0 %, cambiando el 9 % de la cartera cada mes. A partes iguales: 0,75, 15,1 %, 19,5 % y −30,8 %. Mínima varianza clásica: 0,78 y 14,0 %. QQQ: 0,89, 19,2 %, 20,6 % y −35,1 %. Cumplió sus tres condiciones. De los 2,8 puntos de volatilidad que ahorra frente al 1/N, 1,8 vienen de dar más peso a las acciones tranquilas y 1,0 de las vecinas. En 2026, hasta el 14 de diciembre, +13,8 % frente al +13,2 % del 1/N y el +3,2 % de QQQ.

**Frente al libro.** Su tabla mide la volatilidad mensual, con cortos: 4,18 % el 1/N, 3,35 % la clásica y 2,67 % esta. Esa versión, fuera del motor y sin contar el préstamo de acciones, nos da 4,70 %, 3,65 % y 3,76 %. Aquí la clásica queda algo más tranquila, con un 35 % en cortos en lugar de un 10 %, más del doble de operaciones y un Sharpe de 0,75 frente a 0,85.

**Dónde ayuda y dónde no.** Más tranquila que el 1/N los 16 años. Más rentable en 8, y más que QQQ en 4. En 2022 perdió un 11,9 %, frente al 22,4 % del 1/N y el 32,6 % de QQQ. En el pánico de marzo de 2020 cayó un 31 %, igual que el 1/N. Y se pierde las fiestas: en 2023 ganó un 20,4 %, frente a 35,5 % y 54,9 %.

**El motor.** 58 comprobaciones y 32 intentos contados.
- Lo bueno: datos y código limpios, el Sharpe positivo no es suerte, las 15 variantes de ajustes quedan entre 0,81 y 0,86, todas por encima del 1/N, cada pieza aporta algo, aguanta costes (0,82 con cinco veces más) y retrasos, y no depende de ninguna acción suelta.
- Lo malo: gana 4 puntos menos al año que QQQ y con un Sharpe algo menor, se mueve con el mercado (correlación 0,91), los mismos pesos con las fechas barajadas lo hacen igual o mejor el 86 % de las veces, y de 2020 a 2025 su Sharpe (0,53) queda algo por debajo del 1/N (0,56).

**Veredicto: 🟡 estrategia media.** No pasa el listón de YGGDRASIL, pero es la mejor que hemos sacado de este libro.

- **Nuestra prueba dice que sí.** Prometía una cartera más tranquila sin perder Sharpe, y lo fue todos los años de la muestra.
- **El motor dice que no.** Pregunta si aquí se está mejor que en el índice, y QQQ ganó más, con un Sharpe algo mejor. Moverse menos que el mercado no es saber algo que el mercado no sepa.

En los mismos años, de 2013 a 2025, su Sharpe es 0,86, frente a 0,75 del bosque, 0,72 de los árboles encadenados y 0,70 de las redes. Para tener estas acciones es mejor forma que a partes iguales. Para batir al índice no basta.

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

<sub>Book: Guillaume Coqueret and Tony Guida, Machine Learning for Factor Investing, free to read at [mlfactor.com](https://www.mlfactor.com/). The strategy is the sparse hedging portfolio of chapter 5, which builds on Stevens (1998) and Goto and Xu (2015). Nasdaq-100 instead of a wide set of US stocks, a rolling window of 60 months instead of a growing one, no short positions, and our own implementation. Companies that stopped trading have prices adjusted for splits but not dividends. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
