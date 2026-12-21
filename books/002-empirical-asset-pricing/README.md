<div align="center">

# Book 2 · Closed · Seven strategies side by side

**216 Quant Books · Episodes 12 to 19** · Book 2 of 216 · Paul Söderlind, *Lecture Notes in Empirical Asset Pricing (PhD)* (University of St. Gallen, 2023)

**[📖 Episode 19, closing the book](https://hmaquant.substack.com/p/216-quant-books-episode-19-closing)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2134954564306743532)** · **[📖 Episode 12](https://hmaquant.substack.com/p/216-quant-books-episode-12-volatility)** · **[📖 Episode 13](https://hmaquant.substack.com/p/216-quant-books-episode-13-sector)** · **[📖 Episode 14](https://hmaquant.substack.com/p/216-quant-books-episode-14-timing)** · **[📖 Episode 15](https://hmaquant.substack.com/p/216-quant-books-episode-15-variance)** · **[📖 Episode 16](https://hmaquant.substack.com/p/216-quant-books-episode-16-low-beta)** · **[📖 Episode 17](https://hmaquant.substack.com/p/216-quant-books-episode-17-currency)** · **[📖 Episode 18](https://hmaquant.substack.com/p/216-quant-books-episode-18-four)** · **[📚 The book, free on the author's website](https://sites.google.com/site/paulsoderlindecon/home/courses)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The book

Paul Söderlind's lecture notes for a PhD course on empirical asset pricing at the University of St. Gallen: 399 pages, free on [his website](https://sites.google.com/site/paulsoderlindecon/home/courses). It's a different kind of book from the first one. Each section presents a method (GMM, GARCH, kernel regression, Fama-MacBeth, yield curve models) and applies it to real US data, mostly the daily S&P 500, the Fama-French portfolios and Treasury rates.

Most chapters teach how to *test* an idea, not how to trade it, and the author is honest about what doesn't work: he runs his own return forecasts out of sample, and they lose to the plain historical average. That suits this series well: the book itself shows how easily a result in sample fools you.

## The seven strategies

![Seven strategies against their benchmark](img/01_marcador.png)

| # | Strategy | Chapter | Years | Sharpe | Index Sharpe | Max DD | Index DD | 2026 Sharpe | Verdict | File |
|:-:|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 11 | Volatility targeting on the S&P 500 | 7 | 1993-2025 | 0.54 | 0.51 (SPY) | −42.7% | −55.2% | 0.38 | 🟡 Middle ground | [open](../../strategies/011-volatility-target-sp500) |
| 12 | One-month momentum across S&P 500 sectors | 5 | 1999-2025 | −0.67 | 0.41 (SPY) | −65.7% | −55.2% | 0.36 | Not accepted | [open](../../strategies/012-sector-momentum) |
| 13 | Timing Treasury bonds with forward rates | 11 | 2002-2025 | 0.45 | 0.30 (IEF) | −14.4% | −23.9% | −1.32 | 🟡 Middle ground | [open](../../strategies/013-treasury-timing) |
| 14 | Timing the S&P 500 with the variance premium | 7 | 1993-2025 | 0.52 | 0.51 (SPY) | −42.9% | −55.2% | 0.85 | Not accepted | [open](../../strategies/014-variance-premium-spy) |
| 15 | Buying the low-beta Nasdaq-100 | 8 | 2007-2025 | 0.57 | 0.71 (QQQ) | −45.0% | −53.4% | −0.12 | Not accepted | [open](../../strategies/015-low-beta-ndx) |
| 16 | Currency carry with a panic switch | 8 | 2002-2025 | 0.19 | 0.25 (carry always on) | −10.4% | −21.3% | 1.10 | Not accepted | [open](../../strategies/016-fx-carry-vix-switch) |
| 17 | Four stock signals, averaged (Fama-MacBeth) | 5, 8, 10 | 2010-2025 | 0.71 | 0.89 (QQQ) | −45.3% | −35.1% | 1.62 | 🟡 Middle ground | [open](../../strategies/017-fama-macbeth-ndx) |

<sub>10 bp per side. Index: buying SPY over the same years, or IEF (7- to 10-year Treasuries) for strategy 13, or QQQ for strategies 15 and 17, or the same carry always on for strategy 16. 2026 is unseen data. Sharpe over the T-bill rate.</sub>

## Timing cut the falls. Picking didn't beat the index

![Return against the worst fall](img/02_riesgo.png)

Every timing rule (11, 13, 14, 16) cut the worst fall against its benchmark: −43% where SPY fell −55%, −14% against −24% for IEF, −10% against −21% for the carry always on. None of the rules that choose what to hold (12, 15, 17) beat its index. It's the same split as book 1.

## All seven at the same risk

![All seven at 10% volatility](img/libro2.gif)

Scaled to 10% volatility over February 2010 to 2025, the years all seven share, SPY ends at 4.01x. Volatility targeting (4.15x) and low beta (4.11x) edge past it by a fraction of a percent a year, and QQQ ends at 4.73x. The scaling uses each strategy's volatility over the whole period: an illustration, not a portfolio you could have traded.

## What moves with what

![Correlations](img/04_correlaciones.png)

Most of the book is the stock market in another form, 0.81 to 0.91 with SPY. Volatility targeting and the variance premium are nearly the same trade (0.85). Treasury timing is the exception, −0.18 with SPY: the only middle ground that adds something different.

## The tails

![SPY's 12 worst months](img/05_peores_meses.png)

Sections 4.3 to 4.5 of the notes show that crashes are bigger and more joint than a normal distribution allows. In SPY's 12 worst months since 2010 (−7.8% on average), the stock strategies lost between −4.8% and −9.9%. Treasury timing (−0.1%), the currency carry (−0.9%) and sector momentum (+0.6%) stayed flat.

## The verdict on book 2

**Zero accepted, three middle grounds, four not accepted.**

An excellent course on how to test an idea, honest enough to show the author's own forecasts losing out of sample. As a source of strategies it's thin: the timing rules do what they promise on risk, the edge left after costs is small, and nothing that picks stocks beats the index.

Two books in: 17 strategies, 1 accepted, 6 middle grounds, 10 not accepted. **Next: book 3, *Tidy Finance with Python*.**

---

## 🇪🇸 Español

**216 libros quant · Episodios 12 a 19 · Cierre del libro 2:** Söderlind, *Lecture Notes in Empirical Asset Pricing* (Universidad de St. Gallen, 2023).

**El libro.** Los apuntes de doctorado de Paul Söderlind sobre precios de activos: 399 páginas, gratis en [su web](https://sites.google.com/site/paulsoderlindecon/home/courses). Es un libro distinto del primero: casi todos los capítulos enseñan a *contrastar* una idea, no a operarla, y el autor enseña lo que no funciona, como sus propias previsiones de rentabilidad, que fuera de muestra pierden contra la media histórica.

**Las siete estrategias.**
- **[Estrategia 11 · Volatilidad objetivo en el S&P 500](../../strategies/011-volatility-target-sp500)** (capítulo 7): Sharpe 0,54 frente a 0,51 del SPY y caída máxima del −43 % frente al −55 %. 🟡 Media.
- **[Estrategia 12 · Momentum de un mes entre los sectores del S&P 500](../../strategies/012-sector-momentum)** (capítulo 5): largo en los 3 mejores sectores del último mes y corto en los 3 peores, cada semana. Sharpe −0,67 (sin costes, −0,26) y caída máxima del −66 %. No aceptada.
- **[Estrategia 13 · Bonos del Tesoro o letras según los tipos forward](../../strategies/013-treasury-timing)** (capítulo 11): bonos a 7-10 años cuando la curva prevé que ganarán a las letras; si no, letras. Sharpe 0,45 frente a 0,30 de tener siempre el bono y caída máxima del −14 % frente al −24 %, pero con solo 15 operaciones. 🟡 Media.
- **[Estrategia 14 · SPY o letras según la prima de varianza](../../strategies/014-variance-premium-spy)** (capítulo 7): SPY cuando el VIX supera a la volatilidad del último mes; si no, letras. Sharpe 0,52 frente a 0,51 de SPY y caída máxima del −43 % frente al −55 %, pero los mismos meses fuera en fechas al azar dan casi lo mismo. No aceptada.
- **[Estrategia 15 · Beta baja en el Nasdaq-100](../../strategies/015-low-beta-ndx)** (capítulo 8): cada mes, el 20 % del Nasdaq-100 con la beta más baja frente a QQQ, a peso igual. Sharpe 0,57 frente a 0,71 de QQQ y caída máxima del −45 % frente al −53 %; un 60 % fijo en QQQ, con la misma beta, gana en rentabilidad, volatilidad y caída. No aceptada.
- **[Estrategia 16 · Carry de divisas con interruptor de pánico](../../strategies/016-fx-carry-vix-switch)** (capítulo 8): largo en las dos divisas de tipo más alto y corto en las dos de tipo más bajo frente al dólar, y todo a liquidez el mes siguiente si el VIX cierra el mes por encima de su percentil 80. Sharpe 0,19 frente a 0,25 del carry siempre encendido y caída máxima del −10 % frente al −21 %, pero se pierde los rebotes. No aceptada.
- **[Estrategia 17 · Cuatro señales de acciones, promediadas](../../strategies/017-fama-macbeth-ndx)** (capítulos 5, 8 y 10): cada mes, momentum, último mes, beta y volatilidad puntúan a las acciones del Nasdaq-100 según lo que ha pagado cada una (Fama-MacBeth), y se compra el 20 % con mejor media. Sharpe 0,71 frente a 0,89 de QQQ y caída máxima del −45 % frente al −35 %; gana a cada señal sola, no al índice. 🟡 Media.

**El cierre (episodio 19).** Todas las reglas de timing (11, 13, 14 y 16) recortan la caída máxima frente a su referencia; ninguna de las que eligen qué tener (12, 15 y 17) bate a su índice, igual que en el libro 1. A igual riesgo (10 % de volatilidad, de febrero de 2010 a 2025), el SPY acaba en 4,01x; la volatilidad objetivo (4,15x) y la beta baja (4,11x) lo superan por poco y QQQ llega a 4,73x. Casi todo el libro es la bolsa con otra forma (correlación de 0,81 a 0,91 con el SPY). La excepción es el timing de bonos (−0,18), la única media que aporta algo distinto: en los 12 peores meses del SPY desde 2010 se quedó en −0,1 %, frente a −7,8 % del índice.

**Veredicto del libro 2: cero aceptadas, tres medias, cuatro no aceptadas.** Un curso excelente para aprender a contrastar una idea; como fuente de estrategias se queda corto. Tras dos libros: 17 estrategias, 1 aceptada, 6 medias y 10 no aceptadas. Lo siguiente: el libro 3, *Tidy Finance with Python*.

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

<sub>Book: Paul Söderlind, Lecture Notes in Empirical Asset Pricing (PhD), University of St. Gallen, 2023 (free on the author's website). The book belongs to its author; none of it is hosted here. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
