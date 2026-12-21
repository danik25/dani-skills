---
name: plan-flow
description: Ends every plan with a Mermaid flow diagram of its steps and a one-line TL;DR summary. Use this whenever you produce a plan — in plan mode, when the user asks for a "plan", "approach", "steps", "how would you do X", or before any multi-file change — even if they don't ask for a diagram. Applies to every draft and revision of a plan, not just the final approved one. Also pairs each step with the tests it needs.
---

# Plan Flow

A list of steps hides sequencing, branches and dependencies. A small diagram makes the shape of the plan visible at a glance, and a short closing line tells the user exactly what they're approving.

## Tests belong to each step

Any step that adds or changes behaviour lists the tests that go with it: the normal case plus the edge cases it touches (for example zero or negative quantity, last seat, duplicate booking). Put them in that step, not in one "write tests" step at the end. A stage is only reviewable and safe to commit when its tests pass, and tests written long afterwards tend to miss the edge cases that were obvious while writing the code.

Skip tests for steps that don't change behaviour (renames, config, docs), and say so in a few words ("no tests: rename only") so the gap is clearly deliberate.

In the Flow diagram, add "+ tests" to the label of a step that has tests: `B[Booking logic + tests]`.

## How to end every plan

After the plan body, append these two sections in this order:

### Flow
- A ```mermaid block using `flowchart TD` (or `LR` if the plan is a short linear chain).
- One node per plan step, with the same names the plan uses, so the reader can match them up.
- Decision points as `{condition?}` diamonds with labelled edges (`-->|yes|`).
- Keep it to roughly 15 nodes or fewer. Merge trivial steps; the diagram shows the shape, not every detail.
- Keep node labels short and wrap any that contain parentheses, colons or quotes in double quotes (`A["Lock row (FOR UPDATE)"]`), because unquoted special characters break Mermaid parsing.

### TL;DR
- One line, 12 words or fewer: what the plan does and how it ends. No filler.

## Every version of the plan, not just the final one

Each time a plan is shown, add the Flow and TL;DR again: the first draft, every revision after feedback, every rewrite in plan mode, and the approved version. Redraw them from the current plan. Don't refer back to an older diagram and don't skip them because "nothing big changed". The user reviews each version on its own, and an out-of-date diagram is worse than none because it misleads.

## Example

```mermaid
flowchart TD
    A[Validate request] --> B[Lock event row]
    B --> C{Seats left?}
    C -->|yes| D[Create booking]
    D --> E[Commit]
    C -->|no| F[Reject 409]
```

**TL;DR:** Lock the event row and book atomically; reject when sold out.
