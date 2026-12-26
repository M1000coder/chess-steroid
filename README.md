# ♟️ Chess Steroid

**Elo, expected score and training time that adds up.**

Twelve calculators with real formulas, live results, favourites, copyable summaries and JSON import/export — in one file that runs entirely in your browser. Built for chess players and club coaches who want the number now, not another account.

![Chess Steroid](assets/hero.svg)

## Try it

Open `index.html`, or use the live page: https://m1000coder.github.io/chess-steroid/

Pick a tool, type your numbers, read the result. Star your favourites; they are remembered on this device only.

## The 12 tools

- **Expected score** (points/game)
- **Rating change win** (Elo points)
- **Rating change loss** (Elo points)
- **Performance rating** (Elo)
- **Win probability approx** (%)
- **Games to target** (games)
- **Training hours yearly** (hours/year)
- **Tournament score needed** (points)
- **Clock time per move** (seconds/move)
- **Opening repertoire size** (lines)
- **Puzzle accuracy** (%)
- **Club dues value** (€/evening)

## Honest limits

- Estimates from standard formulas and the assumptions shown in each field — verify critical values (safety, health, money) before acting.
- Nothing is uploaded: no account, no tracking, works offline after first load.
- Data lives in your browser's localStorage; export JSON to keep a copy.

## Run the tests

```bash
node tests/test.js
```
