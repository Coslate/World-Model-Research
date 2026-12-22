# Action-conditioned world models for interactive driving

How does a vehicle approaching from the right respond when the ego car waits at the edge of an aisle or advances toward a parking space? The proposed benchmark holds the initial state, actor histories, controller and seed fixed. Only the ego command changes. The first passing vehicle has cleared the aisle. The ego vehicle has yet to enter it.

The research sequence tests visual bottlenecks, joint dynamics, then planner robustness. The target horizon is 16 steps at 2 Hz after a two-second history. Factual logs, controlled simulation branches and independently executed closed-loop evaluations answer different questions.

## Research notes

- [December 20, 2026 · Parking scenario design and residual updates in a looped Transformer](logs/2026-12-20.md)
- [December 21, 2026 · Traffic replay as a control for measuring braking](logs/2026-12-21.md)

## Literature review

- [S01 · CoPark parking criteria and Waymax collision rates](survey/S01.md)

The notes include AI-assisted summaries, published results, worked examples and proposed experiments. The paired parking trials have yet to be run.
