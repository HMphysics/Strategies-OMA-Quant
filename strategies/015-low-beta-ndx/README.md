<div align="center">

# Strategy 15 · Buying the low-beta Nasdaq-100

**216 Quant Books · Episode 16** · Book 2 · Paul Söderlind, *Lecture Notes in Empirical Asset Pricing* (2023)

**[📖 Full episode on Substack](https://hmaquant.substack.com/p/216-quant-books-episode-16-low-beta)** · **[🧵 Thread on X](https://x.com/_HMPhysics_/status/2133162642814681508)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The idea

The CAPM says a stock's expected return rises with its beta. In Söderlind's notes that line barely shows up: across the 25 Fama-French portfolios from 1970 to 2022, beta hardly explains average returns, and within each size group the relation runs the wrong way. A Fama-MacBeth regression with a constant puts the market premium at −7.3% a year.

If return doesn't rise with beta, the calm stocks should earn about as much as the wild ones with less risk, and a portfolio of them should have a better Sharpe ratio. The book doesn't build that portfolio. We did, on the Nasdaq-100.

![Calmer than the Nasdaq-100, and far behind it](img/01_curvas.png)

## How it plays

| | |
|---|---|
| **Universe** | Each year's Nasdaq-100 members, as they were at the time |
| **Beta** | Covariance with QQQ over variance of QQQ, daily returns of the last year |
| **Position** | The 20% with the lowest beta (about 20 stocks), equal weight |
| **Rebalance** | Monthly, at the last close of the month. A stock that stops trading goes to cash until the next rebalance |
| **Costs** | Long only, no leverage, 10 bp per side |
| **Sample** | February 2007 to December 2025, plus 2026 as unseen data |

It holds about 19 stocks at a time and went through 142 names in 19 years, turning over about three times its capital a year. The regulars: Costco and O'Reilly (in the basket 70% of the months), Dollar Tree (65%), Amgen (57%), Gilead and Paychex (54%), Mondelez (49%). Its beta against QQQ is 0.60.

## The record

| | Sharpe | CAGR | Vol | Max DD | Calmar | 2026 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **Low-beta fifth** | **0.57** | **10.2%** | **17.0%** | **−45.0%** | **0.23** | **0.5%** |
| High-beta fifth (the mirror) | 0.59 | 17.0% | 33.6% | −64.5% | 0.26 | 51.8% |
| Nasdaq-100, equal weight | 0.57 | 12.4% | 22.3% | −55.2% | 0.23 | 21.1% |
| 60% QQQ, always (same beta) | 0.71 | 10.5% | 13.4% | −35.2% | 0.30 | 13.3% |
| QQQ, buy and hold | 0.71 | 15.9% | 22.3% | −53.4% | 0.30 | 20.3% |

<sub>February 2007 to December 2025, same engine and costs for every line. 2026 is the return from January to 28 September, the last day with prices for single stocks (corrected on 16 December: the first version measured QQQ to 30 October). Calmar = CAGR / |max drawdown|. Sharpe over the T-bill rate.</sub>

## Is the beta line flat?

Split the Nasdaq-100 into five beta groups every month: return rises with beta, from 10.0% a year to 17.1%, but the Sharpe doesn't. 0.56 for the calmest group, 0.59 for the wildest, and the three in the middle below both. Risk-adjusted, the line is flat, as the book says. But the calm end isn't rewarded either: it simply earns less.

![Five beta groups](img/02_quintiles.png)

## Where it helps and where it hurts

It shines in bear markets: −31% in 2008 against −42% for QQQ, +19% in 2011 against +3.5%, +5% in 2022 against −33%.

![Drawdowns](img/03_caidas.png)

But a low beta isn't a shield: its worst fall was still −45%, from October 2007 to March 2009. And when tech runs, it stays far behind: 13% against 55% in 2009, 12% against 33% in 2017, 26% against 48% in 2020, 11% against 55% in 2023. It lost 12% in 2018, a year QQQ closed flat. It beat QQQ in 5 of 18 full years.

![Year by year](img/04_anios.png)

## The honest comparison

A beta of 0.60 means holding less market. The plainest way to get the same beta is **60% in QQQ all the time** and the rest in T-bills: 10.5% a year, Sharpe 0.71, 13% volatility and a worst fall of −35%. It beats the low-beta basket on return, volatility and drawdown, with one fund.

The basket's correlation with QQQ is 0.78: part of its volatility is the twenty stocks' own noise, and it isn't paid. The alpha after beta is 0.3% a year (t 0.1). Shift the whole calendar of monthly baskets by a random amount, so each basket is held at the wrong time, and the typical version has a Sharpe of 0.61: **63% do at least as well as the rule**.

![Against the same beta and random dates](img/05_comparacion.png)

## What the engine checked

YGGDRASIL runs the same 58 checks on every strategy, and every variant we looked at counts against it: 18 attempts here.

![Checks by block](img/06_motor.png)

**Where it does well**
- **The data and the code are clean.** Integrity, sample size, operational limits and the return series all pass.
- **Robust to its settings.** Beta over six or twelve months: Sharpe 0.57; over two years: 0.45. Buying from the lowest 10% to the lowest 50%: between 0.49 and 0.58.
- **Not carried by a few trades.** Without the 5 best, the Sharpe is still 0.50.
- **Cheap to run.** With five times the costs, 0.50. A day late or at the next open doesn't hurt it.
- **Less risk than QQQ:** 17% volatility against 22%, and 8 points less of worst fall.

**Where it struggles**
- **It loses to QQQ.** Sharpe 0.57 against 0.71, and 5.7 points less a year.
- **The same beta is cheaper elsewhere.** 60% QQQ and 40% T-bills beats it on every count.
- **The selection adds nothing.** Alpha of 0.3% a year, and the same baskets at the wrong dates do as well.
- **Long dry spells.** Its rolling one-year Sharpe fell to −1.6 in October 2008, and from 2023 to 2025 it trailed QQQ by 10 to 44 points a year.
- **2026 so far.** +0.5% to 28 September, against +20.3% for QQQ.

## The verdict

**Not accepted by YGGDRASIL.**

The book's observation holds on the Nasdaq-100 too: risk-adjusted, high beta doesn't beat low beta. But a flat line doesn't make low beta a bargain. In the book's portfolios much of that pattern comes from value stocks that earned more without more beta, and a beta sort doesn't buy that. Here the calm stocks earn less, roughly in line with the risk they skip, and twenty of them carry noise that a slice of the index doesn't. If what you want is a calmer Nasdaq, hold less of it.

**[Open the full visual report](report.html)** (download and open in your browser).

---

## 🇪🇸 Español

**216 libros quant · Episodio 16 · Estrategia 15 de la serie · Libro 2:** Söderlind, *Lecture Notes in Empirical Asset Pricing* (2023).

**La idea.** Según el CAPM, la rentabilidad esperada de una acción sube con su beta. En las notas de Söderlind esa relación apenas aparece: en las 25 carteras de Fama-French de 1970 a 2022, la beta casi no explica la rentabilidad media. Si es así, las acciones tranquilas deberían rendir parecido a las nerviosas con menos riesgo, y su cartera tener mejor Sharpe. El libro no hace la cartera; nosotros sí, en el Nasdaq-100.

**Cómo juega.** A cierre de cada mes se calcula la beta frente a QQQ de cada miembro del Nasdaq-100 de ese año, con las rentabilidades diarias del último año, y se compra el 20 % de beta más baja a peso igual. Solo largos, sin apalancar, 10 pb por lado. Lleva unas 19 acciones; las más habituales, Costco, O'Reilly, Dollar Tree, Amgen, Gilead y Paychex. Su beta frente a QQQ es 0,60.

**Resultados 2007-2025.** Sharpe 0,57, 10,2 % al año, volatilidad del 17 % y caída máxima del −45 %. QQQ da 0,71, 15,9 % y −53 %. Aguanta mejor los años malos (2008, −31 % frente a −42 %; 2022, +5 % frente a −33 %), pero se queda muy atrás cuando la tecnología sube: de 2023 a 2025, 11 %, 8 % y 11 % frente a 55 %, 26 % y 21 %.

**Lo que no cuadra.** Por grupos de beta el Sharpe es plano, como dice el libro: 0,56 en el grupo más tranquilo y 0,59 en el más nervioso. Pero eso no premia la beta baja. El rival justo, un 60 % fijo en QQQ (la misma beta), rinde 10,5 % al año con Sharpe 0,71 y caída del −35 %: gana en todo. Y si se mueven las mismas cestas a fechas al azar, el 63 % de las versiones lo hace igual o mejor.

**El motor.** 58 comprobaciones y 18 intentos contados.
- Lo bueno: datos y código limpios, estable con distintas ventanas y tamaños, no depende de unas pocas operaciones, barata de operar y con menos riesgo que QQQ.
- Lo malo: pierde frente a QQQ, la misma beta sale más barata con un 60 % de QQQ, la selección no aporta alfa y tiene rachas largas muy por detrás.

**Veredicto: no aceptada por YGGDRASIL.** Ajustada por riesgo, la beta alta no gana a la baja, pero la baja tampoco gana: rinde menos, más o menos en proporción al riesgo que se ahorra. Para tener un Nasdaq más tranquilo basta con tener menos Nasdaq.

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

<sub>Book: Paul Söderlind, Lecture Notes in Empirical Asset Pricing (PhD), University of St. Gallen, 2023, free on [the author's website](https://sites.google.com/site/paulsoderlindecon/home/courses). The CAPM tests on the 25 Fama-French portfolios are in sections 8.2 and 8.3, and Fama-MacBeth in section 8.9. Index membership by year: survivorship bias is reduced but not fully removed, and stocks that left the index are adjusted for splits but not for dividends. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
