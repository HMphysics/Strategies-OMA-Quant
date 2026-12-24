<div align="center">

# Book 3 · In progress · Tidy Finance with Python

**216 Quant Books · From episode 20** · Book 3 of 216 · Christoph Frey, Christoph Scheuch, Stefan Voigt and Patrick Weiss, *Tidy Finance with Python* (Chapman and Hall/CRC, 2024)

**[📖 Episode 20 on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-20-the)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2135330304416219550)** · **[📚 The book, free online](https://www.tidy-finance.org/)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The book

A hands-on course in empirical finance, free online, with the code for every chapter in R and Python side by side. It builds the academic stock databases (CRSP and Compustat) from scratch and reproduces the classics on them: betas, size and value sorts, the Fama-French factors, Fama-MacBeth regressions, machine learning for factor selection.

Two things make it different from the first two books on the shelf. It has a whole chapter on p-hacking: 48 reasonable ways to measure the size premium give anything from 0.04% to 1.6% a month. And it ends with an out-of-sample backtest that includes trading costs, which is where this series starts.

## Strategies from this book so far

| # | Strategy | Chapter | Years | Sharpe | Index Sharpe | Max DD | Index DD | 2026 Sharpe | Verdict | File |
|:-:|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 18 | Mean-variance with a turnover penalty, nine sectors | Constrained Optimization and Backtesting | 2009-2025 | 0.74 | 0.78 (SPY) | −34.5% | −33.7% | 1.29 | Not accepted | [open](../../strategies/018-mean-variance-turnover-penalty) |
| 19 | Parametric portfolio policy on the Nasdaq-100 | Parametric Portfolio Policies | 2010-2025 | 0.78 | 0.89 (QQQ) | −38.1% | −35.1% | 1.58 | Not accepted | [open](../../strategies/019-parametric-portfolio-policy) |
| 20 | Elastic net sector picks | Factor Selection via Machine Learning | 2010-2025 | 0.72 | 0.77 (SPY) | −35.8% | −33.7% | 1.69 | Not accepted | [open](../../strategies/020-elastic-net-sector-picks) |

<sub>10 bp per side. Index: buying SPY or QQQ (as marked) over the same years. 2026 is unseen data. Sharpe over the T-bill rate.</sub>

More ideas from the book are queued, each one with its own episode. This page grows as they go through YGGDRASIL.

---

## 🇪🇸 Español

**216 libros quant · Libro 3, en curso desde el episodio 20:** Frey, Scheuch, Voigt y Weiss, *Tidy Finance with Python* (Chapman and Hall/CRC, 2024).

**El libro.** Un curso práctico de finanzas empíricas, gratis en internet, con el código de cada capítulo en R y en Python. Construye desde cero las bases de datos académicas de acciones y reproduce los clásicos: betas, carteras por tamaño y valor, los factores de Fama-French y las regresiones de Fama-MacBeth. Tiene un capítulo entero sobre p-hacking (48 formas razonables de medir la prima de tamaño dan entre un 0,04 % y un 1,6 % al mes) y acaba con un backtest fuera de muestra con costes, que es por donde empieza la serie.

**Estrategias del libro hasta ahora.**
- **[Estrategia 18 · Media-varianza con penalización de rotación en los nueve sectores](../../strategies/018-mean-variance-turnover-penalty)**: en 17 años no cambió la cartera ni una vez; es el 1/N comprado en 2009. Sharpe 0,74 frente a 0,78 del SPY. No aceptada.
- **[Estrategia 19 · Política paramétrica de cartera en el Nasdaq-100](../../strategies/019-parametric-portfolio-policy)**: cada mes reparte el Nasdaq-100 a partes iguales y lo inclina hacia el momentum y el tamaño con el θ que mejor habría funcionado hasta entonces. Siempre quiso momentum; con el tamaño cambió de bando en 2015. Sharpe 0,78 frente a 0,89 del QQQ. No aceptada.
- **[Estrategia 20 · Elastic net para elegir sectores](../../strategies/020-elastic-net-sector-picks)**: cada mes prevé los nueve sectores del S&P 500 con los predictores de Goyal-Welch y dos factores, y se queda con los de previsión positiva. La penalización dejó casi solo la media de cada sector, así que rinde como los nueve a partes iguales. Sharpe 0,72 frente a 0,77 del SPY. No aceptada.

Hay más ideas del libro en cola, cada una con su episodio. Esta página crece a medida que pasan por YGGDRASIL.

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

<sub>Book: Christoph Frey, Christoph Scheuch, Stefan Voigt and Patrick Weiss, Tidy Finance with Python, Chapman and Hall/CRC (2024), free at tidy-finance.org; its text is licensed CC BY-NC-SA 4.0 and its code CC0. The book belongs to its authors; none of it is hosted here. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
