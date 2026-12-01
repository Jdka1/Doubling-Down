# AGENTS.md

## Project
Monte Carlo simulation of the Martingale (double-down-on-loss) betting strategy. All code is in `doubling_down.ipynb`. `README.md` explains the motivation and shows the result graphs in `images/`.

## Layout
- `doubling_down.ipynb`: the whole project.
  - `BettingStrategy` and `MartingaleStrategy` choose the bet.
  - `CoinFlipGame` plays one game.
  - `MonteCarloSimulator` runs many games and plots them.
  - `analyze_ev_over_time` and `analyze_ev_vs_starting_cash` produce the EV plots, and the sweep cells (`run_massive_sweep`) produce the win-probability × bankroll plots.
- `images/`: PNGs embedded in the README: `intra_game`, `final_outcomes`, `ev_over_time`, `ev_vs_bankroll`, `parametric_sweep`.

## Setup
Python 3 with `numpy` and `matplotlib` (plus Jupyter to run the notebook). Use a virtualenv.

## Regenerating the graphs
1. Run the notebook cells, or run their code in a script with the `Agg` matplotlib backend.
2. Save each figure to `images/` under the names above. The README embeds those filenames.
3. Seed `random` and `numpy.random` (the README used seed 42) so the numbers quoted in the README match.
4. If results change, update the numbers in the README text to match.

## Conventions
- Keep the notebook's simulation logic in the existing classes. Add new strategies as `BettingStrategy` subclasses.
- Keep the README concise.
- Never commit secrets. The notebook's embedded base64 images are expected.
- Commit messages are short and imperative. Work on `main`.
- The main simulations use `win_prob=0.5`. The parametric sweep covers 0.45, 0.48, 0.50 and 0.52.
