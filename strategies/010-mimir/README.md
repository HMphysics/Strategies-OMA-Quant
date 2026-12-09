<div align="center">

# Strategy 10 · MÍMIR ✅

**216 Quant Books · Episode 11** · The first strategy of the series to pass · Built from what book 1 taught us · Daniel P. Palomar, *Portfolio Optimization* (2025)

**[📖 Full episode on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-11-mimir)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)** · **[🔑 The recipe, in OMA Research](https://www.omaquant.com/research?cupon=OMAQUANT-10)**

</div>

> **English** below · **[Español más abajo](#-español)**

> [!NOTE]
> **MÍMIR**, named after the Norse well of wisdom Odin gave an eye to drink from, is the first strategy of the series accepted by YGGDRASIL, so it's one we'd actually run. This file shows the evidence. **What it holds, its rules and the complete engine report are in [OMA Research](https://www.omaquant.com/research?cupon=OMAQUANT-10)**.

## What it is, in general

A long-only portfolio of liquid ETFs. It spreads its risk across several sources of return that barely move together, and keeps that risk balanced so no single one drives the result. It runs quietly, at about 5% volatility, and doesn't try to call the market.

![The first strategy to pass the engine](img/01_curvas.png)

## The record

| | Sharpe | CAGR | Vol | Max DD | Calmar | 2026 Sharpe |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **MÍMIR** | **0.92** | **5.8%** | **4.9%** | **−6.0%** | **0.97** | **1.51** |
| SPY at the same risk | 0.89 | 5.6% | 4.9% | −10.2% | 0.55 | 1.00 |
| SPY, buy and hold | 0.89 | 16.6% | 17.6% | −33.7% | 0.49 | 1.00 |

<sub>March 2009 to December 2025, same engine and 10 bp costs for every line. "SPY at the same risk" is SPY scaled to this strategy's volatility, the rest in T-bills. 2026 runs from January to October, data that played no part in designing anything. Calmar = CAGR / |max drawdown|.</sub>

At the same risk the return is about the same; the falls are 40% shallower. Worst month −3.0%, worst quarter −3.3%.

![Growth and falls, month by month](img/curva.gif)

![Drawdowns](img/02_caidas.png)

## Through the crises

![Crises](img/03_crisis.png)

+3.0% in the summer of 2011 (SPY −16%), −0.9% in 2022 when stocks and bonds fell together (SPY −24%), −5.5% in the Covid crash (SPY −33%). Its weak spot is fast, broad selloffs: −4.8% in the April 2025 tariff shock.

## Every year

![Calendar years](img/04_anios.png)

Positive in all 17 calendar years from 2009 to 2025; the worst was 2018, at +1.1%. The five worst falls, between −4% and −6%, were recovered within two to nine months.

## 2026, unseen data

![2026](img/05_2026.png)

January to October 2026: **+7.9%, Sharpe 1.51, worst fall −1.8%**. SPY at the same risk: +5.8%, Sharpe 1.00.

## What the engine checked

YGGDRASIL ran the same 58 checks, with 211 attempts counted against it.

![Checks](img/06_motor.png)

- **Not luck:** the deflated Sharpe holds even counting 211 attempts.
- **Its own thing:** beta 0.18 to the S&P 500, alpha about +1.7% a year.
- **Robust to execution:** with double costs or trading a day late, the Sharpe stays around 0.8.

It was re-audited after we corrected how the engine measures portfolios with several assets. Same strategy, same rules.

**What to keep in mind:** the return is modest on its own (5.8% a year); against SPY at the same risk the edge is in the falls more than in the Sharpe; 2021-2025 was its weakest stretch; and the sample starts in March 2009, so 2008 isn't in it.

## The verdict

> ### ✅ Accepted by YGGDRASIL · the first of the series
>
> A quiet portfolio that made money every year since 2009, never fell more than 6%, held up in almost every crisis, and kept doing it on data nobody had seen.
>
> **What it holds, the rules, the complete engine report and how we'd size it: [OMA Research](https://www.omaquant.com/research?cupon=OMAQUANT-10).**

---

## 🇪🇸 Español

> [!NOTE]
> **MÍMIR**, por el pozo de la sabiduría por el que Odín dio un ojo, es la primera estrategia de la serie que acepta YGGDRASIL, así que es una que operaríamos de verdad. Aquí están las pruebas. **Qué lleva, sus reglas y el informe completo del motor están en [OMA Research](https://www.omaquant.com/research?cupon=OMAQUANT-10)**.

**Qué es, en general.** Una cartera solo compradora de ETF líquidos. Reparte el riesgo entre varias fuentes de rentabilidad que apenas se mueven juntas y lo mantiene equilibrado, para que ninguna mande sola. Va tranquila, en torno al 5 % de volatilidad, y no intenta adivinar el mercado.

**Los números** (marzo de 2009 a diciembre de 2025, costes de 10 pb):

| | Sharpe | Rentab. anual | Vol. | Caída máx. | 2026 Sharpe |
|---|:-:|:-:|:-:|:-:|:-:|
| **MÍMIR** | **0,92** | **5,8 %** | **4,9 %** | **−6,0 %** | **1,51** |
| SPY al mismo riesgo | 0,89 | 5,6 % | 4,9 % | −10,2 % | 1,00 |
| SPY | 0,89 | 16,6 % | 17,6 % | −33,7 % | 1,00 |

- Positiva los 17 años de 2009 a 2025. El peor, 2018, con un +1,1 %.
- En las crisis: +3,0 % en 2011, −0,9 % en 2022 y −5,5 % en el Covid (el SPY, −16 %, −24 % y −33 %). Su punto débil son las caídas rápidas y generales: −4,8 % con los aranceles de abril de 2025.
- 2026, con datos que nadie había visto: +7,9 %, Sharpe 1,51 y caída máxima del −1,8 %.
- El motor: 58 comprobaciones y 211 intentos contados. No es suerte, beta 0,18 y alfa de +1,7 % al año. Se re-auditó después de corregir cómo el motor mide carteras de varios activos; misma estrategia, mismas reglas.
- A tener en cuenta: rinde poco sola, frente al SPY al mismo riesgo gana sobre todo en las caídas, 2021-2025 fue su peor tramo y la muestra no incluye 2008.

> ### ✅ Aceptada por YGGDRASIL · la primera de la serie
>
> **Qué lleva, las reglas, el informe completo y cómo la dimensionaríamos: [OMA Research](https://www.omaquant.com/research?cupon=OMAQUANT-10).**

---

<div align="center">

**🌳 About YGGDRASIL and OMA Quant**

YGGDRASIL is the audit engine behind this series: the verdict is sealed before the backtest, every strategy faces 58 checks, and every attempt raises the bar.
It's built by **[OMA Quant](https://www.omaquant.com/pricing?cupon=OMAQUANT-10)**, a quantitative research house for independent investors: live strategy signals, macro and derivatives research, market data and research tools.
Run the same engine on your own strategies with **[OMA Lab](https://www.omaquant.com/lab?cupon=OMAQUANT-10)**.

*YGGDRASIL es el motor de auditoría de esta serie: el veredicto se sella antes del backtest, cada estrategia pasa 58 comprobaciones y cada intento sube el listón. Lo construye [OMA Quant](https://www.omaquant.com/pricing?cupon=OMAQUANT-10), una casa de research cuantitativo para inversores independientes.*

⭐ **[Star the repo](https://github.com/HMphysics/Strategies-OMA-Quant)** to follow the 216 books · If it's useful, share it: **`OMAQUANT-10`** gives you **[10% off OMA Quant](https://www.omaquant.com/pricing?cupon=OMAQUANT-10)**

</div>

<sub>Built from ideas in Daniel P. Palomar, *Portfolio Optimization: Theory and Application* (2025). The composition and rules of accepted strategies are kept for OMA Research. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
