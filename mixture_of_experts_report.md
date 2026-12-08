# A Mixture of Experts for Twilight Struggle Value Networks


## Key Findings

The core takeaway of this round of experiments is -

### Averaging the opinions of many value networks picks better moves than any single network, by a margin worth an estimated +130 Elo.

We treat our 63 trained value networks as a *Mixture of Experts*: at every candidate move each network gives its win probability, and the player uses their plain average. On 19,681 recorded decisions, this mixture loses 1.98 × 10⁻³ less win probability per decision than the standard "Strong full" networks (95% interval 1.55 to 2.41). That is roughly twice the gain of the best single network (1.19).

Using the course's own calibration between regret and Elo, this corresponds to an estimated **+130 Elo** (95% interval +102 to +159) over "Strong full". Thus, even after correcting for how much this calibration has overstated gains in the past, the mixture is predicted to be clearly stronger. This is an estimate, not a measurement: games to determine the mixture's true Elo are under way.

## Experimental Design

All results come from the 20,000-decision test set, without playing any new games. Our mixture is the simplest form of a Mixture of Experts: every expert is weighted equally and there is no gating network choosing between them.

- **Decisions:** 19,681 decisions with at least two candidate moves, from 3,873 games between strong value networks.
- **Judge:** every candidate is played out to the end of the game 32 times by the strong heuristic player, and its value is the mover's average result. This *played-out judge* is the only cheap metric that ordered networks of different recipes, sizes and training lengths correctly in our earlier work.
- **Metric:** *per-move regret*, i.e. the judge's value of its best candidate minus the judge's value of the candidate the player chooses. We report every player as *better than Strong full*: the five standard networks' regret minus the player's, compared decision by decision, in units of 10⁻³ win probability (higher is better).
- **Intervals:** 95% bootstrap intervals that resample whole games, since decisions from one game are not independent.
- **Learned weights:** where weights were learned, we trained on four folds of game seeds and scored on the fifth, so no decision was scored by a model that saw it.

Before any new analysis, our pipeline reproduced the published regrets of all 63 networks to within 5 × 10⁻¹¹, and the published bootstrap intervals exactly.

## Results

The mixtures of many networks clearly outperform every single network and every small average.

| Player | Networks | Better than Strong full (×10⁻³) [95%] |
| --- | --- | --- |
| Mixture of the 50 strength-scale networks | 50 | +2.13 [+1.66, +2.60] |
| Mixture with learned weights (listwise loss) | 63 | +2.13 [+1.67, +2.61] |
| Mixture of all 63 networks | 63 | +1.98 [+1.55, +2.41] |
| Average of the best 10 (chosen on training folds) | 10 | +1.44 [+1.06, +1.86] |
| Best single network, chosen in hindsight (128×2) | 1 | +1.19 [+0.70, +1.66] |
| Average of the 5 "Strong full" seeds | 5 | +0.93 [+0.63, +1.23] |
| Best single network, chosen on training folds | 1 | +0.65 [+0.18, +1.13] |

For scale, the 1-epoch 512×2 networks score +0.96 on this metric and measured **+57 Elo** in games. Three further observations -

- **Learning the weights adds nothing.** The learned listwise weights beat equal weights by only +0.15 [−0.16, +0.45]. With 32 playouts per candidate the judge is too noisy to learn from at this size, so equal weighting is the robust choice.
- **The gain is part noise reduction, part diversity.** Averaging just the five seeds of "Strong full" captures 47% [30%, 66%] of the full mixture's gain. The rest comes from combining networks trained on different data, sizes and training lengths.
- **The experts must be good.** Averaging the five seeds of a weak-heuristic or self-play recipe does not beat "Strong full" (−1.01 to −0.11), so averaging alone cannot rescue weak networks.

## From Regret to Elo

The mixture of all 63 networks is predicted at +130 Elo over "Strong full", and at about +54 Elo even under the harshest correction we can justify.

To translate regret into Elo we reuse the course's calibration: a straight line of measured Elo on per-move regret over the 30 standard-size networks outside the weak-heuristic recipes. Its slope gives **66 Elo per 10⁻³** of regret (95% interval 48 to 83, correlation −0.83), and it reproduces the published conversions to within 1 Elo.

This calibration has overstated measured gains every time it was checked in games, by 1.03 to 2.40 times (median 1.35). We therefore also report deflated estimates:

| Player | Estimated Elo vs Strong full [95%] | Deflated by the median ratio (1.35×) | Deflated by the worst ratio (2.40×) |
| --- | --- | --- | --- |
| Mixture of the 50 strength-scale networks | +141 [+109, +171] | +104 | +59 |
| Mixture of all 63 networks | +130 [+102, +159] | +97 | +54 |
| Best single network, chosen in hindsight | +79 [+46, +109] | +58 | +33 |

These numbers should be read with three caveats -

- **They are extrapolated.** The calibration networks reach at most +0.82 × 10⁻³, while the mixtures reach about +2. No single network has ever been measured that far out.
- **The slope itself is uncertain.** Including the slope's interval widens the mixture's range to +75 to +201.
- **A mixture is more expensive.** It reads 63 networks at every position instead of one. Since the game engine dominates the cost of play, we expect a game to cost a few times more, not 63 times; this has not yet been measured.

## Next Steps

The estimated gain now has to be confirmed in games, and ideally kept at the cost of a single network.

1. **Measure the true Elo of the mixture.** The mixture of all 63 networks plays 500 games against the five "Strong full" networks (100 each, both sides, on new game seeds), the same protocol used for the training-length networks. Our existing ensemble player already supports equal weights, so no new player code is needed.
2. **Distil the mixture into one network.** We fine-tune single networks so that their ordering of candidate moves matches the mixture's, using a listwise ranking loss with a binary cross-entropy anchor, and compare this with pointwise distillation and an outcome-loss control. If one network can absorb even half of the mixture's gain, it plays stronger at no extra cost per move.
