# Doubling-Down

Monte Carlo test of the **Martingale betting strategy**: bet $1 on a coin flip, double the bet after every loss, reset to $1 after a win. It looks like a guaranteed way to win, because one win recovers all earlier losses plus $1. The main simulations use a fair coin ($p=0.5$) with a finite bankroll and a bet cap. The sweep below also covers unfair odds ($p=0.45$ and $0.48$, like roulette) and favorable odds ($p=0.52$).

Code and simulations are in [`doubling_down.ipynb`](doubling_down.ipynb). The plots below come from the notebook's code, run with seed 42.

## Theory (applies to every simulation)

Let $p$ be the win probability, $q = 1-p$, $W_t$ the bankroll after flip $t$ and $b_t$ the bet on flip $t$ (even-money payout). Each bet has expected gain

$$\mathbb{E}[\Delta W_t \mid b_t] = b_t\,(p - q) = -(1-2p)\,b_t .$$

Bets are chosen using only past outcomes, so the optional stopping theorem applies to any stopping time $T$ with $\mathbb{E}[T] < \infty$ (a turn cap, bust or profit goal):

$$\boxed{\;\mathbb{E}[W_T] = W_0 - (1-2p)\,\mathbb{E}\!\left[\sum_{t=1}^{T} b_t\right]\;}$$

- For $p<\tfrac12$ the expected profit is negative, and it is proportional to the **total amount wagered**.
- For $p=\tfrac12$ it is exactly $0$.
- For $p>\tfrac12$ it is positive.

Martingale can't change the sign. It only changes how much is wagered and how the outcome is distributed: frequent $+\$1$ wins against rare, large losses.

**One doubling cycle.** A cycle starts at bet $1$ and ends on the first win, or on bust. With bankroll $B$ you can afford $n=\lceil \log_2(B+1)\rceil$ consecutive losses (cumulative loss $2^n-1\approx B$). Then

$$P(\text{cycle bust}) = q^{n}, \qquad \mathbb{E}[\text{cycle profit}] \approx (1-q^n)(+1) - q^n(2^n-1) = 1-(2q)^n .$$

Here $2q>1$ when $p<\tfrac12$, so $(2q)^n$ grows with $n$ and the cycle EV is negative. It equals $0$ at $p=\tfrac12$. The expected number of flips per cycle is $(1-q^n)/p$.

## Results

### 1. Individual games ($p=0.5$)
![Intra-game trajectories](images/intra_game.png)

Most runs climb slowly in small steps, then drop sharply during a losing streak. A run either recovers, as Runs 1, 5 and 7 do, or the doubling bets exhaust the bankroll and it goes to $0, as Runs 4 and 8 do. Even with a fair coin the strategy produces many small wins and a few very large losses.

### 2. Final outcomes (500 games, $100 start, stop at $150 or after 200 flips, $p=0.5$)
![Final outcomes](images/final_outcomes.png)

About 65% of games reach the $150 goal and about 32% end in ruin. The average final bankroll is about $100, which equals the start. The frequent wins are exactly offset by the rarer, larger losses.

**Theory.** With $p=\tfrac12$ the boxed formula gives $\mathbb{E}[W_T]=W_0=100$ exactly, because the wager term is multiplied by $1-2p=0$. The distribution is bimodal, with mass $\approx 0.65$ at $150$ and $\approx 0.32$ at $0$, and the rest in between. As a check, $0.65\times150\approx 98$, and the in-between outcomes make up the remaining $\approx 2$. A 65% win rate and a zero EV are consistent: a typical win nets about $+\$50$ and a bust costs the full $\$100$, so the win rate is $\approx 2/3$.

### 3. Expected value over time (5,000 games, $p=0.5$)
![EV over time](images/ev_over_time.png)

The average bankroll stays close to $100 for all 200 flips. The wiggles of about $\pm$1 are sampling noise, since the mean of 5,000 games still has a standard error of roughly $\$1$. Doubling the bet after losses doesn't create an edge, and it doesn't create a loss either.

**Theory.** $\mathbb{E}[W_t]=100$ for every $t$, so the true curve is a flat line at the break-even level. Any drift away from it is Monte Carlo error. Bust paths contribute $0$, and the rarer huge-bet paths contribute offsetting amounts.

### 4. Expected net profit vs. bankroll size (2,000 games each, 100 flips, $p=0.5$)
![EV vs bankroll](images/ev_vs_bankroll.png)

Expected net profit is about $0$ at every bankroll, with values between about -$1.2 and +$1.9. The scatter is sampling noise: there is no trend with bankroll size. A bigger bankroll lowers the probability of ruin but doesn't change the expected profit.

**Theory.** $\mathbb{E}[\text{net}]=0$ for all $B$. The per-cycle edge is $1-(2q)^n=1-1^n=0$ for every $n$, so a larger bankroll ($n$ larger) only rebalances the split between small wins and rare busts, with $P(\text{cycle bust})=2^{-n}$ falling as $n$ grows. The standard error of each point is large because the payoff is heavy-tailed (mostly small gains, occasional large losses), so the simulated points move around zero by about $\pm$1 to 2 dollars.

### 5. Parametric sweep: win probability × bankroll (5,000 games each, 150 flips)
![Parametric sweep](images/parametric_sweep.png)

Win probabilities are $p\in\{0.45, 0.48, 0.50, 0.52\}$ and bankrolls are $\{15,31,63,127,255,511\}$.

- **Expected net profit (top left):** the sign is set by $p$ alone.
  - At $p=0.45$ profit falls from -$11 to -$81 as the bankroll grows.
  - At $p=0.48$ it falls from -$6 to -$26.
  - At $p=0.50$ it stays near $0$, within sampling noise.
  - At $p=0.52$ it rises from +$7 to +$24.
- **Ruin probability and heatmap (top right, bottom right):** ruin falls steadily as the bankroll grows. At $p=0.50$ it goes from 0.80 at $15 to 0.09 at $511, and at $p=0.45$ from 0.94 to 0.20.
- **Survival (bottom left):** survival time rises with bankroll and is capped at 150 flips.

**Theory.** The boxed formula predicts the top-left panel directly: the sign of $\mathbb{E}[\text{net}]$ is the sign of $2p-1$ at every bankroll, and the magnitude is $|1-2p|$ times expected wagered. At $p=0.5$ the cycle EV is exactly $1-1^n=0$, so Martingale is a fair game, but it is still ruinous in probability. A static-bankroll estimate of ruin over $m$ cycles is $1-(1-q^n)^m$, with $m\approx 150\,p/(1-q^n)$ cycles in 150 flips. It overestimates the observed ruin probability because the bankroll grows by $\$1$ per cycle, which adds room for deeper doubling. As the number of flips goes to infinity at $p=0.5$, ruin probability goes to $1$, and the EV stays $0$ only because of rare, unboundedly large gains. The optional-stopping argument above needs a bounded stopping time, and an unbounded game with a finite bankroll has none. Even at $p=0.52$, ruin is still 6% to 73% likely, even though the EV is positive.

## Takeaway

Martingale trades frequent small wins for rare catastrophic losses. It does not change the expected value, whose sign is set by the odds alone. Doubling raises the amount wagered, so a negative edge costs more in dollars.
