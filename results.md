---
layout: default
title: "Results"
nav_order: 6
---

# Results

The three key takeaways were that

<ol>
<li> <b>Accuracy metrics (log-loss and AUC) cannot reliably pick the strongest network.</b> Between data recipes their verdict flips depending on which held-out set they are computed on, and between the five networks of a single recipe they carry no signal at all.</li>
<li> <b>Per-move regret, a metric based on the decisions a network makes, can.</b> It ranks recipes almost perfectly and gives a weak but real signal within a recipe, but when it is measured against a reference made of other networks it judges networks of different sizes backwards.</li>
<li> <b>Measuring per-move regret against a played-out judge fixes that.</b> It does as well as the network reference on networks of the same size and also gets the direction right for networks of other sizes and training lengths, at a one-time cost of about 253 CPU core-hours.</li>
</ol>

## Detailed Findings & Evaluation

**The strength scale.** Before looking at any metric, we need the "true" strength of each network. The 67,500 game tournament gave us the following Elo ratings, with the strong heuristic player fixed at 0. The five seeds of a recipe differ from each other by 16 to 51 Elo (standard deviation), so even networks trained in exactly the same way are not equally strong.

| Data recipe | Elo [95% interval] |
|---|---|
| Strong full + strong 579k | 658 [623, 695] |
| Strong full | 632 [602, 666] |
| Strong full + self-play 579k | 614 [580, 650] |
| Strong 579k | 580 [540, 623] |
| Self-play light 579k | 508 [470, 549] |
| Self-play full 579k | 503 [468, 543] |
| Weak full | 444 [405, 491] |
| Weak 579k | 352 [301, 406] |

**Classification based metrics.** Between recipes, the same metric can look almost perfect or almost completely reversed. Log-loss on the strong heuristic player's games has a Spearman correlation of +0.98 with Elo, but on the weak heuristic player's games it is −0.95. This makes sense in hindsight, as the networks trained on the weak player's games are best at predicting its games, yet they play the worst. If we weight all four held-out sets equally, the correlation drops to +0.33 with an interval that contains 0. Within a recipe the metrics are blind: log-loss correlates at +0.11 and AUC at +0.20, both with intervals containing 0, and log-loss orders pairs of same-recipe networks correctly only 53% of the time, which is basically a coin flip. As an example, the five "Strong full" networks all have an AUC between 0.9040 and 0.9045, yet their Elo ranges from 615 to 659.

**Decision ranking based metrics.** Per-move regret against the network reference reaches +0.95 between recipes, which is about as good as the best held-out metric but without having to choose a held-out set. Within recipes it is the only metric with a usable signal, at +0.57 [+0.12, +0.82], and it orders 64% of same-recipe pairs correctly. On the 30 networks outside the two weak heuristic recipes it beat four-set log-loss by +0.96 [+0.47, +1.28] and four-set AUC by +0.26 [+0.06, +0.41] in correlation, which was the pre-registered test of whether it is "clearly better".

<figure style="margin:1.5rem 0; text-align:center;">
  <img src="{{ '/assets/img/fig1_between_recipes.png' | relative_url }}" alt="Three scatter plots of Elo against held-out log-loss on strong and weak heuristic games and per-move regret, between recipes" style="max-width:100%; height:auto;">
  <figcaption style="font-style:italic; margin-top:0.5rem;">Figure 1: Between recipes, held-out log-loss ranks the recipes correctly or backwards depending on whose games it is computed on, while per-move regret ranks them correctly. Small marks are the 40 standard-size networks and large marks are recipe means.</figcaption>
</figure>

<figure style="margin:1.5rem 0; text-align:center;">
  <img src="{{ '/assets/img/fig2_within_recipes.png' | relative_url }}" alt="Scatter plots of metric against Elo within recipes for log-loss and per-move regret" style="max-width:100%; height:auto;">
  <figcaption style="font-style:italic; margin-top:0.5rem;">Figure 2: Among the five networks of one recipe, held-out log-loss shows no relationship with Elo, while per-move regret follows playing strength. Each point is one network after subtracting its recipe's mean.</figcaption>
</figure>

**Changing the network size.** We then tested whether each metric could predict the strength of networks that differ in size instead of data. The predictions were written down before any of those games were analysed. All three smaller networks (128×2, 64×2 and 32×2) turned out to be stronger than the standard size, by about 37 Elo on average. Per-move regret against the network reference predicted all three to be weaker, while log-loss got the direction right but only predicted about a third of the gap. Neither metric could be trusted on the larger residual network, whose measured difference was not clearly different from 0.

<figure style="margin:1.5rem 0; text-align:center;">
  <img src="{{ '/assets/img/fig3_network_size.png' | relative_url }}" alt="Predicted and measured Elo differences for networks of other sizes relative to the standard size" style="max-width:100%; height:auto;">
  <figcaption style="font-style:italic; margin-top:0.5rem;">Figure 3: Elo difference of networks of other sizes to the standard-size networks, measured in games against the predictions of held-out log-loss and per-move regret (network reference). Both metrics underestimate the smaller networks, and regret gets the direction wrong.</figcaption>
</figure>

**The played-out judge.** Replacing the network reference with the played-out judge gave +0.98 [+0.81, +0.98] between recipes and +0.58 [+0.03, +0.74] within recipes, level with the network reference. For the other sizes it predicted the right direction for all three smaller networks, where the network reference got two wrong and could not decide the third. However, it overestimates the gaps, predicting +58 Elo for the 128×2 against a measured +24.

