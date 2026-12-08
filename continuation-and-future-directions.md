---
layout: default
title: "Continuation and Future Directions"
nav_order: 7
---

# Continuation and Future Directions

The played-out judge, a stand-in for actual gameplay, was the only metric with meaningful results across data recipes and network sizes. A cheap metric can only be trusted inside the range where it has been checked against games, and setting or re-checking that range takes games. As a result, one of the directions for future work is inevitably to make the game-playing faster.

## Making the game engine faster

Playing is the bottleneck of the whole evaluation, so we worked on making it cheaper. Three engine changes make copying a game state, which the player does about 22 times per decision, cheap; no rule and no random draw changes. On 15 recorded games replayed on both engines, a game took 289 CPU-seconds before and 27 after (10.9 times faster), and every check found identical games. The 67,500-game tournament took 478 minutes on 110 processes; before the change it would have taken about 3.6 days (extrapolated, not measured).

The engine is still most of the CPU time, so a compiled engine would pay off if it could reproduce every stored game exactly.

<figure style="margin:1.5rem 0; text-align:center;">
  <img src="{{ '/assets/img/engine-speedup.svg' | relative_url }}" alt="Bar chart of CPU-seconds per game before and after the engine speed-up: 289 against 27, 10.9 times faster" style="max-width:100%; height:auto;">
  <figcaption style="font-style:italic; margin-top:0.5rem;">CPU-seconds per game on 15 recorded games replayed on both engines: the faster engine plays identical games 10.9 times faster</figcaption>
</figure>

The other option is to train better value functions, so that the networks we start with are already stronger and fewer of them have to be compared by playing.

## Improving gameplay: a Mixture of Experts

The five networks of one recipe differ in strength by 16 to 51 Elo even though they are trained in exactly the same way, so each trained network carries some error that the others do not. We therefore treated our 63 trained value networks as a *Mixture of Experts*: at every candidate move each network gives its win probability, and the player uses their plain average.

### Averaging the opinions of many value networks picks better moves than any single network, by a margin worth an estimated +130 Elo.

On 19,681 recorded decisions, scored with per-move regret against the played-out judge, the mixture loses 1.98 × 10⁻³ less win probability per decision than the standard "Strong full" networks (95% interval 1.55 to 2.41), roughly twice the gain of the best single network (1.19). With the calibration between regret and Elo from the Results, this corresponds to +130 Elo (95% interval +102 to +159).

<figure style="margin:1.5rem 0; text-align:center;">
  <img src="{{ '/assets/img/moe-regret-gain.png' | relative_url }}" alt="Bar chart of the per-move regret gain over Strong full for mixtures of networks and for single networks, with rough Elo on a second axis" style="max-width:100%; height:auto;">
  <figcaption style="font-style:italic; margin-top:0.5rem;">Mixtures of many networks pick better moves than any single network or small average. Bars marked † lie beyond the range the Elo calibration was fitted on, so their Elo scale is an extrapolation</figcaption>
</figure>

This is an estimate, not a measurement. The calibration is extrapolated well beyond the networks it was fitted on, and it has overstated measured gains in the past (by 1.35 times at the median), which would put the gain at about +97 Elo. The next steps are to measure the true Elo of the mixture in 500 games against the "Strong full" networks, and to distil the mixture into a single network so that the gain does not cost 63 network readings per position.

## Improving gameplay: training on what regret measures

Per-move regret is a ranking of the candidates inside one decision, while our networks are trained to predict the result of each position separately. A training loss that rewards ordering the candidates of a decision correctly (a ranking loss) might produce networks that play better. This is also how we would distil the mixture above: by training a single network to match the mixture's ordering of candidates.

There is room for this. Two networks of different size trained on the same data choose the same candidate at only 64.5% of the decisions, and two seeds of the same size at 65.4%, so the choices a network makes are far from settled by its accuracy. The differences that decide a move are small, since the strongest networks lose only about 0.004 win probability per decision against the network reference.

Whether a different objective also makes accuracy metrics valid again, and whether it makes a stronger player, is open. Other directions towards a stronger player are:

<ul>
<li>writing expert human knowledge into the heuristic player</li>
<li>using a language model as a teacher and distilling it into a network</li>
<li>self-play with temporal-difference learning, where the network is updated towards its own later predictions</li>
<li>iterating policy, value and search, since a deeper search or a policy network uses the value network differently and may change which metric is valid</li>
<li>inferring the opponent's hand, instead of re-dealing it at random</li>
</ul>

---

[← Previous]({{ '/results/' | relative_url }}) | [Next →]({{ '/conclusion/' | relative_url }})
