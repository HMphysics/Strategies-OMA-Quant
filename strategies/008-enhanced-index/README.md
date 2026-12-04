<div align="center">

# Strategy 8 · The enhanced Nasdaq-100 index

**216 Quant Books · Episode 8** · Book 1 of 216 · Daniel P. Palomar, *Portfolio Optimization: Theory and Application* (Cambridge, 2025)

**[📖 Full episode on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-8-the-enhanced)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2128846446912999797)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The idea

Can you hold the Nasdaq-100 with only 20 stocks, and beat it? Chapter 13 of the book gives two tools. **Sparse tracking**: the weights that best follow the index, squeezed down to a handful of stocks. And **the enhancement**: replace the tracking error, which punishes any gap with the index, with *downside risk*, which only punishes the days you fall behind. Being ahead is free.

The book shows the enhanced portfolio pulling ahead of its index in one of its figures. We built it with the book's recipe on each year's real Nasdaq-100 members.

![The enhancement that falls behind](img/01_curvas.png)

## How it plays

| | |
|---|---|
| **Universe** | Each year's Nasdaq-100 members, as they were at the time (no survivors picked with hindsight) |
| **Rebuild** | Last session of June and December, looking back two years (504 sessions) |
| **Objective** | Downside risk against QQQ: only the shortfall below the index is penalised. Long only, fully invested |
| **Sparsity** | The book's reweighted ℓ1 algorithm (3 iterations), keep the 20 largest weights, re-optimise with only those |
| **Between rebuilds** | Weights drift with prices |
| **Costs** | 10 bp per side |
| **Sample** | July 2007 to December 2025, plus 2026 as unseen data |

![Rebuild by rebuild](img/indice.gif)

![What it keeps picking](img/04_cartera.png)

## The record

| | Sharpe | CAGR | Vol | Max DD | 2026 Sharpe | 2026 Max DD |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **Enhanced, 20 stocks (downside risk)** | **0.54** | **12.1%** | **24.1%** | **−53.6%** | **0.56** | **−14.5%** |
| Enhanced, all stocks (dense) | 0.58 | 12.8% | 22.7% | −52.9% | 1.63 | −9.1% |
| Plain replica, 20 stocks (tracking error) | 0.72 | 16.1% | 22.3% | −47.5% | 1.78 | −9.7% |
| QQQ, buy and hold | 0.70 | 15.7% | 22.4% | −53.4% | 1.16 | −11.7% |

<sub>Same engine and costs for every line. 2026 runs from January to September. Sharpe over the T-bill rate.</sub>

The plain replica does its job: 20 stocks follow QQQ and even edge past it. The enhancement is what breaks it: same stocks, same rebuilds, only the objective changes, and the return drops by about four points a year.

![The cost of the enhancement](img/02_coste_mejora.png)

**Why.** A portfolio only punished for falling behind loads up on whatever ran ahead, and over two years that means the recent winners. The "enhanced" index is really a slow momentum bet inside the Nasdaq-100. And "downside risk" protects nothing: beta 1.01, maximum drawdown −54% against −53% for QQQ.

![Same falls as the index](img/03_drawdowns.png)

## What the engine checked

YGGDRASIL runs the same 58 checks on every strategy, and every variant we looked at counts against it.

![Checks by block](img/05_motor.png)

**Where it does well**
- Clean data and code: integrity, sample size and parameter sensitivity pass. The engine also caught a look-ahead bug in our first version, fixed before any result was read.
- Robust to friction: costs ×5, 0.49; a day late, 0.56.
- Steady: positive in 15 of 19 calendar years; the deflated Sharpe is high, because the returns are real. They're just the index's.

**Where it struggles**
- No edge over the index: Sharpe 0.54 against 0.70, alpha about −3% a year.
- The weights don't matter: random shuffles among the same stocks almost always do at least as well.
- Same crashes as QQQ: maximum drawdown −54%.
- Without its five best trades: 0.20.

## The verdict

**Not accepted by YGGDRASIL. And we agree.**

The first half of the chapter works: 20 well-chosen stocks can track the Nasdaq-100. The enhancement doesn't hold in the Nasdaq-100 from 2007 to 2025: penalising only the shortfall turns a tracker into a chase of past winners, with the same crashes and four points a year less. If you want the index, the plain replica or QQQ itself does the job.

**[Open the full visual report](report.html)** (download and open in your browser).

---

## 🇪🇸 Español

**216 libros quant · Episodio 8 · Estrategia 8 de la serie · Libro 1:** Palomar, *Portfolio Optimization* (2025).

**La idea.** Seguir al Nasdaq-100 con solo 20 acciones (seguimiento disperso, cap. 13) y "mejorarlo" penalizando solo los días en que la cartera va por detrás de QQQ (riesgo a la baja), no los días en que va por delante.

**Cómo juega.** Cada seis meses, con dos años de historia y los miembros del Nasdaq-100 de cada año: ℓ1 reponderado del libro, las 20 acciones de mayor peso y reoptimización solo con ellas. Solo largos y 10 pb por lado.

**Resultados 2007-2025.** Sharpe 0,54 y un 12,1 % anual, frente a 0,70 y 15,7 % de QQQ, con la misma caída máxima (−54 %). La réplica pura con las mismas 20 acciones da 0,72: el seguimiento funciona, la mejora cuesta unos 4 puntos al año.

**El motor.** Datos y código limpios y robusta a costes y retrasos, pero sin ventaja frente al índice: beta 1,01, alfa de −3 % al año, y unos pesos al azar sobre las mismas acciones lo hacen igual o mejor.

**Veredicto: no aceptada.** Penalizar solo quedarse atrás convierte el seguimiento en una apuesta por las ganadoras de los dos últimos años, con las mismas caídas que el índice.

---

<div align="center">

**🌳 About YGGDRASIL and OMA Quant**

YGGDRASIL is the audit engine behind this series: the verdict is sealed before the backtest, every strategy faces 58 checks, and every attempt raises the bar.
It's built by **[OMA Quant](https://www.omaquant.com/pricing?cupon=OMAQUANT-10)**, a quantitative research house for independent investors: live strategy signals, macro and derivatives research, market data and research tools.
Run the same engine on your own strategies with **[OMA Lab](https://www.omaquant.com/lab?cupon=OMAQUANT-10)**.

*YGGDRASIL es el motor de auditoría de esta serie: el veredicto se sella antes del backtest, cada estrategia pasa 58 comprobaciones y cada intento sube el listón. Lo construye [OMA Quant](https://www.omaquant.com/pricing?cupon=OMAQUANT-10), una casa de research cuantitativo para inversores independientes.*

📑 **The full report is in [OMA Research](https://www.omaquant.com/research?cupon=OMAQUANT-10)**: every test the engine ran, with its charts. · *El informe completo está en OMA Research.*

⭐ **[Star the repo](https://github.com/HMphysics/Strategies-OMA-Quant)** to follow the 216 books · If it's useful, share it: **`OMAQUANT-10`** gives you **[10% off OMA Quant](https://www.omaquant.com/pricing?cupon=OMAQUANT-10)**

</div>

<sub>Book: Daniel P. Palomar, Portfolio Optimization: Theory and Application, Cambridge University Press, 2025 (free at portfoliooptimizationbook.com). Index tracking in chapter 13. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
