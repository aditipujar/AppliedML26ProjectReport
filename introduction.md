---
layout: default
title: "Introduction & Background"
nav_order: 2
---

# Introduction & Background

<figure style="margin:1.5rem 0; text-align:center;">
  <img src="{{ '/assets/img/twilight-struggle-board.png' | relative_url }}" alt="Twilight Struggle game board" style="max-width:80%; height:auto;">
  <figcaption style="font-style:italic; margin-top:0.5rem;">The Twilight Struggle game board (image: GMT Games)</figcaption>
</figure>

In this project we aim to understand if we can use easy to obtain metrics to understand a
model's true performance. Our models used in this project are designed to play the game
Twilight Struggle. The game Twilight Struggle is a 2-player strategy board game that simulates
the cold war environment. In the game each player holds a hidden hand of cards, dice decide
many actions and a full game lasts ten turns. However, as we will discuss more later, games can
end though various ways such as obtaining 20 victory points or immediate loss conditions such
as not playing a scoring card during your turn or triggering DEFCON 1. Throughout the game
players are faced with choices ranging from 5 to 200 legal options, in a typical game a player
can expect to have around 360 of these choices. To simulate the player for the game we
created a value-network based predictor. Using game positions encoded as 3,081 input features
we were able to train a classifier using the final game outcomes as labels. To turn the classifier
into a player we allow the model at every choice in the game to simulate every possible move
and classify the conditional probability of a win given the board after the move. Then model then
choose the move with the highest value of conditional probability or p.

The standard way to test the performance of these models is to run game simulations
against other models and track its win percentage. However this takes not only time but also
lots of computing. In our setup 2,000 games can cost nearly 31 CPU core-hours between two
networks. This struggle is common to reinforcement learning in general. Comparing models in a
real environment can be costly and impractical, motivating methods that rank or select policies
using only logged data (Irpan et al. and Paine et al.). However using these quicker ways to show
performance do come with an accuracy risk as Lambert et al. highlights, the likelihood of a
model’s one step predictions is not always correlated with its control performance. The work
done here inspired our project as previous work on modeling Twilght Struggle has focused on
the creation of models and their performance. Instead we decided to look at how we could
reduce the time required to evaluate the performance of a model. Using offline “cheap metrics",
that are far faster and easier to compute, we aim to see if we can learn key insights about the
models from these metrics.

<figure style="margin:1.5rem 0; text-align:center;">
  <img src="{{ '/assets/img/decision-pipeline.png' | relative_url }}" alt="Decision pipeline: position, candidate moves, outcomes, scores, choose" style="max-width:100%; height:auto;">
  <figcaption style="font-style:italic; margin-top:0.5rem;">General flow of value-network based predictor evaluating and choosing move with the highest p value</figcaption>
</figure>

---

[← Previous]({{ '/' | relative_url }}) | [Next →]({{ '/data/' | relative_url }})
