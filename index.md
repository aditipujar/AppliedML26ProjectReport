---
layout: default
title: "Home"
nav_order: 1
---

# Same Offline Score, Different Real Strength: Can cheap metrics pick the strongest value network without playing?

## Team Members

<div style="background:#ffffff; border-radius:8px; padding:12px; text-align:center;">
  <img src="{{ '/assets/img/team.png' | relative_url }}" alt="Team members: Bingyang Liu, Nicholas Watanabe, Daniel DuBose, Aditi Pujar" style="max-width:100%; height:auto;">
  <div style="font-style:italic; margin-top:0.5rem; color:#1e293b;">Our team: Bingyang Liu, Nicholas Watanabe, Daniel DuBose and Aditi Pujar</div>
</div>

## Abstract

In order to evaluate the strength of value networks, simulating the models is typically the
most used strategy, which is slow and computationally expensive. In this project we tested
whether cheap offline metrics, which can be obtained without playing a game, can predict the
performance of a model playing the board game Twilight Struggle. We evaluated each model for
two different kinds of cheap metrics: classification based metrics (log-loss, AUC) and decision
based metrics (per-move regret, agreement with a reference). We trained 50 different value
networks using generated training data from baseline models for the game. We varied the
models by differing the training recipe, architecture, seed value, and compared their cheap
metrics against Elo ratings from a 67,500 game tournament between the models. We further
evaluated cheap metrics as a potential identifier of strength of the models. From our research
we were able to find that cheap metrics present some understanding for the model performance
however they do not generalize well over network sizes and varying seeds. To decrease the
compute time of evaluating a player it is also useful to explore reducing the time to simulate a
game.

## Sections

1. [Introduction & Background]({{ '/introduction/' | relative_url }})
2. [Data Collection & Description]({{ '/data/' | relative_url }})
3. [Data Pre-processing & Exploration]({{ '/preprocessing/' | relative_url }})
4. [Experimental Design]({{ '/modeling/' | relative_url }})
5. [Results]({{ '/results/' | relative_url }})
6. [Conclusion]({{ '/conclusion/' | relative_url }})
7. [References & Links]({{ '/references/' | relative_url }})

---

[Next →]({{ '/introduction/' | relative_url }})
