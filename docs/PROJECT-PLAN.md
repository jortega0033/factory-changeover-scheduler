# Factory Changeover Scheduler

Phase 1 of [the program](https://github.com/jortega0033/factory-changeover-scheduler/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Compare how orders sequence | Compute setup and run windows around downtime | The two-order fixture shows a finish at minute 7 before downtime and minute 10 after |
| Know whether a result is optimal | Return an exact proof or an honest bound under the search cap | Exhaustive checks match 300 small cases and enclose the optimum in capped runs |
| Share and reopen a plan | Save the inputs, sequence, and proof status and export them | Browser, reopened run and verified download agree |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores versioned schedules and their input sets. Search runs write the chosen sequence, score and proof status.

Phase 1 caps the input at 12 orders and four machines over 480 whole minutes. It models one uninterrupted operation per order. A search cap can leave an optimality gap. Operators enter setup times and downtime. The app does not connect to machine controls.

### Core method

1. Assign each non-preemptive order to an eligible machine and list the order of work on that machine. Start each sequence from its initial family. Setup and processing occupy one contiguous block, which starts no earlier than the order release. Slide a block to the next available time after a downtime overlap. Reject completion after the order's latest time or the planning horizon.
2. Enumerate machine assignments and sequences by appending an unscheduled order to a machine tail. For a fixed sequence, choosing the earliest block never makes a due date or makespan worse because later orders can still start at the same times or earlier. Score a completed schedule by total positive lateness relative to soft due minutes, followed by makespan. Break objective ties with the ordered machine and order keys.
3. Use branch and bound with a lower bound made from tardiness already incurred plus each unscheduled order's earliest optimistic completion from its release and fastest eligible processing time. Use the maximum of those optimistic completions and the current makespan for the second score coordinate. Prune only strictly worse pairs. If the frontier empties, prove optimality or infeasibility. At the node cap report the incumbent and minimum bound across the remaining frontier and incumbent, or an unfinished result when no feasible schedule has been found.

### Data contracts

- Order has key, family, release minute, soft due minute, hard latest minute and eligible machine-duration pairs.
- Machine has initial family, nonoverlapping half-open downtime bands and an integer directed setup matrix that includes same-family transitions.
- Schedule has per-machine ordered blocks with setup start, process start and finish, a tardiness and makespan pair, visited nodes, bound and status.

### Local workflow and failure boundaries

Load the red and blue orders, add machine downtime, solve again and inspect what the score proves before saving and reopening the run. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. One machine starts red. Order R needs three red minutes and is due at minute 4. Order B needs two blue minutes and is due at 10. Red to blue setup costs two minutes, blue to red costs three and matching families cost zero. R then B finishes at 3 and 7 for score (0, 7). B then R finishes at 4 and 10 for score (6, 10). Both release at zero and have hard latest time 20.
2. Using the same orders, machine downtime [3, 6) moves the second setup to minute 6 and ends B at minute 10. The selected score is (0, 10). A separate inactive machine with an ineligible order yields a named validation error.
3. One machine, two jobs of three minutes, both hard latest minute 5, and zero setup can have no complete schedule. With a one-node cap a nonempty frontier reports unfinished rather than proof of infeasibility.

Match a separate exhaustive solver on 300 seeded small schedules and always report valid bounds when the production search stops early.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/factory-changeover-scheduler/issues/1) lists the finish line. Estimated effort is 79 engineer hours.

1. Match feasibility and both objective values on 300 seeded scenarios of up to six orders and three machines. The worked example gives the proven optimum (0, 7).
2. For every one of 60 capped seeded checks, the returned lower bound is at most the exhaustive optimum and any returned incumbent has a valid full sequence. A capped search with unexplored work cannot claim infeasibility.
3. With Chrome offline, change a downtime window, re-solve and reopen the saved sequence. The verified download agrees with the screen on setups, objective and proof status.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 FC-01 Pin work orders and machine calendars | The current scaffold | 12 |
| 2 | #3 FC-02 Build the placement and scoring kernel | #2 FC-01 | 13 |
| 3 | #4 FC-03 Build bounded exact search | #3 FC-02 | 15 |
| 4 | #5 FC-04 Compare with exhaustive schedules | #3 FC-02 | 14 |
| 5 | #6 FC-05 Build the planning and proof view | #4 FC-03 | 12 |
| 6 | #7 FC-06 Save and replay schedule evidence | #5 FC-04, #6 FC-05 | 13 |

FC-01 freezes machine and order inputs. FC-02 defines placement and scoring. FC-03 then builds the solver while FC-04 builds independent comparisons. FC-05 uses the solver result contract. FC-06 joins both lanes and connects the release workflow.
