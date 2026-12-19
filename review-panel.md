# Review panel: auditors, virtual learners, blind readers

The panel is how an orchestrator learns what is wrong without waiting for a human. It finds defects well. It does not
predict the owner's taste: in the source case the panel's unanimous first choice was not the owner's pick. Use it to
remove defects and to narrow a choice; let the owner make the choice.

## Roles

| Role | Answers | Sees | Never sees |
|---|---|---|---|
| **Dimension auditor** | "What is wrong along dimension X?" | the artefact, the sources, the records | the builder's self-report |
| **Claim auditor** | "Is this specific claim true?" Tries to refute it | the claim, the evidence trail, named weakest link | the conclusion you hope for |
| **Virtual learner** | "Can a person like me use this?" | only the public artefact, as published | sources, answer keys, other reviews |
| **Blind reader** | "Which page works best for me?" | neutral-coded pages, a control among them | which page is whose, which is current |
| **Blind auditor** | same as a dimension auditor, over all coded pages | coded pages, the data they must show | the key |

## Rules that make reviews useful

1. **One dimension per auditor.** A generalist returns a thin list. Typical dimensions:
   - facts: every number and claim against its record;
   - tasks: every question answerable when asked, with one defensible answer;
   - scope: completeness, minimality, order;
   - models and simulators: break them on purpose;
   - language, one reviewer per locale, reading natively first;
   - design, UX and accessibility;
   - engineering: build reproducibility, links, leaks of private paths or names.
2. **A three-stage method in the prompt:** find, then try to refute your own finding, then report A/B/C with
   evidence and the exact fix. Add: "A short list means you skimmed; a long list of trivia means you did not
   prioritise."
3. **Name the weakest link.** Tell a claim auditor which link you trust least. Generic "check this" gives thin
   reports; a named soft spot gave every refutation in the source case.
4. **Personas differ on every axis that changes the experience:**
   - skill;
   - background;
   - goal;
   - device and width;
   - theme;
   - language;
   - input method (thumb, keyboard, screen reader);
   - a colour-vision deficiency.

   The source case used six:
   - an expert practitioner;
   - a weak student;
   - an instructor preparing a class;
   - a domain architect;
   - a phone-only skimmer;
   - a blind keyboard user.
5. **Learners stay in character:**
   - public artefact only;
   - predict before revealing;
   - do every exercise;
   - quote the exact element at each friction;
   - try a wrong answer first.
6. **Reports come back as the final message,** with files as .txt; some harnesses refuse agent-written .md.
7. **Convergence is a severity signal.** When independent auditors report the same defect, fix it first.
8. **After every fix pass, run a narrow re-audit of the diff only.** It is cheap and it catches regressions.
10. **Give the engineering auditor a copy to break.** It plants one defect per copy (a leak, a wrong number, a gate
    turned off) and reports which gates fire and what the output folder holds afterwards. This found the two gaps that
    eight other reviewers could not see.
9. **Check behaviour by what is rendered, never by a counter.**
   - Have reviewers judge a filter by the rows that disappear and the page height that shrinks, not by "3 of 54"
     or an attribute.
   - In the source case, both designers, two of four readers and one auditor of two reported a filter as working
     while every row stayed on screen; the auditor scored that page 10.
   - Write the check into every protocol.
11. **Change the viewpoints between rounds, not only the reviewers.** A round that repeats the previous roles finds
    what they find. In the source case each new role found a class four earlier rounds had missed:
    - an expert adopting the material found statements true only for older hardware or older tool versions;
    - a screen-reader persona heard a hidden answer in the numbers a chart exposes to assistive technology;
    - an instructor preparing a class found plans citing renumbered items and poll links that stop at covers;
    - for sibling courses, a cross-course auditor found false statements one course made about the other.

## The blind reader panel (for choosing between designs)

- **Pages.** Serve neutral-coded copies (`r/<code>/`). Use a fresh code set each round and rotate the order for each
  reviewer.
  - Keep the key file outside the served folder. Blindness by instruction is not blindness.
  - Strip anything that names the variant: banners, titles, `noindex` meta, class names where practical.
- **Control.** Always include a copy of the current page. It shows whether the panel discriminates. In the source
  case the control's reader means were 4–6.5 and its auditor scores 3–4, while the candidates' reader means were
  7–8.5.
- **Anchors.** Include an unchanged candidate from the previous round. Its drift shows your noise floor; ±0.5 is
  normal.
- **Fixed personas.** Use the same four in every round, each with a fixed device, width and theme. Change them and the
  rounds stop being comparable.
- **Reader scores** run 1–10 on three axes:
  - clarity;
  - aesthetics;
  - "I want to explore".

  Anchor the scale in the prompt: "9 = you would point colleagues to it as an example; 7 = good, not memorable;
  5 = works, forgettable". Ask for a final JSON block with the scores and a rank.
- **Auditor score.** Write the formula into the protocol: `score = 10 − 2·A − 0.5·B − 0.1·C`, capped at 6 if any A,
  rounded to 0.5.
  - Without it, auditors invent lenient formulas. In the source case an unchanged page rose from 7 to 9.
- **Readers.** Use 4 per round, 1–2 auditors, and 4–6 pages per reviewer. More pages degrade attention.

## Serving blind copies
1. Copy each candidate to `review/r/<code>/`. The shared assets its links need (PDFs, data) go into `review/`.
2. Strip variant names from the copies, and write the key to `review.key.json` beside the folder, never inside it.
3. Serve `review/` on a local port and give reviewers only that URL. Playwright with Chromium is enough for every
   check.
4. Auditors feed data fixtures (1 item, 40 items, long titles, missing fields) by intercepting the request for the
   data file.

## Budget
| Size | Course | Design |
|---|---|---|
| minimum | R0, then 3 auditors + 2 learners, one fix pass, one narrow re-audit | 3 designers; 1 blind round of 4 readers + 1 auditor; one iteration |
| source case | about 25 auditors, 8 learners, 17 builders/fixers over a week | 4 designers × 3 blind rounds of 4 readers + 1–2 auditors |

One review agent costs about as much as one builder. Run the reviewers of a round in parallel, and run the rounds in
series.

## Reading the results

- Decode with the key. Tabulate the means per page and per axis, the rank per reader, and the auditor score with its
  A/B/C counts.
- Compare across rounds only if the personas, protocol, formula and reviewer counts did not change. Report the
  anchor's drift beside every delta.
- Never report a score that was not measured. "8 → 9 after fixes" needs a re-score.
- **Readers and auditors catch different defects; keep both.**
  - Auditors' scripted scans found contrast, touch, zoom and font breaches.
  - Readers found what scans missed:
    - a year that wrapped as "202 / 6";
    - hidden link labels naming a different paper than the visible title;
    - a sticky bar covering a row of links;
    - a tap that opened the wrong link.
  - When one side reports a defect the other missed, verify it yourself; do not average it away.
- **Auditor scores saturate.** Once hygiene is met, every candidate scores 9.5–10. From then on the readers' scores
  and the owner separate them.
- Expect these levels:
  - reader means plateau around 8–8.5, with single 9s;
  - auditor scores reach 9–9.5 once A and B are gone;
  - "9 from everyone" is a direction, not a promise.

## Stop rules

- **Course or document:**
  - the narrow re-audit finds no A;
  - every B is fixed or listed for the owner;
  - the learners can finish every exercise.
- **Design:**
  - no A or B remains;
  - reader means moved less than the anchor's drift in the last round;
  - the panel's top two differ in kind, not in defects.

  Then present those top pages to the owner with the scores, the frictions and screenshots, and stop.
