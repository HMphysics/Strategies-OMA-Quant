<div align="center">

# Book 4 · In progress · Machine Learning for Factor Investing

**216 Quant Books · From episode 24** · Book 4 of 216 · Guillaume Coqueret and Tony Guida, *Machine Learning for Factor Investing* (2023)

**[📖 Episode 24](https://hmaquant.substack.com/p/216-quant-books-episode-24-the)** · **[📖 Episode 25](https://hmaquant.substack.com/p/216-quant-books-episode-25-ten)** · **[📖 Episode 26](https://hmaquant.substack.com/p/216-quant-books-episode-26-the)** · **[📖 Episode 27](https://hmaquant.substack.com/p/216-quant-books-episode-27-what)** · **[📚 The book, free online](https://www.mlfactor.com/)** · **[𝕏 @_HMPhysics_](https://x.com/_HMPhysics_)**

</div>

> **English** below · **[Español más abajo](#-español)**

## The book

One question, asked with one model after another: from what is known about each company today, which stocks will do better? Penalized regressions, trees, random forests, boosting, neural networks, support vector machines, Bayesian methods, and then the part most courses skip: how to combine them, how to validate them and how to turn a forecast into a portfolio. Free online, with the code in R and notebooks in Python.

What sets it apart is how little it promises. Most of its models barely beat a forecast of zero, and it says so. An extra 1.5% a year over equal weight, it warns, would already be a great achievement.

## Strategies from this book so far

| # | Strategy | Chapter | Years | Sharpe | Index Sharpe | Max DD | Index DD | 2026 return | Verdict | File |
|:-:|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 21 | Boosted trees on the Nasdaq-100 | 12, with 4 and 6 | 2013-2025 | 0.72 | 0.88 (QQQ) | −33.2% | −35.1% | +4.6% | Not accepted | [open](../../strategies/021-boosted-trees-ndx) |
| 22 | Ten neural networks on the Nasdaq-100 | 7, with 12 | 2013-2025 | 0.70 | 0.88 (QQQ) | −35.1% | −35.1% | +13.9% | 🟡 Middle ground | [open](../../strategies/022-neural-networks-ndx) |
| 23 | A random forest on the Nasdaq-100 | 6, with 12 | 2013-2025 | 0.75 | 0.88 (QQQ) | −30.5% | −35.1% | +2.1% | 🟡 Middle ground | [open](../../strategies/023-random-forest-ndx) |
| 24 | Sparse hedging on the Nasdaq-100 | 5 | 2010-2025 | 0.85 | 0.89 (QQQ) | −31.0% | −35.1% | +13.8% | 🟡 Middle ground | [open](../../strategies/024-sparse-hedging-ndx) |

<sub>10 bp per side. Index: buying QQQ over the same years. 2026 is unseen data, to 14 December. Sharpe over the T-bill rate.</sub>

More ideas from the book are queued, each one with its own episode. This page grows as they go through YGGDRASIL.

---

## 🇪🇸 Español

**216 libros quant · Libro 4, en curso desde el episodio 24:** Guillaume Coqueret y Tony Guida, *Machine Learning for Factor Investing* (2023).

**El libro.** Una sola pregunta, con un modelo detrás de otro: con lo que se sabe hoy de cada empresa, ¿qué acciones irán mejor? Regresiones penalizadas, árboles, random forests, boosting, redes neuronales, máquinas de vectores soporte y métodos bayesianos, y después lo que casi ningún curso cuenta: cómo combinarlos, cómo validarlos y cómo pasar de una previsión a una cartera. Gratis en internet, con el código en R y cuadernos en Python. Promete poco: casi ninguno de sus modelos mejora mucho a prever cero, y lo dice.

**Estrategias del libro hasta ahora.**
- **[Estrategia 21 · Boosting de árboles en el Nasdaq-100](../../strategies/021-boosted-trees-ndx)**: 80 árboles, reentrenados cada mes, compran la mitad del índice con mejor previsión. Se aprenden el pasado y no aciertan el año siguiente. Sharpe 0,72 frente a 0,74 del 1/N y 0,88 de QQQ. No aceptada.
- **[Estrategia 22 · Diez redes neuronales en el Nasdaq-100](../../strategies/022-neural-networks-ndx)**: la media de diez redes, reentrenadas cada diciembre, elige la mitad del índice. Casi todo lo que aprenden es una línea recta, y una regresión rinde lo mismo. Sharpe 0,70 frente a 0,74 del 1/N y 0,88 de QQQ. Media: no pasa el listón, pero no es una mala cartera.
- **[Estrategia 23 · Un random forest en el Nasdaq-100](../../strategies/023-random-forest-ndx)**: 40 árboles independientes, reentrenados cada mes, votan la mitad del índice. Bate al 1/N, a la regresión y al boosting, por poco: con otros 20 sorteos gana al 1/N en 10 y pierde en 10. Sharpe 0,75 frente a 0,74 del 1/N y 0,88 de QQQ. Media: no pasa el listón.
- **[Estrategia 24 · Cobertura dispersa en el Nasdaq-100](../../strategies/024-sparse-hedging-ndx)**: no prevé nada. Cada acción se explica con unas pocas de las demás y pesa más la que va a su aire. La misma rentabilidad que el 1/N con casi tres puntos menos de volatilidad, y más tranquila los 16 años. Sharpe 0,85 frente a 0,75 del 1/N y 0,89 de QQQ (2010-2025). Media: no pasa el listón, pero es la mejor del libro.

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

<sub>Book: Guillaume Coqueret and Tony Guida, Machine Learning for Factor Investing (2023), free to read at mlfactor.com. The book belongs to its authors; none of it is hosted here. Educational content, not financial advice. Backtests do not guarantee future returns.</sub>
