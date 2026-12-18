<div align="center">

# Book 2 · In progress · Lecture Notes in Empirical Asset Pricing

**216 Quant Books · From episode 12** · Book 2 of 216 · Paul Söderlind, *Lecture Notes in Empirical Asset Pricing (PhD)* (University of St. Gallen, 2023)

**[📖 Episode 12 on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-12-volatility)** · **[📖 Episode 13](https://hmaquant.substack.com/p/216-quant-books-episode-13-sector)** · **[📖 Episode 14](https://hmaquant.substack.com/p/216-quant-books-episode-14-timing)** · **[📖 Episode 15](https://hmaquant.substack.com/p/216-quant-books-episode-15-variance)** · **[📖 Episode 16](https://hmaquant.substack.com/p/216-quant-books-episode-16-low-beta)** · **[📖 Episode 17](https://hmaquant.substack.com/p/216-quant-books-episode-17-currency)** · **[📖 Episode 18](https://hmaquant.substack.com/p/216-quant-books-episode-18-four)** · **[📚 The book, free on the author's website](https://sites.google.com/site/paulsoderlindecon/home/courses)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The book

Paul Söderlind's lecture notes for a PhD course on empirical asset pricing at the University of St. Gallen: 399 pages, free on [his website](https://sites.google.com/site/paulsoderlindecon/home/courses). It's a different kind of book from the first one. Each section presents a method (GMM, GARCH, kernel regression, Fama-MacBeth, yield curve models) and applies it to real US data, mostly the daily S&P 500, the Fama-French portfolios and Treasury rates.

Most chapters teach how to *test* an idea, not how to trade it, and the author is honest about what doesn't work: he runs his own return forecasts out of sample, and they lose to the plain historical average. That suits this series well: the book itself shows how easily a result in sample fools you.

## Strategies from this book so far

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

With strategy 17 every idea from the book that could be turned into a strategy has been through YGGDRASIL: seven tested, three in the middle ground, none accepted.

---

## 🇪🇸 Español

**216 libros quant · Libro 2, en curso desde el episodio 12:** Söderlind, *Lecture Notes in Empirical Asset Pricing* (Universidad de St. Gallen, 2023).

**El libro.** Los apuntes de doctorado de Paul Söderlind sobre precios de activos: 399 páginas, gratis en [su web](https://sites.google.com/site/paulsoderlindecon/home/courses). Es un libro distinto del primero: casi todos los capítulos enseñan a *contrastar* una idea, no a operarla, y el autor enseña lo que no funciona, como sus propias previsiones de rentabilidad, que fuera de muestra pierden contra la media histórica.

**Estrategias del libro hasta ahora.**
- **[Estrategia 11 · Volatilidad objetivo en el S&P 500](../../strategies/011-volatility-target-sp500)** (capítulo 7): Sharpe 0,54 frente a 0,51 del SPY y caída máxima del −43 % frente al −55 %. 🟡 Media.
- **[Estrategia 12 · Momentum de un mes entre los sectores del S&P 500](../../strategies/012-sector-momentum)** (capítulo 5): largo en los 3 mejores sectores del último mes y corto en los 3 peores, cada semana. Sharpe −0,67 (sin costes, −0,26) y caída máxima del −66 %. No aceptada.
- **[Estrategia 13 · Bonos del Tesoro o letras según los tipos forward](../../strategies/013-treasury-timing)** (capítulo 11): bonos a 7-10 años cuando la curva prevé que ganarán a las letras; si no, letras. Sharpe 0,45 frente a 0,30 de tener siempre el bono y caída máxima del −14 % frente al −24 %, pero con solo 15 operaciones. 🟡 Media.
- **[Estrategia 14 · SPY o letras según la prima de varianza](../../strategies/014-variance-premium-spy)** (capítulo 7): SPY cuando el VIX supera a la volatilidad del último mes; si no, letras. Sharpe 0,52 frente a 0,51 de SPY y caída máxima del −43 % frente al −55 %, pero los mismos meses fuera en fechas al azar dan casi lo mismo. No aceptada.
- **[Estrategia 15 · Beta baja en el Nasdaq-100](../../strategies/015-low-beta-ndx)** (capítulo 8): cada mes, el 20 % del Nasdaq-100 con la beta más baja frente a QQQ, a peso igual. Sharpe 0,57 frente a 0,71 de QQQ y caída máxima del −45 % frente al −53 %; un 60 % fijo en QQQ, con la misma beta, gana en rentabilidad, volatilidad y caída. No aceptada.
- **[Estrategia 16 · Carry de divisas con interruptor de pánico](../../strategies/016-fx-carry-vix-switch)** (capítulo 8): largo en las dos divisas de tipo más alto y corto en las dos de tipo más bajo frente al dólar, y todo a liquidez el mes siguiente si el VIX cierra el mes por encima de su percentil 80. Sharpe 0,19 frente a 0,25 del carry siempre encendido y caída máxima del −10 % frente al −21 %, pero se pierde los rebotes. No aceptada.
- **[Estrategia 17 · Cuatro señales de acciones, promediadas](../../strategies/017-fama-macbeth-ndx)** (capítulos 5, 8 y 10): cada mes, momentum, último mes, beta y volatilidad puntúan a las acciones del Nasdaq-100 según lo que ha pagado cada una (Fama-MacBeth), y se compra el 20 % con mejor media. Sharpe 0,71 frente a 0,89 de QQQ y caída máxima del −45 % frente al −35 %; gana a cada señal sola, no al índice. 🟡 Media.

Con la 17, todas las ideas del libro que se podían convertir en estrategia han pasado por YGGDRASIL: siete probadas, tres medias y ninguna aceptada.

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
