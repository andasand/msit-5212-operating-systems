# Operating systems learning portfolio: capstone dossier

**Documentation baseline:** December 23, 2026. **Status:** proposed capstone-style framework for review; not a university-approved submission or a runtime validation.

Current: coursework organization and notes; no system implementation asserted.

## Contents

1. [Proposal and problem statement](#proposal-and-problem-statement)
2. [Research and precedent](#research-and-precedent)
3. [Requirements and acceptance criteria](#requirements-and-acceptance-criteria)
4. [Architecture and system design](#architecture-and-system-design)
5. [Ethics, responsibility and sustainability](#ethics-responsibility-and-sustainability)
6. [Implementation and milestones](#implementation-and-milestones)
7. [Evaluation and evidence](#evaluation-and-evidence)
8. [Reflection and demonstration](#reflection-and-demonstration)

## Proposal and problem statement

Current: coursework organization and notes; no system implementation asserted.

**Research question:** How can process, scheduling, memory and resource abstractions be explored without modifying a real host?

**Objective:** Use bounded fictional simulations to connect OS concepts to measurable trade-offs.

**Scope:** Document and evaluate existing artifacts or explicitly planned work. New functionality, deployments and academic submissions require a separate decision.

## Research and precedent

Use the repository artifacts below as primary project evidence. Distinguish design/learning notes from implemented code and test results. For the next research iteration, record author or organization, publication date, source, relevance, limitations and access date for each external source. Do not treat planned criteria or illustrative examples as measured evidence.

- [README.md](../../README.md)

## Requirements and acceptance criteria

- **CAP-01:** Define workload assumptions.
- **CAP-02:** Compare deterministic outputs.
- **CAP-03:** Explain limitations of simulations.

These CAP labels are documentation-review criteria only, not replacements for existing requirement IDs. Keep a trace from each criterion to an artifact, test, or documented gap.

## Architecture and system design

The following is a conceptual evidence map for the project, not a claim of deployment. Components and transitions must be confirmed against the existing artifacts or marked as planned/historical.

```mermaid
flowchart TD
    N0["Synthetic jobs"] --> N1["Scheduler simulation"]
    N1["Scheduler simulation"] --> N2["Execution timeline"]
    N2["Execution timeline"] --> N3["Waiting and throughput metrics"]
    N3["Waiting and throughput metrics"]
```

**Design decision:** prefer explicit boundaries and traceable inputs/outputs over introducing unnecessary new components; review alternatives against the research question, requirements, effort and risk.

## Ethics, responsibility and sustainability

Use isolated simulations, no real process termination, privilege changes or sensitive logs; preserve assessed coursework.

Sustainability includes environmental impact (bounded resource use), social impact (equitable access, privacy and harm reduction), and institutional durability (maintainable code, traceable decisions and honest evidence). Review these dimensions alongside each requirement and keep a decision record when they conflict.

## Implementation and milestones

1. Create a fictional queue.
2. Calculate expected waiting time by hand.
3. Simulate FIFO.
4. Compare alternative using the same workload.

**Illustrative code example** — original teaching snippet, not a claim that the repository uses this exact code. It has not been executed for this documentation change.

```python
def fifo_wait_times(durations):
    elapsed, waits = 0, []
    for duration in durations:
        waits.append(elapsed)
        elapsed += duration
    return waits

assert fifo_wait_times([3, 2, 1]) == [0, 3, 5]
```

Use small reviewable changes with explicit tests; preserve the current implementation and applicable milestone and deployment restrictions.

## Evaluation and evidence

**Proposed acceptance targets / checks** (not test results): Match hand-computed schedule; report wait and completion times; disclose workload size and assumptions.

| Evidence to record | Current dossier status |
| --- | --- |
| Existing source baseline | Linked in research section |
| Test run, command, environment and commit | Not executed in this documentation pass |
| Measured results and exceptions | Pending an approved evaluation |
| Independent walkthrough and limitations | Pending review |

Record expected versus observed outcomes, test fixtures, date, and unresolved issues. Do not promote an unverified target to a verified result.

## Reflection and demonstration

Explain scheduling trade-offs using one fictional workload; do not generalize simulation to host performance.

After evaluation, record: what worked; what did not; which design choice changed and why; how ethical and sustainability constraints affected the result; what evidence supports the conclusion; and the next decision. A capstone is complete only when its claims and limitations can be independently explained.
