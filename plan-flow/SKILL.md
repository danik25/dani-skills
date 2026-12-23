---
name: plan-flow
description: Opens every plan with the open questions and ambiguities in the requirements, each with a recommended answer for the user to decide, and ends it with a Mermaid flow diagram of its steps and a one-line TL;DR summary. Use this whenever you produce a plan — in plan mode, when the user asks for a "plan", "approach", "steps", "how would you do X", or before any multi-file change — even if they don't ask for a diagram. Applies to every draft and revision of a plan, not just the final approved one. Also pairs each step with the tests it needs, and when carrying out a plan, ends every completed step with a short summary of what changed.
---

# Plan Flow

A list of steps hides sequencing, branches and dependencies. A small diagram makes the shape of the plan visible at a glance, and a short closing line tells the user exactly what they're approving.

## Open questions come first

Start every plan by listing each question or ambiguity in the requirements: anything unstated, vague, contradictory, or open to more than one reading (for example, what happens on a duplicate request, whether a limit is per user or global, which error to return). Give your recommended answer for each, with a short reason, so the user can reply quickly.

```markdown
### Open questions
1. <question>? **Recommend:** <answer>, because <reason>.
2. ...
```

These are the user's decisions, not yours. Your recommendation is only a suggestion, so don't treat it as decided:

- Write the plan so each step that depends on an open question names it ("depends on Q2"), and say what would change under a different answer if it matters.
- Don't start implementing a step that depends on an unanswered question. Wait for the user's answer.
- When the user answers, use their answer even if it differs from your recommendation, and update the plan to match.

In each new version of the plan, list only the questions still open, and show the answered ones as one line each under **Decided**. If there are none, write "No open questions" so it's clear you checked.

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

## After each step: what changed

When carrying out a plan, finish every step with a short summary before starting the next one, or before stopping for review. The user approves the work step by step, and a diff shows lines, not intent. The summary tells them what to look at and shows anything that went differently from the plan.

```markdown
**Step 2 done: <step name from the plan>**
- `path/file.ext`: <what changed, one line>
- `path/test_file.ext`: <tests added or changed>
- **Tests:** <the actual result, such as "12 passed" or "1 failed: test_last_seat">
- **Differs from plan:** <what changed and why; leave out if nothing did>
```

One line per file, and only files this step touched. Report the real test result, including failures and tests you couldn't run. If nothing changed in the end, such as an investigation that found no bug, say so in one line.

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