**Why the smaller networks were stronger.** The standard network's held-out log-loss starts rising again in its third epoch, meaning it is over-trained. When we trained the standard network for just 1 epoch it became about 40 Elo stronger than the 128×2 trained for 3 epochs, and training the 128×2 for 6 epochs instead of 3 cost it 33 Elo. So the earlier "smaller is better" result was really "less over-trained is better", and the played-out judge correctly followed this too.

## Comparison of Approaches

The table below summarises where each metric can and cannot be trusted. Which one to use depends on the choice being made.

| Choosing between | Classification metrics (held-out) | Per-move regret, network reference | Per-move regret, played-out judge |
|---|---|---|---|
| Data recipes of one network size | Only with the right held-out set (here the strong heuristic player's games), which we only knew by playing | Yes | Yes |
| Networks of the same recipe | No | Weakly | Weakly |
| Networks of different size or training length | Right direction, but underestimates the gap | Wrong for the narrower networks | Right direction, but overestimates the gap |

In terms of cost, the classification metrics are the cheapest, at about a GPU-second per network. Per-move regret costs about a CPU core-minute per network after a one-time setup of around 10 core-hours, and the played-out judge adds a further 253 core-hours once, which is about eight 2,000 game comparisons. In other words the judge pays for itself if you need to compare more than around eight networks. Anything outside the ranges in the table, such as picking between the five seeds of one recipe, still has to be settled by playing games.

There are also some limits to keep in mind. The 64×2, 32×2 and 6-epoch 128×2 results are single networks, so their intervals only include the luck of the games. The judge's within-recipe interval only just clears 0, and it already contains 0 if we halve the number of playouts. The judge also relies on the strong heuristic player finishing every playout, so it could inherit that player's mistakes. Finally, everything was measured in one game, with fully connected networks and a one-move look-ahead.

### Key Insights

Both types of offline metrics fail in some scenario because each measures a quantity that is correlated with, but is not, the actual playing strength.

<ul>
<li> <b>Classification based metrics measure the wrong kind of accuracy.</b> They quantify how well a network tells apart winning positions from losing ones, averaged over many positions from many games. During play, however, the choice is between candidates that lead to nearly the same position, so the differences that decide a move are tiny: the strongest networks lose only about 0.004 win probability per decision against the network reference, and the two best candidates differ by about 0.016 in the played-out judge. A network can be accurate on average and still order such near-ties badly, and which positions the held-out set contains decides which errors are counted at all.
<figure style="margin:1.5rem 0; text-align:center;">
  <img src="{{ '/assets/img/insight-classification-fails.png' | relative_url }}" alt="Five runs of one recipe share an AUC of 0.9040 to 0.9045 but span 615 to 659 Elo, and log-loss correlates with Elo at +0.98 on strong heuristic games and -0.95 on weak heuristic games" style="max-width:100%; height:auto;">
  <figcaption style="font-style:italic; margin-top:0.5rem;">Classification based metrics fail: five networks of one recipe have almost the same AUC but differ by 44 Elo, and the correlation of log-loss with Elo between recipes flips sign depending on whose games the held-out set comes from</figcaption>
</figure>
</li>
<li> <b>Per-move regret against the network reference measures agreement with other networks.</b> It scores a network by how often it chooses what the 15 reference networks would choose, and all 15 are standard 512×2 networks. This leans against narrower networks that learn nearly the same function but choose differently at some decisions. On the decisions where the 128×2 and the "Strong full" networks disagree, the network reference prefers the 128×2 choice only 38% of the time, while the played-out judge prefers it 52% of the time.
<figure style="margin:1.5rem 0; text-align:center;">
  <img src="{{ '/assets/img/insight-reference-fails.png' | relative_url }}" alt="Elo gain of the 128x2, 64x2 and 32x2 networks over the standard 512x2, predicted by the network reference as slightly negative and measured as positive" style="max-width:100%; height:auto;">
  <figcaption style="font-style:italic; margin-top:0.5rem;">Per-move regret against the network reference fails across sizes: it predicts all three smaller networks to be no stronger than the standard size, while they measured clearly stronger</figcaption>
</figure>
</li>
<li> <b>Per-move regret against the played-out judge is the only metric that ordered networks correctly across recipes and sizes.</b> It is as weak as the network reference among the seeds of one recipe, and it overestimates the gaps between sizes. The judge is also not the ground truth, since the strong heuristic player finishes every playout and it could inherit that player's mistakes. It is also not free to build, as it costs about 253 core-hours once, but after that every network is scored in under a minute, far cheaper than playing games.
<figure style="margin:1.5rem 0; text-align:center;">
  <img src="{{ '/assets/img/insight-judge-works.png' | relative_url }}" alt="Elo gain of the 128x2, 64x2 and 32x2 networks over the standard 512x2, predicted by the network reference and by the played-out judge, against the measured values" style="max-width:100%; height:auto;">
  <figcaption style="font-style:italic; margin-top:0.5rem;">Per-move regret against the played-out judge gets the direction right for all three smaller networks, although it overestimates the size of the gap</figcaption>
</figure>
</li>
</ul>

---

[← Previous]({{ '/modeling/' | relative_url }}) | [Next →]({{ '/conclusion/' | relative_url }})
