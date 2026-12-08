<div align="center">

# Strategy 9 · Risk parity with a trend filter, at 10% volatility

**216 Quant Books · Episode 10** · Variant of **[Strategy 4 · Risk parity with a 12-month trend filter](../004-risk-parity-trend)** · Book 1 · Daniel P. Palomar, *Portfolio Optimization* (2025)

**[📖 Full episode on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-10-risk-parity)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2130269504013750389)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The idea

[Strategy 4](../004-risk-parity-trend) was the best version of risk parity in the series: its worst fall was only −12%. Its weak spot was the size of the return, about 4% a year, because it runs at only 5-6% volatility.

The textbook answer is leverage: **scale the same portfolio up to 10% volatility**, the level most risk parity funds target. The Sharpe should stay the same and the return should grow. The question is how much of that the borrowing eats, and how deep the falls get.

![Same strategy, more risk](img/01_curvas.png)

## How it plays

Same eight ETFs (SPY, EFA, EEM, VNQ, TLT, IEF, GLD, DBC), same risk parity and the same 12-month trend filter as strategy 4. On top of that, every month:

- Measure the portfolio's volatility over the last six months.
- Multiply every weight by 10% divided by that number, never above 2× the capital.
- The borrowed part pays the T-bill plus 0.5% a year (roughly what futures cost). Long only, 10 bp per side.

On average it's invested at 110% of its capital and borrows in about half the months: near the cap in calm uptrends, mostly in cash in 2008, 2018 and 2022.

![The portfolio month by month](img/palanca.gif)

![How much it invests](img/02_palanca.png)

## The record

| | Sharpe | CAGR | Vol | Max DD | Calmar | 2026 Sharpe |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **Risk parity + trend at 10% vol** | **0.53** | **6.0%** | **9.5%** | **−15.9%** | **0.37** | **1.24** |
| Strategy 4: same, no leverage | 0.52 | 4.1% | 5.6% | −11.6% | 0.35 | 1.23 |
| Half SPY, half T-bills | 0.59 | 6.9% | 10.0% | −28.5% | 0.24 | 0.98 |
| SPY, buy and hold | 0.59 | 11.7% | 19.9% | −51.5% | 0.23 | 0.98 |

<sub>March 2008 to December 2025, same engine and costs for every line. 2026 runs from January to October. Calmar = CAGR / |max drawdown|.</sub>

The theory holds: the same Sharpe as strategy 4, and 6% a year instead of 4%. The worst fall grows from −12% to −16%.

![Drawdowns](img/03_drawdowns.png)

The honest rival is the plainest portfolio with the same risk: half SPY, half T-bills. It earns a bit more (6.9%) but falls almost twice as deep (−29%).

The borrowing is cheap here, because the leverage is moderate on average: 6.1% a year if it were free, 5.7% at a broker's T-bill + 1.5%.

![What the borrowing costs](img/04_financiacion.png)

## What the engine checked

YGGDRASIL ran the same 58 checks. This variant came after seeing all of book 1, so every attempt counts against it: 213 attempts.

![Checks](img/05_motor.png)

**Where it does well**
- Clean data and code; the leverage stays inside its cap.
- The deflated Sharpe holds even counting 213 attempts: the returns are not luck.
- Correlation of 0.27 with the S&P 500 and an alpha of about +3.5% a year.
- Positive in 13 of 18 calendar years, and a strong 2026 so far on unseen data (Sharpe 1.24).

**Where it struggles**
- The edge is still strategy 4's: Sharpe 0.53, below simply holding SPY.
- Rescaling every month doubles the trading; at five times our costs the Sharpe falls to 0.40.
- Shuffling the weights at random doesn't do clearly worse, and without its five best trades the Sharpe falls to 0.16.
- The best settings change from period to period.

## The verdict

**Not accepted by YGGDRASIL. And we agree.**

The recipe works as advertised: the same Sharpe, 50% more return, moderate falls and cheap borrowing. If you like strategy 4 and want it to earn more, this is the clean way. But leverage is a volume knob, not an edge: at the same 10% risk, half SPY and half T-bills earns a bit more, and the only case for this one is that it falls half as deep.

**[Open the full visual report](report.html)** (download and open in your browser).

---

## 🇪🇸 Español

**216 libros quant · Episodio 10 · Estrategia 9 de la serie.** Variante de la **[estrategia 4 (risk parity con filtro de tendencia)](../004-risk-parity-trend)**, libro 1: Palomar, *Portfolio Optimization* (2025).

**La idea.** La estrategia 4 caía poco (−12 %) pero rendía poco (4 % al año), porque solo corre al 5-6 % de volatilidad. Aquí la misma cartera se escala cada mes hasta un 10 % de volatilidad, con un tope de 2 veces el capital, y lo prestado paga las letras del Tesoro más un 0,5 % al año.

**Resultados 2008-2025.** Sharpe 0,53, CAGR del 6,0 %, caída máxima del −15,9 % (la estrategia 4: 0,52, 4,1 % y −11,6 %; mitad SPY y mitad letras, al mismo riesgo: 0,59, 6,9 % y −28,5 %; el SPY: 0,59, 11,7 % y −51,5 %). Invierte un 110 % de media y se endeuda la mitad de los meses. La financiación cuesta poco: un 5,7 % al año incluso pagando un 1,5 % sobre las letras.

**El motor.** Sharpe deflactado alto contando 213 intentos, correlación de 0,27 con el S&P 500 y alfa del +3,5 % al año. Falla lo mismo que la 4 (el Sharpe, el timing, la dependencia de las mejores operaciones) y, además, el estrés de costes: reescalar cada mes duplica la rotación.

**Veredicto: no aceptada.** Apalancar da tamaño, no ventaja. Si te gusta la estrategia 4 y quieres que rinda más, esta es la forma limpia; pero al mismo riesgo, mitad SPY y mitad letras rinde algo más y solo cae el doble.

---

<div align="center">

**🌳 About YGGDRASIL and OMA Quant**

YGGDRASIL is the audit engine behind this series: the verdict is sealed before the backtest, every strategy faces 58 checks, and every attempt raises the bar.
It's built by **[OMA Quant](https://www.omaquant.com/pricing?cupon=OMAQUANT-10)**, a quantitative research house for independent investors: live strategy signals, macro and derivatives research, market data and research tools.
Run the same engine on your own strategies with **[OMA Lab](https://www.omaquant.com/lab?cupon=OMAQUANT-10)**.

*YGGDRASIL es el motor de auditoría de esta serie: el veredicto se sella antes del backtest, cada estrategia pasa 58 comprobaciones y cada intento sube el listón. Lo construye [OMA Quant](https://www.omaquant.com/pricing?cupon=OMAQUANT-10), una casa de research cuantitativo para inversores independientes.*

⭐ **[Star the repo](https://github.com/HMphysics/Strategies-OMA-Quant)** to follow the 216 books · If it's useful, share it: **`OMAQUANT-10`** gives you **[10% off OMA Quant](https://www.omaquant.com/pricing?cupon=OMAQUANT-10)**

</div>

<sub>Parent strategy: [Strategy 4 · Risk parity with a 12-month trend filter](../004-risk-parity-trend). Volatility targeting as in most risk parity funds; financing at T-bill + 0.5% on the borrowed part. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
