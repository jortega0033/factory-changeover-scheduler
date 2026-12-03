# Factory Changeover Scheduler

Manufacturing changeover planning. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8824/ in Chrome.

    python -m factory_changeover_scheduler serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build a local production scheduler from an exact sequencing engine and a separate proof checker up through locked orders, shared crew constraints and replanning. Implement search, bounds and verification in the project.

**Score.** Count wrong feasibility decisions, objective pairs or reported bounds against independent exhaustive schedules. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Find and verify an exact machine schedule. Match a separate exhaustive solver on 300 seeded small schedules and always report valid bounds when the production search stops early. | 79 | [#1](https://github.com/jortega0033/factory-changeover-scheduler/issues/1) |
| 2 | Fixed orders and repair. Sixty freeze-window fixtures preserve pinned slots and match expected feasibility. | 88 | [#9](https://github.com/jortega0033/factory-changeover-scheduler/issues/9) |
| 3 | Shared changeover crews. Eighty small cases have no shared crew overlaps and match exhaustive scores. | 88 | [#10](https://github.com/jortega0033/factory-changeover-scheduler/issues/10) |
| 4 | Multi-operation orders. Sixty staged jobs respect precedence and reproduce a reference makespan. | 98 | [#11](https://github.com/jortega0033/factory-changeover-scheduler/issues/11) |
| 5 | Shift calendars and staged replan. A hundred disruption replays preserve all committed work blocks. | 88 | [#12](https://github.com/jortega0033/factory-changeover-scheduler/issues/12) |
| 6 | Proof export and backtesting. One hundred exports independently verify their bounds, assignments and totals. | 85 | [#13](https://github.com/jortega0033/factory-changeover-scheduler/issues/13) |

Phase 1 is estimated at 79 engineer hours. The full program is estimated at 526 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/factory-changeover-scheduler/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
