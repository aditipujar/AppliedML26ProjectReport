---
layout: default
title: "Future Work"
nav_order: 8
---

# Future Work

Our results show that a cheap metric can only be trusted inside the range where it has been checked against games, and setting or re-checking that range takes games. Two directions follow from this: building better value networks, and making playing cheaper. This page describes where we stand on each.

## Combining value functions in a Mixture of Experts

The five networks of one recipe differ in strength by 16 to 51 Elo even though they are trained in exactly the same way, so each trained network carries some error that the others do not. We therefore treated our 63 trained value networks as a *Mixture of Experts*: at every candidate move each network gives its win probability, and the player uses their plain average. The core takeaway of this round of experiments is that

### Averaging the opinions of many value networks picks better moves than any single network, by a margin worth an estimated +130 Elo.

<ul>
<li>On 19,681 recorded decisions, the mixture loses 1.98 × 10⁻³ less win probability per decision than the standard "Strong full" networks (95% interval 1.55 to 2.41). That is roughly twice the gain of the best single network (1.19).</li>
<li>Using the same calibration between per-move regret and Elo as before, this corresponds to an estimated <b>+130 Elo</b> (95% interval +102 to +159) over "Strong full". Even after correcting for how much this calibration has overstated gains in the past, the mixture is predicted to be clearly stronger.</li>
<li>This is an estimate, not a measurement: games to determine the true Elo of the mixture are still to be played.</li>
</ul>

### How the mixture was evaluated

All results come from the 20,000-decision test set, without playing any new games. Our mixture is the simplest form of a Mixture of Experts - every expert is weighted equally and there is no gating network choosing between them. Each player is scored with per-move regret against the played-out judge, the only cheap metric that ordered networks of different recipes, sizes and training lengths correctly. We report every player as *better than Strong full*: the regret of the five standard networks minus the regret of the player, compared decision by decision, in units of $10^{-3}$ win probability (higher is better). Intervals are 95% bootstrap intervals that resample whole games, since decisions from one game are not independent. Where weights were learned, we trained on four folds of game seeds and scored on the fifth, so that no decision was scored by a model that had seen it.

Before any new analysis, our pipeline reproduced the earlier regrets of all 63 networks to within $5 \times 10^{-11}$ and the earlier bootstrap intervals exactly.

<figure style="margin:1.5rem 0; text-align:center;">
  <img src="{{ '/assets/img/moe-regret-gain.png' | relative_url }}" alt="Bar chart of the per-move regret gain over Strong full for mixtures of networks and for single networks, with rough Elo on a second axis" style="max-width:100%; height:auto;">
  <figcaption style="font-style:italic; margin-top:0.5rem;">Mixtures of many networks pick better moves than any single network or small average. Bars show how much less win probability per move each player loses than "Strong full" (95% intervals), with a rough Elo scale on the top axis. Bars marked † lie beyond the range the Elo calibration was fitted on, so their Elo scale is an extrapolation</figcaption>
</figure>

| Player | Networks | Better than Strong full (×10⁻³) [95%] |
|---|---|---|
| Mixture of the 50 strength-scale networks | 50 | +2.13 [+1.66, +2.60] |
| Mixture with learned weights (listwise loss) | 63 | +2.13 [+1.67, +2.61] |
| Mixture of all 63 networks | 63 | +1.98 [+1.55, +2.41] |
| Average of the best 10 (chosen on training folds) | 10 | +1.44 [+1.06, +1.86] |
| Best single network, chosen in hindsight (128×2) | 1 | +1.19 [+0.70, +1.66] |
| Average of the 5 "Strong full" seeds | 5 | +0.93 [+0.63, +1.23] |
| Best single network, chosen on training folds | 1 | +0.65 [+0.18, +1.13] |

For scale, the 1-epoch 512×2 networks score +0.96 on this metric and measured +57 Elo in games. Three further observations -

<ul>
<li> <b>Learning the weights adds nothing.</b> The learned weights beat equal weights by only +0.15 [−0.16, +0.45]. With 32 playouts per candidate the judge is too noisy to learn from at this size, so equal weighting is the robust choice.</li>
<li> <b>The gain is part noise reduction, part diversity.</b> Averaging just the five seeds of "Strong full" captures 47% [30%, 66%] of the full mixture's gain. The rest comes from combining networks trained on different data, sizes and training lengths.</li>
<li> <b>The experts must be good.</b> Averaging the five seeds of a weak heuristic or self-play recipe does not beat "Strong full" (−1.01 to −0.11), so averaging alone cannot rescue weak networks.</li>
</ul>

### From regret to Elo

To translate regret into Elo we reuse the calibration from the Results: a straight line of measured Elo on per-move regret over the 30 standard-size networks outside the weak heuristic recipes. Its slope gives 66 Elo per $10^{-3}$ of regret (95% interval 48 to 83, correlation −0.83), and it reproduces the earlier conversions to within 1 Elo. This calibration has overstated measured gains every time it was checked in games, by 1.03 to 2.40 times (median 1.35), so we also report deflated estimates:

| Player | Estimated Elo vs Strong full [95%] | Deflated by the median ratio (1.35×) | Deflated by the worst ratio (2.40×) |
|---|---|---|---|
| Mixture of the 50 strength-scale networks | +141 [+109, +171] | +104 | +59 |
| Mixture of all 63 networks | +130 [+102, +159] | +97 | +54 |
| Best single network, chosen in hindsight | +79 [+46, +109] | +58 | +33 |

These numbers should be read with three caveats -

<ul>
<li> <b>They are extrapolated.</b> The calibration networks reach at most +0.82 × 10⁻³, while the mixtures reach about +2. No single network has ever been measured that far out.</li>
<li> <b>The slope itself is uncertain.</b> Including the slope's interval widens the range for the mixture to +75 to +201.</li>
<li> <b>A mixture is more expensive.</b> It reads 63 networks at every position instead of one. Since the game engine dominates the cost of play, we expect a game to cost a few times more, not 63 times; this has not yet been measured.</li>
</ul>

### Next steps

The estimated gain now has to be confirmed in games, and ideally kept at the cost of a single network.

<ol>
<li> <b>Measure the true Elo of the mixture.</b> The mixture of all 63 networks plays 500 games against the five "Strong full" networks (100 each, both sides, on new game seeds), the same protocol used for the training-length networks. Our existing ensemble player already supports equal weights, so no new player code is needed.</li>
<li> <b>Distil the mixture into one network.</b> We fine-tune single networks so that their ordering of candidate moves matches the mixture's, using a listwise ranking loss with a binary cross-entropy anchor, and compare this with pointwise distillation and an outcome-loss control. If one network can absorb even half of the mixture's gain, it plays stronger at no extra cost per move.</li>
</ol>

## Making the game engine faster

Playing is the bottleneck of the whole evaluation, so we also worked on making it cheaper. Three engine changes make copying a game state, which the player does about 22 times per decision, cheap; no rule and no random draw changes. On 15 recorded games replayed on both engines, a game took 289 CPU-seconds before and 27 after (10.9 times faster), and every check found identical games. The 67,500-game tournament took 478 minutes on 110 processes; before the change it would have taken about 3.6 days (extrapolated, not measured).

The engine is still most of the CPU time, so a compiled engine would pay off if it could reproduce every stored game exactly.

---

[← Previous]({{ '/conclusion/' | relative_url }}) | [Next →]({{ '/references/' | relative_url }})
