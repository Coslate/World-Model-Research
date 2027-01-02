# Action-conditioned world models for interactive driving

How does a vehicle approaching from the right respond when the ego car waits at the edge of an aisle or advances toward a parking space? The proposed benchmark holds the initial state, actor histories, controller and seed fixed. Only the ego command changes. The first passing vehicle has cleared the aisle. The ego vehicle has yet to enter it.

The research sequence tests visual bottlenecks, joint dynamics, then planner robustness. The target horizon is 16 steps at 2 Hz after a two-second history. Factual logs, controlled simulation branches and independently executed closed-loop evaluations answer different questions.

## Research notes

- [December 20, 2026 · Parking scenario design and residual updates in a looped Transformer](logs/2026-12-20.md)

## Paper survey, December 21, 2026 – January 3, 2027

- [December 21, 2026 — Reading notes on CoPark and Waymax](logs/2026-12-21.md)
- [S01 — Parking success criteria and collision rates across traffic models](survey/S01.md)
- [December 22, 2026 — Reading notes on camera delivery and state agreement](logs/2026-12-22.md)
- [S02 — Simulator timing and reproducibility in CARLA, BehaviorBench and stable-envs](survey/S02.md)
- [December 23, 2026 — Reading notes on observation windows](logs/2026-12-23.md)
- [S03 — Time windows and annotation limits in WOMD, nuPlan, DLP and nuScenes](survey/S03.md)
- [December 24, 2026 — What a higher driving score tells us](logs/2026-12-24.md)
- [S04 — Forecasts, driving decisions and individual counterfactuals](survey/S04.md)
- [December 25, 2026 — Can a model locate a car but miss its brake lights?](logs/2026-12-25.md)
- [S05 — Local visual detail in DINOv2, SigLIP and InternVL](survey/S05.md)
- [December 26, 2026 — What query counts tell us](logs/2026-12-26.md)
- [S06 — Visual compression and structured inputs](survey/S06.md)
- [December 27, 2026 — What does the next step use?](logs/2026-12-27.md)
- [S07 — Joint prediction and feedback](survey/S07.md)
- [December 28, 2026 — Can a model locate an object yet miss its speed?](logs/2026-12-28.md)
- [S08 — Representation collapse and local cues](survey/S08.md)
- [December 29, 2026 — Why can a winning path look worse on a second look?](logs/2026-12-29.md)
- [S09 — Candidate ranking and model bias](survey/S09.md)
- [December 30, 2026 — What can break a reward tie?](logs/2026-12-30.md)
- [S10 — Online reinforcement learning and exploration](survey/S10.md)
- [December 31, 2026 — Does using fewer environment steps save training time?](logs/2026-12-31.md)
- [S11 — Real interactions and imagined rollouts](survey/S11.md)
- [January 1, 2027 — Was the goal wrong, or did the controller miss it?](logs/2027-01-01.md)
- [S12 — Long horizons and hierarchical planning](survey/S12.md)

These notes summarize the papers’ methods and findings. The numerical comparisons use the authors’ published results.
