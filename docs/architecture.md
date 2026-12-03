# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `factory_changeover_scheduler/server.py` | FC-01 | Loopback entry point and static resource allowlist. |
| `factory_changeover_scheduler/contracts.py` | FC-01 | Pin work orders and machine calendars. |
| `factory_changeover_scheduler/placement.py` | FC-02 | Build the placement and scoring kernel. |
| `factory_changeover_scheduler/search.py` | FC-03 | Build bounded exact search. |
| `factory_changeover_scheduler/oracle.py` | FC-04 | Compare with exhaustive schedules. |
| `factory_changeover_scheduler/browser.py` | FC-05 | Build the planning and proof view. |
| `factory_changeover_scheduler/verification.py` | FC-06 | Save and replay schedule evidence. |

contracts normalizes calendar inputs. placement evaluates an ordered list on one machine. search enumerates tails and calls placement for extension. The oracle enumerates a different representation and checks its own placements. The browser reads result status and the complete schedule from the server. verification owns CLI replay and the exported proof data.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
