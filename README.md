# Doubling-Down

Monte Carlo test of the **Martingale betting strategy**: bet $1 on a coin flip, double the bet after every loss, reset to $1 after a win. It looks like a guaranteed way to win, because one win recovers all earlier losses plus $1. The experiment checks whether that holds when the odds are slightly unfair (48% win chance, like roulette), the bankroll is finite and the table has a bet cap.

Code and simulations are in [`doubling_down.ipynb`](doubling_down.ipynb). The plots below come from the notebook's code, run with seed 42.

## Results

### 1. Individual games
![Intra-game trajectories](images/intra_game.png)

Most runs climb slowly in small steps, then drop sharply during a losing streak. A run either recovers, as Run 1 and Run 5 do, or the doubling bets exhaust the bankroll and it goes to $0, as Runs 4 and 8 do. The strategy produces many small wins and a few very large losses.

### 2. Final outcomes (500 games, $100 start, stop at $150 or after 200 flips)
![Final outcomes](images/final_outcomes.png)

About 56% of games reach the $150 goal, but about 41% end in ruin. The average final bankroll is about $87, below the $100 start. The frequent wins are paid for by the rarer, larger losses.

### 3. Expected value over time (5,000 games)
![EV over time](images/ev_over_time.png)

The average bankroll falls steadily, from $100 to about $79 after 200 flips. With a negative edge per flip, no betting pattern makes the expected value positive. Martingale only changes how the losses are spread out.

### 4. Expected net profit vs. bankroll size
![EV vs bankroll](images/ev_vs_bankroll.png)

A bigger bankroll does not fix it. Expected net profit gets worse as the bankroll grows, from about -$5 at $15 to about -$24 at $511. A larger bankroll survives more consecutive losses, so it keeps betting for the full number of flips. More flips mean more exposure to the house edge, and the rare ruin events cost more.

## Takeaway

Martingale trades frequent small wins for rare catastrophic losses. It does not change the expected value, which stays negative whenever the odds are against you.
