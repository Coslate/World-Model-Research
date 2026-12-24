# Weekly Work Log

Action-Conditioned World Models for Interactive Driving

## Week 1 (December 18–24, 2026)

| Date (Pacific time) | Hours | Output |
|---|---:|---|
| [12/20/2026](logs/2026-12-20.md) | 6.0 | Parking Scenario Design<br>Transformer Notes — Residual Connections and RMSNorm |
| [12/21/2026](logs/2026-12-21.md) | 5.0 | Paper Survey — CoPark and Waymax |
| [12/22/2026](logs/2026-12-22.md) | 5.0 | Paper Survey — Simulator Timing |
| [12/23/2026](logs/2026-12-23.md) | 5.0 | Paper Survey — Driving Datasets |
| **Week 1 total through December 23** | **21.0** | |

### 12/20/2026 — 6.0 hrs

Designed a test to see whether an approaching driver slows down when a car starts to cross a parking aisle. Also studied how a Transformer carries information from one layer to the next.

### 12/21/2026 — 5.0 hrs

Reviewed how CoPark defines a successful parking maneuver. Compared the collision rates reported in Waymax and found that the same driving policy had more collisions when surrounding cars followed recorded paths.

### 12/22/2026 — 5.0 hrs

An AI-assisted review compared how CARLA and BehaviorBench described time in driving simulators. Neither paper showed how long a camera image took to reach the driver model. The stable-envs study also showed that matching simulated states could still produce different images.

### 12/23/2026 — 5.0 hrs

An AI-assisted review compared the time windows and camera views in WOMD, nuPlan, DLP and nuScenes. WOMD used one second of history to predict eight seconds ahead, while ParkPredict+ used eight seconds of past information to predict four seconds ahead. The review also found that a long recording did not guarantee that both vehicles stayed visible.
