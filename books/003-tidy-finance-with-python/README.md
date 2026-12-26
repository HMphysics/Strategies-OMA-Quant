<div align="center">

# Book 3 · Closed · Three strategies side by side

**216 Quant Books · Episodes 20 to 23** · Book 3 of 216 · Christoph Frey, Christoph Scheuch, Stefan Voigt and Patrick Weiss, *Tidy Finance with Python* (Chapman and Hall/CRC, 2024)

**[📖 Episode 23, closing the book](https://hmaquant.substack.com/p/216-quant-books-episode-23-closing)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2136946962536476934)** · **[📖 Episode 20](https://hmaquant.substack.com/p/216-quant-books-episode-20-the)** · **[📖 Episode 21](https://hmaquant.substack.com/p/216-quant-books-episode-21-the)** · **[📖 Episode 22](https://hmaquant.substack.com/p/216-quant-books-episode-22-the)** · **[📚 The book, free online](https://www.tidy-finance.org/)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The book

A hands-on course in empirical finance, free online, with the code for every chapter in R and Python side by side. It builds the academic stock databases (CRSP and Compustat) from scratch and reproduces the classics on them: betas, size and value sorts, the Fama-French factors, Fama-MacBeth regressions, machine learning for factor selection.

Two things make it different from the first two books on the shelf. It has a whole chapter on p-hacking: 48 reasonable ways to measure the size premium give anything from 0.04% to 1.6% a month. And it ends with an out-of-sample backtest that includes trading costs, which is where this series starts.

## The three strategies

![Each model, its 1/N and the index](img/01_marcador.png)

| # | Strategy | Chapter | Years | Sharpe | 1/N Sharpe | Index Sharpe | Max DD | Index DD | 2026 Sharpe | Verdict | File |
|:-:|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 18 | Mean-variance with a turnover penalty, nine sectors | Constrained Optimization and Backtesting | 2009-2025 | 0.74 | 0.74 | 0.78 (SPY) | −34.5% | −33.7% | 1.29 | Not accepted | [open](../../strategies/018-mean-variance-turnover-penalty) |
| 19 | Parametric portfolio policy on the Nasdaq-100 | Parametric Portfolio Policies | 2010-2025 | 0.78 | 0.73 | 0.89 (QQQ) | −38.1% | −35.1% | 1.58 | Not accepted | [open](../../strategies/019-parametric-portfolio-policy) |
| 20 | Elastic net sector picks | Factor Selection via Machine Learning | 2010-2025 | 0.72 | 0.72 | 0.77 (SPY) | −35.8% | −33.7% | 1.69 | Not accepted | [open](../../strategies/020-elastic-net-sector-picks) |

<sub>10 bp per side. 1/N: the same universe in equal weights (the nine sector ETFs for 18 and 20, the Nasdaq-100 members of each year for 19). Index: buying SPY or QQQ (as marked) over the same years. 2026 is unseen data. Sharpe over the T-bill rate.</sub>

## Why the models added so little

Two of the three ended exactly at their 1/N. The turnover penalty never changed the portfolio in 204 month-ends: with monthly data, the risk it could save by moving was about four times smaller than the cost of moving. The elastic net shrank to each sector's historical average and held all nine sectors in most months. The parametric policy beat its 1/N, as in the book, but its tilt ended up towards the largest stocks, which is what QQQ already does at no cost.

## All three at the same risk

![All three at 10% volatility](img/libro3.gif)

Scaled to 10% volatility over February 2010 to 2025, the years all three share, SPY ends at 4.01x and QQQ at 4.73x. The parametric policy ends at 3.96x, the turnover penalty at 3.75x and the elastic net at 3.69x. The scaling uses each strategy's volatility over the whole period: an illustration, not a portfolio you could have traded.

## What moves with what

![Correlations](img/03_correlaciones.png)

Three models, three ways of holding the market: the turnover penalty has a correlation of 0.99 with SPY, the elastic net 0.98 with it, and the parametric policy 0.95 with QQQ.

## The chapter we didn't trade: p-hacking

![IWM minus SPY over every window](img/04_phacking.png)

The book measures the size premium 48 reasonable ways and gets 48 positive answers, from 0.04% to 1.6% a month. With two ETFs anyone can buy it's starker: IWM minus SPY over the 276 windows of three years or more since 2001 runs from +10.1% a year (2001-2003) to −9.3% a year (2023-2025), and small caps won in only 37% of them. That's why every rule in this series is fixed before the first backtest, and why the engine counts every attempt.

## The verdict on book 3

**Zero accepted, zero middle grounds, three not accepted.**

None of the three is a bad strategy: each earned roughly what the market earned, but not because of its model. The best hands-on course on the shelf so far and the most useful for testing your own ideas; not a source of strategies, and it doesn't pretend to be.

Three books in: 20 strategies, 1 accepted, 6 middle grounds, 13 not accepted. **Next: book 4, Guillaume Coqueret and Tony Guida's *Machine Learning for Factor Investing*.**

---

## 🇪🇸 Español

**216 libros quant · Episodios 20 a 23 · Cierre del libro 3:** Frey, Scheuch, Voigt y Weiss, *Tidy Finance with Python* (Chapman and Hall/CRC, 2024).

**El libro.** Un curso práctico de finanzas empíricas, gratis en internet, con el código de cada capítulo en R y en Python. Construye desde cero las bases de datos académicas de acciones y reproduce los clásicos: betas, carteras por tamaño y valor, los factores de Fama-French y las regresiones de Fama-MacBeth. Tiene un capítulo entero sobre p-hacking (48 formas razonables de medir la prima de tamaño dan entre un 0,04 % y un 1,6 % al mes) y acaba con un backtest fuera de muestra con costes, que es por donde empieza la serie.

**Las tres estrategias.**
- **[Estrategia 18 · Media-varianza con penalización de rotación en los nueve sectores](../../strategies/018-mean-variance-turnover-penalty)**: en 17 años no cambió la cartera ni una vez; es el 1/N comprado en 2009. Sharpe 0,74, igual que el 1/N, frente a 0,78 del SPY. No aceptada.
- **[Estrategia 19 · Política paramétrica de cartera en el Nasdaq-100](../../strategies/019-parametric-portfolio-policy)**: cada mes reparte el Nasdaq-100 a partes iguales y lo inclina hacia el momentum y el tamaño con el θ que mejor habría funcionado hasta entonces. Siempre quiso momentum; con el tamaño cambió de bando en 2015. Sharpe 0,78 frente a 0,73 del 1/N y 0,89 del QQQ. No aceptada.
- **[Estrategia 20 · Elastic net para elegir sectores](../../strategies/020-elastic-net-sector-picks)**: cada mes prevé los nueve sectores del S&P 500 con los predictores de Goyal-Welch y dos factores, y se queda con los de previsión positiva. La penalización dejó casi solo la media de cada sector, así que rinde como los nueve a partes iguales. Sharpe 0,72, igual que el 1/N, frente a 0,77 del SPY. No aceptada.

**El cierre (episodio 23).** Dos de los tres modelos acaban justo en su 1/N y el tercero lo bate, pero no al QQQ. A igual riesgo (10 % de volatilidad, de febrero de 2010 a 2025), el SPY acaba en 4,01x y el QQQ en 4,73x; la política paramétrica en 3,96x, la penalización de rotación en 3,75x y el elastic net en 3,69x. Las tres son la bolsa con otra forma (correlación de 0,95 a 0,99 con su índice). Y el p-hacking con ETFs: IWM menos SPY en las 276 ventanas de tres años o más desde 2001 va de +10,1 % al año (2001-2003) a −9,3 % al año (2023-2025); las pequeñas ganan solo en el 37 %.

**Veredicto del libro 3: cero aceptadas, cero medias, tres no aceptadas.** Ninguna es mala: las tres ganan más o menos lo que gana el mercado, pero no gracias a su modelo. El mejor curso práctico de la estantería hasta ahora; como fuente de estrategias no da, ni lo pretende. Tras tres libros: 20 estrategias, 1 aceptada, 6 medias y 13 no aceptadas. Lo siguiente: el libro 4, *Machine Learning for Factor Investing*, de Guillaume Coqueret y Tony Guida.

---

<div align="center">

**🌳 About YGGDRASIL and OMA Quant**

YGGDRASIL is the audit engine behind this series: the verdict is sealed before the backtest, every strategy faces 58 checks, and every attempt raises the bar.
It's built by **[OMA Quant](https://www.omaquant.com/pricing?cupon=OMAQUANT-10)**, a quantitative research house for independent investors: live strategy signals, macro and derivatives research, market data and research tools.
Run the same engine on your own strategies with **[OMA Lab](https://www.omaquant.com/lab?cupon=OMAQUANT-10)**.

*YGGDRASIL es el motor de auditoría de esta serie: el veredicto se sella antes del backtest, cada estrategia pasa 58 comprobaciones y cada intento sube el listón. Lo construye [OMA Quant](https://www.omaquant.com/pricing?cupon=OMAQUANT-10), una casa de research cuantitativo para inversores independientes.*

📑 **The full report is in [OMA Research](https://www.omaquant.com/research?cupon=OMAQUANT-10)**: every test the engine ran on each strategy. · *El informe completo está en OMA Research.*

⭐ **[Star the repo](https://github.com/HMphysics/Strategies-OMA-Quant)** to follow the 216 books · If it's useful, share it: **`OMAQUANT-10`** gives you **[10% off OMA Quant](https://www.omaquant.com/pricing?cupon=OMAQUANT-10)**

</div>

<sub>Book: Christoph Frey, Christoph Scheuch, Stefan Voigt and Patrick Weiss, Tidy Finance with Python, Chapman and Hall/CRC (2024), free at tidy-finance.org; its text is licensed CC BY-NC-SA 4.0 and its code CC0. The book belongs to its authors; none of it is hosted here. IWM and SPY: total returns, calendar years 2001 to 2025. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
