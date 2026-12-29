# GTO Genesis

[GTO Genesis](https://gtogenesis.com) is a poker study platform for No-Limit Hold'em cash games, built on an in-house Counterfactual Regret Minimization (CFR) solver and neural poker AI.

This organization publishes our public benchmarks, raw datasets, and standalone verification scripts so players, coaches, and researchers can audit our solver and AI claims independently.

<a href="https://gtogenesis.com">
  <img src="https://raw.githubusercontent.com/GTO-Genesis/.github/main/profile/solver-interface-nl50gg.png" alt="GTO Genesis study interface showing an NL50 GG 100bb 6-max cash BTN vs BB single-raised pot flop strategy on Qh8d6c with 13x13 range matrix, action frequencies, and AA combo breakdown">
</a>

*GTO Genesis study interface (NL50 GG 100bb 6-max cash, BTN vs BB single-raised pot on `Qh8d6c`). [Try a free custom AI flop solve at gtogenesis.com/try-ai-solver](https://gtogenesis.com/try-ai-solver).*

## Published benchmarks

All datasets, per-spot CSVs, complete strategy archives, and reproduction scripts live in [`GTO-Genesis/ai-benchmarks`](https://github.com/GTO-Genesis/ai-benchmarks).

| System | Latest release | Frozen suite | Headline result | Verification |
|---|---|---|---|---|
| **Solver Engine AI** (real-time custom flop solves) | [`v2`](https://github.com/GTO-Genesis/ai-benchmarks/tree/main/solver-engine-ai/benchmarks/v2) | 1,000 flop spots (6-max, 8-max straddle, HU, stress) | **0.1118%** mean Nash Distance (`0.1142%` clipped mean, `0.0817%` median; `97.9%` under `0.5%` pot) | All 1,000 flop strategy archives published; exact CFR referee cross-checked against **PioSOLVER 3 Pro** (`R² = 1.0000` EV parity, `R² = 0.9987` / `0.9986` ND parity across 66 spots) |
| **Bet Sizing AI** (optimal flop, turn, and river bet/raise sizing) | [`v2`](https://github.com/GTO-Genesis/ai-benchmarks/tree/main/bet-sizing-ai) | 1,500 spots (500 per street) | **0.0172%** flop / **0.0211%** turn / **0.0198%** river mean EV lost vs. exact-CFR best single size | Includes 745-spot single-size vs. 5-size GTO tree study and 75-spot solver convergence audit |

### Reproduce it yourself

- **Run our zero-dependency Python verification scripts** against your own PioSOLVER 3 Pro installation ([`solver-engine-ai/verification/scripts/`](https://github.com/GTO-Genesis/ai-benchmarks/tree/main/solver-engine-ai/verification/scripts)).
- **Test a custom solve live** with a free `QsTs7h` flop solve at [gtogenesis.com/try-ai-solver](https://gtogenesis.com/try-ai-solver).
- **Report issues or third-party checks** via [GitHub issues](https://github.com/GTO-Genesis/ai-benchmarks/issues).

## What GTO Genesis builds

- **In-house exact CFR solver:** Powers pre-solved No-Limit Hold'em cash libraries (solved below `0.2%` dEV for single-raised pots and `0.1%` dEV for all other spots) and exact turn/river solving ([solution accuracy](https://gtogenesis.com/product/solution-accuracy)).
- **Solver Engine AI:** Real-time custom flop solving and nodelocking in the browser.
- **Bet Sizing AI:** Automated bet and raise size selection across flop, turn, and river.

## Links

- Website: [gtogenesis.com](https://gtogenesis.com)
- Free AI solver demo: [gtogenesis.com/try-ai-solver](https://gtogenesis.com/try-ai-solver)
- About us: [gtogenesis.com/product/about](https://gtogenesis.com/product/about)
- Discord: [discord.gg/4CyTUzbmPv](https://discord.gg/4CyTUzbmPv)
- Contact: [support@gtogenesis.com](mailto:support@gtogenesis.com)
