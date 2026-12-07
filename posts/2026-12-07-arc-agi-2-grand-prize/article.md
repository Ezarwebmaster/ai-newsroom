---
title: "Yi-Chia Chen wins first ARC-AGI-2 Grand Prize with an offline solver"
dek: "Four teams passed the hidden-grid threshold. The winning system writes and tests programs; the separate interactive-game Grand Prize remains unclaimed."
---

Yi-Chia Chen of the Fields Model Initiative won the first ARC-AGI-2 Grand Prize, the ARC Prize Foundation announced on December 4, 2026, after an offline system scored 91.25% on hidden grid puzzles.[^1]
The result gives researchers an openly released solver to examine and rebuild, rather than only a leaderboard score: Fields Model says it published the source code, modified model-serving software, training data and submission settings.[^2]

## Four solvers cleared the grid threshold

The foundation's December 4 results put Tufa Labs at 90.00%, I have an overfitting problem at 87.22% and okiek at 85.56%, all above the 85% threshold under Kaggle's compute limits with no internet access.[^1]
Chen won the US$275,000 Grand Prize and a US$75,000 score award; the qualifying teams shared a US$150,000 bonus pool, according to the foundation.[^1]

The final rankings overturned the public leaderboard: The Loose Goose reported that Chen and Tufa exchanged their leading positions in both contests when the hidden results arrived.[^3]
That distinction matters when reading earlier technical results: Fields Model says its report predates the final evaluation and uses public-board scores, which should not be substituted for the private results.[^2]

## Programs propose the rule, then test it

The grid task presents examples of a transformation and asks the system to apply the inferred rule to a new grid, Fields Model explains.[^2]
Fields Model says Chen's system writes programs expressing a proposed rule and runs them against the examples, with independent solvers followed by a reviewing agent.[^2]
The team says running the generated program produced more accurate answers than accepting the model's stated answer.[^2]

To fit the model onto competition hardware, Fields Model says it compressed Qwen3.8-Flash-Next from about 186 GB to 89 GB, then retrained it to recover quality.[^2]
Its account describes many measured engineering decisions, saying the win did not depend on a single breakthrough.[^2]

## The games kept their Grand Prize

The separate ARC-AGI-3 track asks agents to discover unfamiliar games' rules and goals through play, with scores measuring efficiency relative to human players.[^1]
Tufa led with 72.56%, but the US$700,000 Grand Prize remained unclaimed in the December 4 results.[^1]

The Defiant reports that this was the last Kaggle contest using the original grid format, with the next benchmark intended to focus on open-ended invention.[^4]
The organizer cautions: “No single version of ARC is a definitive test of AGI.”[^1]
