---
layout: default
title: "Conclusion"
nav_order: 8
---

# Conclusion

This experiment tested whether cheap offline evaluation metrics could predict the playing
strength of value network agents. We ran a range of conventional classification and decision-based
metrics across 50 neural nets (different training recipes, architectures, and random seeds). We
compared them against the Elo ratings from a 67,500-game tournament.

The results show that strong predictive performance doesn't necessarily translate to strong
gameplay. Standard classification metrics did a very good job of separating the training recipes
under the correct evaluation regime. Still, their predictive power collapsed when you looked at
individual networks within the same recipe. The correlation between log-loss and playing strength
went from +0.98 to -0.95 when you changed the evaluation set from strong to weak heuristic games,
which is a very striking demonstration of the importance of using the right evaluation distribution.
The decision-based metrics performed better at predicting within individual training recipes, but
were still pretty poor and didn't generalize across different network architectures. A key point from
the work is the distinction between predicting a game outcome and selecting the best action.
Standard classification metrics measure accuracy at the individual game-position level. A game-
playing agent, however, must distinguish among candidate actions that may all lead to very similar
positions. Reference-based decision metrics measure agreement with a reference rather than
providing an objective measure of decision quality. Neither standard classification accuracy nor
reference agreement measures playing strength well.

Further work should explore ranking-based loss functions that directly reward correct
candidate-move ordering, other approaches to candidate-move evaluation, and the impact of
network architecture and training time on playing strength. Optimizing the simulation engine
further (building on the existing 10.9x speedup) would also reduce the computational burden of
evaluations. Additional work across various games and decision types is needed to establish the
generalizability of these results.

Ultimately this project shows the value of matching your ML evaluation metrics to the
actual downstream use case. Cheap offline metrics can be very useful in the model selection
process, but you absolutely have to establish their reliability in the actual use case.
## Summary

<!-- TODO: write this section -->

## Lessons Learned

<!-- TODO: write this section -->

## Future Work

<!-- TODO: write this section -->

---

[← Previous]({{ '/continuation-and-future-directions/' | relative_url }}) | [Next →]({{ '/references/' | relative_url }})
