<div align="center">

# Book 1 · Closed · Eight strategies side by side

**216 Quant Books · Episode 9** · Book 1 of 216 · Daniel P. Palomar, *Portfolio Optimization: Theory and Application* (Cambridge, 2025)

**[📖 Full episode on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-9-closing)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2129988283677417729)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## What we did

Over eight episodes we took every idea in the book that could become a trading strategy, wrote its rules down, coded it on real market data and sent it through YGGDRASIL. This page puts all eight together and answers one question: what would we actually trade from this book?

## The scorecard

![Eight strategies against their index](img/01_marcador.png)

| # | Strategy | Years | Sharpe | Index Sharpe | Max DD | Index DD | 2026 Sharpe | File |
|:-:|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | Risk parity, 8 assets | 2008-2025 | 0.46 | 0.59 (SPY) | −20.3% | −51.5% | 0.77 | [open](../../strategies/001-risk-parity) |
| **2** | **Pairs Australia / Canada** 🟡 | 2000-2025 | **0.60** | 0.41 (SPY) | **−15.7%** | −55.2% | 0.17 | [open](../../strategies/002-pairs-ewa-ewc) |
| 3 | Momentum, Nasdaq-100 | 2007-2025 | 0.57 | 0.71 (QQQ) | −50.3% | −53.4% | 1.71 | [open](../../strategies/003-momentum-ndx) |
| **4** | **Risk parity + trend** 🟡 | 2008-2025 | **0.52** | 0.59 (SPY) | **−11.6%** | −51.5% | 1.23 | [open](../../strategies/004-risk-parity-trend) |
| 5 | Pairs gold / miners (best of 3) | 2010-2025 | 0.30 | 0.80 (SPY) | −22.4% | −33.7% | 0.68 | [open](../../strategies/005-pairs-variants) |
| **6** | **Min variance, sectors** 🟡 | 2001-2025 | **0.48** | 0.44 (SPY) | **−42.6%** | −55.2% | 1.84 | [open](../../strategies/006-sector-min-variance) |
| 7 | Pairs inside the Nasdaq-100 | 2007-2025 | −0.20 | 0.70 (QQQ) | −21.9% | −53.4% | −0.71 | [open](../../strategies/007-ndx-pairs) |
| 8 | Enhanced Nasdaq-100 index | 2007-2025 | 0.54 | 0.70 (QQQ) | −53.6% | −53.4% | 0.56 | [open](../../strategies/008-enhanced-index) |

<sub>10 bp per side everywhere. Index: buying SPY or QQQ over the same years. 2026 is unseen data. Sharpe over the T-bill rate.</sub>

## Defence works, attack doesn't

![Return against the worst fall](img/02_riesgo.png)

The risk-control ideas (1, 4, 6) cut the falls: −12% to −43% where SPY fell −51% to −55%, at 4% to 8% a year. The three that try to beat the Nasdaq-100 (3, 7, 8) all trail QQQ. And pairs trading needs a real economic link: Australia/Canada has one, the other pairs don't.

## All eight at the same risk

![All eight at 10% volatility](img/libro1.gif)

Scaled to 10% volatility over June 2010 to 2025, the years all eight share, SPY ends at 3.96x and the best of the book, minimum variance, at 3.43x. None beats a plain index fund at the same risk.

## What we keep

![Correlations](img/04_correlaciones.png)

- **A risk-control toolkit**: risk parity with the trend filter applied per asset, and minimum variance with shrinkage.
- **One pair with a real economic link**, Australia/Canada, which barely moves with anything else (0.09 with SPY).
- **Three lessons**: ask what you beat once the market is out; a filter done wrong concentrates instead of protecting; an "enhancement" that sounds like protection can be momentum in disguise.

## The verdict on book 1

**Zero accepted, three middle grounds, five not accepted.**

An excellent free textbook on building portfolios: its risk tools work as promised. It isn't a source of alpha, and never claims to be.

> [!TIP]
> **Update, episode 11: one accepted.** After the eight, we built one more strategy from what this book taught us: **[strategy 10](../../strategies/010-first-accepted)**, the first strategy of the series accepted by YGGDRASIL. Book 1 now stands at **10 audited, 1 accepted**. Its recipe is in [OMA Research](https://www.omaquant.com/research?cupon=OMAQUANT-10).

---

## 🇪🇸 Español

**216 libros quant · Episodio 9 · Cierre del libro 1:** Palomar, *Portfolio Optimization* (2025).

**Qué hicimos.** Ocho episodios, ocho estrategias del libro auditadas por YGGDRASIL. Aquí van juntas, con la misma vara de medir.

**Lo que sale.** Solo dos baten a su índice en Sharpe: los pares Australia/Canadá (0,60 frente a 0,41) y la mínima varianza por sectores (0,48 frente a 0,44). Las ideas de control de riesgo cumplen (risk parity con tendencia: −12 % de caída máxima frente a −51 % del SPY), pero rinden entre un 4 % y un 8 % al año. Las tres que intentan batir al Nasdaq-100 quedan por detrás de QQQ. A igual riesgo, entre 2010 y 2025, ninguna bate al SPY.

**Con qué nos quedamos.** Las herramientas de riesgo (risk parity con tendencia por activo, mínima varianza con shrinkage), un par con un vínculo económico real y tres lecciones: preguntar qué bates sin el mercado, que un filtro mal hecho concentra y que una "mejora" que suena a protección puede ser momentum disfrazado.

**Veredicto del libro 1: cero aceptadas, tres a medio camino, cinco no aceptadas.** Un libro excelente para construir carteras; no es una fuente de alfa, ni lo pretende.

> [!TIP]
> **Actualización, episodio 11: una aceptada.** Después de las ocho construimos una más con lo que enseña este libro: **[la estrategia 10](../../strategies/010-first-accepted)**, la primera estrategia de la serie que acepta YGGDRASIL. El libro 1 queda en **10 auditadas, 1 aceptada**. Su receta está en [OMA Research](https://www.omaquant.com/research?cupon=OMAQUANT-10).

---

<div align="center">

**🌳 About YGGDRASIL and OMA Quant**

YGGDRASIL is the audit engine behind this series: the verdict is sealed before the backtest, every strategy faces 58 checks, and every attempt raises the bar.
It's built by **[OMA Quant](https://www.omaquant.com/pricing?cupon=OMAQUANT-10)**, a quantitative research house for independent investors: live strategy signals, macro and derivatives research, market data and research tools.
Run the same engine on your own strategies with **[OMA Lab](https://www.omaquant.com/lab?cupon=OMAQUANT-10)**.

*YGGDRASIL es el motor de auditoría de esta serie: el veredicto se sella antes del backtest, cada estrategia pasa 58 comprobaciones y cada intento sube el listón. Lo construye [OMA Quant](https://www.omaquant.com/pricing?cupon=OMAQUANT-10), una casa de research cuantitativo para inversores independientes.*

📑 **The full report is in [OMA Research](https://www.omaquant.com/research?cupon=OMAQUANT-10)**: every test the engine ran on the eight strategies. · *El informe completo está en OMA Research.*

⭐ **[Star the repo](https://github.com/HMphysics/Strategies-OMA-Quant)** to follow the 216 books · If it's useful, share it: **`OMAQUANT-10`** gives you **[10% off OMA Quant](https://www.omaquant.com/pricing?cupon=OMAQUANT-10)**

</div>

<sub>Book: Daniel P. Palomar, Portfolio Optimization: Theory and Application, Cambridge University Press, 2025 (free at portfoliooptimizationbook.com). Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
