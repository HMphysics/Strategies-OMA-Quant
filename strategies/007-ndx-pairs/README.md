<div align="center">

# Strategy 7 · Pairs trading inside the Nasdaq-100

**216 Quant Books · Episode 7** · Book 1 of 216 · Daniel P. Palomar, *Portfolio Optimization: Theory and Application* (Cambridge, 2025)

**[📖 Full episode on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-7-pairs-trading)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2128548917335711944)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The idea

The most famous trade in statistical arbitrage: find two stocks that have moved together, wait for them to drift apart, buy the cheap one, short the expensive one, and collect when they come back.

In [strategy 2](../002-pairs-ewa-ewc) we traded one hand-picked pair. Here the rules choose the pairs themselves among the Nasdaq-100 members, with the recipe of Gatev, Goetzmann and Rouwenhorst (2006) plus the cointegration filter the book adds.

![Twenty years of going nowhere](img/01_curvas.png)

## How it plays

| | |
|---|---|
| **Universe** | Each year's Nasdaq-100 members, as they were at the time (no survivors picked with hindsight) |
| **Formation** | End of June and December: a year of prices scaled to start at 1; the 50 closest pairs by distance go through an Engle-Granger test |
| **Pairs** | The 10 closest pairs that pass the test, without repeating a stock |
| **Trading** | Next 6 months: open when the gap exceeds 2σ (long the cheap leg, short the expensive one), close when it crosses zero |
| **Size** | 5% long and 5% short per open pair; the rest in cash |
| **Costs** | 10 bp per side, four legs per round trip |
| **Sample** | July 2007 to December 2025, plus 2026 as unseen data |

![Pairs opening and closing](img/pares7.gif)

![One of the pairs](img/04_ejemplo.png)

## The record

| | Sharpe | CAGR | Vol | Max DD | 2026 Sharpe | 2026 Max DD |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **Pairs, distance + cointegration** | **−0.20** | **0.4%** | **4.2%** | **−21.9%** | **−0.71** | **−3.9%** |
| Same, no costs | −0.09 | 0.9% | 4.2% | −17.7% | −0.60 | −3.7% |
| Distance only (Gatev, no test) | 0.09 | 1.6% | 4.5% | −10.3% | 0.38 | −2.4% |
| QQQ, buy and hold | 0.70 | 15.7% | 22.4% | −53.4% | 1.16 | −11.7% |

<sub>Same engine and costs for every line. 2026 runs from January to September. Sharpe over the T-bill rate.</sub>

Eighteen years and 836 trades for 0.4% a year, below cash. Negative even with zero costs, and positive in only 9 of 19 calendar years, most of them by a hair. The cointegration filter, meant to pick better pairs, turns the small edge of pure distance into a loss.

![Year by year](img/03_anios.png)

![Costs, delays and variants](img/02_friccion.png)

## What the engine checked

YGGDRASIL runs the same 58 checks on every strategy, and every variant we looked at counts against it.

![Checks by block](img/05_motor.png)

**Where it does well**
- Clean data and code: integrity, sample size and operational limits all pass. The engine also caught a look-ahead bug in our first version, fixed before any result was read.
- Truly market neutral: beta to the Nasdaq-100 about zero.
- Parameter sensitivity passes: the base is not an unlucky draw among its variants.

**Where it struggles**
- No edge: Sharpe −0.20, deflated Sharpe close to zero.
- Costs ×5 take it to −0.63; a day late, −0.18.
- Without its five best trades: −0.42.
- The best variant in the grid reaches 0.40, but picking it after the fact would be overfitting.

## The verdict

**Not accepted by YGGDRASIL. And we agree.**

Pairs trading by distance among the Nasdaq-100 giants has no edge in 2007-2025, before or after costs. The book's warning holds: the classic edge has faded. A pairs trade needs a real economic link that keeps the gap coming back, like Australia and Canada in [strategy 2](../002-pairs-ewa-ewc). Stocks that happened to move together last year rarely have one.

**[Open the full visual report](report.html)** (download and open in your browser).

---

## 🇪🇸 Español

**216 libros quant · Episodio 7 · Estrategia 7 de la serie · Libro 1:** Palomar, *Portfolio Optimization* (2025).

**La idea.** Pairs trading clásico (Gatev, 2006) con el filtro de cointegración del libro, eligiendo los pares entre los miembros del Nasdaq-100 de cada año.

**Cómo juega.** Cada seis meses, los 10 pares más cercanos por distancia que pasan Engle-Granger. Se abre a 2σ y se cierra cuando el diferencial cruza el cero; ±5 % por par abierto y 10 pb por lado.

**Resultados 2007-2025.** Sharpe −0,20, un 0,4 % anual (por debajo de la letra del Tesoro) y caída máxima del −22 %, con 836 operaciones. Sin costes sigue negativa (−0,09). Sin el filtro de cointegración, 0,09: el filtro la empeora.

**El motor.** Datos y código limpios y neutral al mercado de verdad, pero sin ventaja: Sharpe deflactado cercano a cero, costes ×5 a −0,63 y −0,42 sin sus cinco mejores operaciones.

**Veredicto: no aceptada.** La ventaja clásica de los pares ha desaparecido en las grandes del Nasdaq. Un par necesita un vínculo económico real, como Australia y Canadá en la estrategia 2.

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

<sub>Book: Daniel P. Palomar, Portfolio Optimization: Theory and Application, Cambridge University Press, 2025 (free at portfoliooptimizationbook.com). Pairs trading in chapter 15. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
