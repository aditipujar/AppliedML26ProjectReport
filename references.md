---
layout: default
title: "References & Links"
nav_order: 8
---

# References & Links

## References

<!-- TODO: write this section -->

## Project Repository

[https://github.com/bingyang1132/APPML-project-2026](https://github.com/bingyang1132/APPML-project-2026)

All code is available at https://github.com/bingyang1132/APPML-project-2026 (currently private; we can grant access to the professor and TA or make the repository public). The game engine is included as a submodule: ts-env (MIT license), a Twilight Struggle rules engine that Bingyang Liu started before this course and extended during the project, including rule fixes and a 10.9× speed-up.

## Reused Code & External Resources

Everything under pipeline/ was developed for this project, including the heuristic and value-network players, data generation, training of the 50 networks, the 67,500-game tournament and Elo fitting, the cheap metrics, and the analysis scripts. No external game engine, pretrained model, or dataset was reused. Third-party dependencies are limited to standard libraries such as PyTorch, NumPy, and SciPy. The statistical methods used include the Bradley–Terry model for Elo ratings (Bradley & Terry, 1952) and bootstrapping for confidence intervals (Efron & Tibshirani, 1993).

## Use of LLM Tools
 Most of the repository code was written with an LLM coding assistant (Claude Code) under human direction and review. The team's research contributions include formulating the research question, designing the experiments, establishing the evaluation criteria and pre-registered analysis rules, resolving ambiguous game rules, validating the results against actual played games, and interpreting the findings. The team also prepared the presentation slides and figures.
---

[← Previous]({{ '/conclusion/' | relative_url }})
