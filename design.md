# Recipe: a front page designed toward a 9/10 bar

**Outcome.** Two or three finished, distinct designs (the finalists) of a front page, for example:
- a collection hub;
- a personal homepage;
- a landing page.

Each is free of A and B defects, scored by a blind panel against the current page, and presented to the owner, who
picks one.

**Inputs.**
- The page and its data source, often a file other people edit, whose schema must not change.
- The readers.
- The owner's verdicts on past designs, verbatim. With no verdicts yet, or several owners, show four diverse
  directions first and collect each owner's words before converging.
- Hard constraints, for example:
  - a shared origin, so storage keys get a prefix;
  - no external requests;
  - a weight budget;
  - fonts licensed and free of personal names.

## Phases

### 0. Ground truth
- Confirm WHICH page the owner means; in the source case this was misread twice.
- Pull the live page fresh. It becomes the control.
- Keep every design ever shown reachable in a previews area, and never delete the owner's previews.

### 1. Brief (templates/design-brief.txt)
- **Quote the owner's taste verbatim.** Never restate it as rules: "no textures, one accent, name 33–48 px" was
  derived from comments the owner never made in that form, and the resulting restrained designs were rejected as
  "boring, no individuality, no colour".
- **The real requirement is usually this.** A strong idea, colour, individuality and visible craft, and serious.
  Boring is as much a failure as loud, gimmicky, cluttered or soft.
- **Name what won before and WHY**, as mechanisms, for example:
  - "one bold idea carried by type and colour";
  - "a per-item visual that rewards attention and works by touch".
- **Principles the panel enforces, given from the start:**
  - Content first. On a laptop the identity, a one-line purpose and the first real items are visible; on a phone the
    first item starts within one short scroll.
  - One hook for the page's primary action that rewards attention and works without hover. That action is "explore"
    for a hub and "get started" for a landing page.
  - Plain words.
  - A visible Auto/Light/Dark control, applied before first paint and remembered, with both themes designed.
  - Hygiene:
    - fonts self-hosted and subset, name tables cut to the essential IDs;
    - 44 px touch targets;
    - AA contrast in both themes;
    - reduced motion and forced colours;
    - no horizontal scroll from 320 to 1920 px;
    - a weight budget.
  - The data file and its schema unchanged; behaviour checked with 1 item, a typical count, 4× the typical count,
    long titles and missing fields.
- **Contract.** Each designer works in its own copy, never commits or deploys, and self-reviews its screenshots "as
  the most sceptical reader" before reporting.

### 2. Diverge (4 designers in parallel)
- **One strong idea each.** Take the idea from the subject's world, not from decoration.
- **One slot is "your own concept".** That designer writes three concepts, excludes every earlier one by name, picks
  one and says why.
- **If the owner already likes a direction,** one designer pushes it "to 9 without losing what the owner likes".
- **Show a stage-1 shell before full builds** when the direction is uncertain.

### 3. Panel round 1 (blind, with the control; review-panel.md)
- Run 4 fixed personas and 1–2 auditors.
- Give the owner the table and screenshots. Their reaction prunes the set: "drop X, Y is my favourite".

### 4. Converge (2–3 rounds)
- **Distil the round's lessons into the next brief for every designer**, for example:
  - first-screen content;
  - feedback after filtering on phones;
  - plain labels;
  - hygiene items that cost points.
- **Each designer's iteration list holds two things:**
  - its auditor's A and B items, exactly as written;
  - the frictions that two or more readers named.

  Leave single-reader taste alone.
- **Re-run the blind panel** with new codes and the same personas. Keep an unchanged anchor.
- The panel ranks; it does not decide.

### 5. Present and ship
- Present each finalist with:
  - three lines on its idea;
  - reader means and the auditor score;
  - its top three frictions;
  - phone and desktop screenshots in both themes.

  Then state your recommendation with its reason. Put it on one shareable page.
- **The owner picks.** Deploy only on the owner's explicit word for shared or live surfaces.
- **On deploy:**
  - Re-pull the live data file and ship it unchanged.
  - Diff what the deploy sends and deletes.
  - Verify that the live hash equals the local hash, and that the page renders with no console errors.
  - Say which post-review patches were added, since the panel did not see them.
  - Keep the previous version in previews.
  - Tell co-editors to pull before they push, because a stale copy reverts the design.

## Roster from the source case (the recommended shape)

| Round | Designers | Readers | Auditors |
|---|---|---|---|
| 1 | 4 | 4, not blind (one per design) | 4 |
| 2 | 4 (1 refined favourite, 3 new) | — | — |
| Blind 1–3 | iterations by the same 4 | 4 per round, fixed | 2 / 2 / 1 |

Results:
- The owner chose the panel's second, a bolder design.
- An earlier round with no blinding and no control lost to the incumbent page. Nothing in that protocol could have
  shown that, so do not run it that way.

## Failure modes seen
- **The panel's "I want to explore" axis rewards devices** (interactive charts, generated plates, diagrams). The owner
  called four such finalists "overloaded" and kept a calmer incumbent. Ask the owner early whether the page should
  carry a device at all. For a personal or institutional page, score "calm / nothing superfluous" instead of
  "explore".
- Taste turned into rules, and then into the auditor's rubric, so the audit enforced the misreading.
- An auditor scoring without a fixed formula, which inflated an unchanged page from 7 to 9.
- **`[hidden]` overridden by a `display` rule.** It happened three times in the source case: filters that hid nothing,
  and a cover that stayed after it opened. Every designer and builder reported it as working. Put
  `[hidden]{display:none!important}` in every base stylesheet, and verify behaviour by what renders.
- A designer inventing content, such as a research area or metadata, which needs the owner's sign-off. Make
  "anything invented" an auditor finding.
- A design built from an outdated copy of the content; for example, it named the wrong examples.
