# Recipe: an interactive course backed by recorded results

**Outcome.** A static course site that is interactive, honest and timed. It has:
- chapters with learning objectives and minutes;
- predict-first examples, illustrations and in-browser runnable models;
- exercises at chapter ends;
- labs with a level and a time;
- any number of languages.

Every number on every page comes from a recorded result, and the build refuses to publish a gap.

**Inputs.**
- The subject and its real material: programs, experiments, notebooks, datasets.
- The audience.
- The owner's constraints: deadline, what may be public, required acknowledgements, a host.
- Any institutional format rules, for example:
  - objectives on the front page;
  - a TOC with minutes;
  - a chapter of about 45 min plus 15 min of exercises;
  - labs marked by level or time;
  - a one-line specific title.

**Team.** The orchestrator (you) owns planning, every claim, the build gates, verification and publishing. Builders
and fixers own file sets. Reviewers are read-only. Briefs are in `templates/`; write one shared brief per round
(`course-brief.txt`) and give each agent its role section.

## Phases

### 0. Scope (orchestrator, with the owner)
- Restate the request in three lines. Ask about public/private boundaries; never guess them. Confirm which site or
  page is meant.
- Write a one-page plan: what, for whom, contents, deliverables, how AI is used. The owner signs it off. For every
  later edit the owner asks for, show "before/after".

### 1. Evidence base (orchestrator; 1 claim auditor)
- **Pick examples.** Each example shows one phenomenon. Pair each wrong or naive case with a contrasting correct one
  (a fixed program, an unbiased estimator, a well-formed query).
- **If results do not exist yet:**
  - pre-register what each run should show;
  - run a cheap prediction (an emulator, a small sample) before the expensive run;
  - run once, and record the raw outputs, hashes and environment.
- **If results already exist:**
  - re-run a sample in a pinned environment;
  - state the tolerance for stochastic outputs (seed, CI width) and check the recorded values fall inside it;
  - record any that do not, as findings.
- **Verify the artefact does what the source says.** Tools transform the thing under study: optimisers remove code,
  caches skip cells, defaults change sampling. Check the produced artefact, not only the source.
- **Give every checker a positive control,** a doctored input that must fail. A control that passes means the check
  is dead, and that is a test failure.
- **Claim auditor (R0).** Before the first expensive run or the first page, one claim auditor (`claim-audit.txt`)
  attacks the weakest link you name.

### 2. Generator and build gates (orchestrator or 1 builder, `builder.txt`)
- **Records.** A record is one result in a machine-readable file: a run log, a JSON of a notebook cell's output, a
  table row.
- **Pages.** Pages are templates with directives that insert a record's value, log excerpt or source excerpt.
- **The build fails on any of these:**
  - a missing record or an unresolved directive;
  - an excerpt marker that matches anything other than one line;
  - the languages' heading structure differing;
  - a missing translation key;
  - banned strings (local paths, user names, private names);
  - a model or emulator disagreeing with the records beyond the stated tolerance. Its mutants must make it fail.
- **Versions.** Keep each published version reachable at a URL when you replace it.

### 3. Structure (orchestrator)
- **Chapter order.** Organise chapters by the concepts practitioners use for the subject. Give each example ONE home
  that holds its whole story:
  - the naive behaviour;
  - the reader's prediction;
  - the recorded outcome;
  - the method's limit.
- **Numbering.** Number examples in teaching order. When an example reappears, link to where it was introduced.
- **Front page.**
  - Measurable objectives.
  - A TOC with minutes computed, never guessed: words ÷ reading speed, plus fixed minutes per element (quiz 1.5,
    source excerpt 1, interactive scene 3, prediction 5, graded task 5). Use 200 wpm for English prose and measure
    the speed for other languages and for code.
  - Links to the real tools for readers who want to go further.
- **Order of presentation, everywhere.** This binds every page, chapter, section, prediction and exercise, not
  only the first chapter.
  - A chapter starts gently: why it matters and one concrete example come before formalism, and its first screen
    (title, opening, goals, widget labels, everything down to the first prediction) carries few new terms.
  - Every term is defined before or where it is first used. A "chapter N shows this" pointer is fine only where the
    reader can skip it safely.
  - "What you need" lists everything the course relies on. Where a chapter breaks without some of it, add a short
    ramp of 150–250 words in that chapter.
  - Audit it with a novice who knows exactly what "What you need" says and reads in order. Keep a separate sequencing
    analyst who maps where each concept is defined against where it is first used.
- **Exercises and labs.** Exercises go at the end of the chapter that teaches them. Labs come last, each with a level
  and a time. Say so when a chapter is short; never pad it.
- **Title.** It names the method and covers the scope; never a generic field name.

### 4. Interactivity (builders, one per widget family)
- **Predict, then reveal.** Explain how the prediction works at the point of use. A prediction must be answerable by reasoning
  from what the course has taught so far, or from everyday intuition. If its deciding fact comes later, it is a guess,
  and a guess teaches frustration. Move the question below the teaching it needs, or move a definition above it.
  When you add text before a question, give premises, never the conclusion in other words. A question whose wording
  or answer changes gets a new storage key.
- **One illustration language everywhere.** It shows the state the subject is about (memory, a causal graph, a
  schedule), stepped, with a reset. Build ONE prototype, show it to the owner, then roll it out behind a gate against
  the records.
- **Runnable in the browser.**
  - First a spike with written go/no-go criteria:
    - it reproduces N recorded results exactly or within tolerance;
    - it loads in under X s on a phone;
    - its payload is under Y MB.
  - Then ship it behind a gate whose mutants must fire.
- **Progress and access.** Remember progress. Every widget state works by keyboard and on a phone.

### 5. Language (base language first; 1 terminology researcher, rewriters by page set)
- **Mirroring.** Write one base language and mirror the others in the same commit. The build checks the structure.
- **Voice.** Owners notice machine-sounding prose. Use:
  - a linter of AI tells with a self-test (see `voice-brief.txt` for the list; write the equivalents for each
    language);
  - a meaning gate: the multiset of numbers, code tokens, links and example numbers per page must not change
    unexplained.

  A rewrite that passes both can still make sentences false, so a claim auditor over the diff always follows.
- **Terminology.** Build a terminology table from the field's standard sources: taxonomies, tool output names,
  surveys (`terminology.txt`). Disambiguate overloaded terms at first use. Labels must explain themselves in context.
- **Comparisons.** Put comparisons with other systems or methods in one sourced section.
- **Minimality.** Cut padding and detail that serves no objective, question or exercise. Rewriters cut little; a fresh
  reader (`fresh-reader.txt`) finds the rest.

### 6. Review rounds (see review-panel.md)
Reviewers use a private staging URL of the local build. Learners see only that URL, never the sources.

| Round | Roster | When |
|---|---|---|
| R1 | 3 dimension auditors (facts, pedagogy, engineering) | first complete version |
| R1-verify | 1 claim auditor: "verify each fix, hunt regressions" | after R1 fixes |
| R2 | 1 native editor per language (`editor.txt`); 1 sibling-course comparison (`comparison.txt`); 2 learners | before the feature push |
| R3 | 5–7 dimension auditors + 4–6 persona learners in parallel | release candidate |
| Fix | 3–4 fixers (`fixer.txt`), each owning a file set, in separate worktrees; leftovers to a merge list | after R1/R2/R3 |
| Re | 1 claim auditor over the fix diff only | after each fix pass |
| Voice | terminology table → rewriters → fresh reader + meaning claim auditor → pass-2 fixer → narrow re-audit | after content is stable |

Dimensions for R3:
- facts;
- tasks and quizzes;
- scope and minimality;
- interactive models;
- one editor per language;
- design, UX and accessibility;
- engineering.

If the owner has real reader feedback, give it to a technical auditor "as a CLASS of defect to hunt everywhere".

**Scale to the deadline.** The minimum is R0, one R3 with 3 auditors (facts, tasks, design/accessibility) and 2
learners (a novice and a phone or keyboard user), one fix pass and one narrow re-audit. Add rounds as time allows. The
orchestrator verifies every A finding itself before acting on it.

### 7. Publish and verify (orchestrator)
- Scan for secrets and personal names before each push, gated on the scan's exit status.
- Byte-compare the live copy against the build, and run the widget tests on the live URLs in every language.
- Report "done" only when every planned item is literally done; list the deviations.

## Failure modes seen
- **Fixing the instance, not the class.** A "depends on conditions" list stayed incomplete across three passes.
- **A rewrite that passed the linter and the facts gate** still made two sentences false.
- **Checks that silently did nothing:**
  - a grader with dead controls;
  - a counter keyed to one instruction form;
  - a build piped into `tail`, which hid the failure. Never pipe a gate's output.
- **Partial propagation.** A renumbering updated one language's mirrors only. Add a gate: the same example references
  in every language. A chapter reorder later updated every page and passed a
  chapter-number gate that read page links, while a map drawn by a script still printed the old numbers, and an
  auditor's regex for "chapter N" missed the script's "ch. N". Have scripts compute chapter numbers from the chapter
  list (by slug) instead of typing them, and gate any typed number in scripts as well as in pages.
- **Gates that ran after the output was written.** The build wrote the site, then ran its checks. A failed check
  exited non-zero but left the defect on disk, ready to be published; one gate deleted the emulator before checking
  it. Build into a temporary folder and swap it in only after every gate passes. Prove it by planting a defect in a
  copy and checking the output folder, not just the exit code.
- **A widget checked through its twin.** The Python model was gated; the JavaScript engine readers actually used was
  not, so a broken bounds check shipped with a green build. Gate the code the reader runs.
- **Interactive gates that fail closed.** A cover that opens only after a value is written to browser storage traps
  every reader whose browser blocks storage. Keep a page-local fallback, and test with storage disabled.
- **A content gate that read the page sources** missed what readers saw: generated tables of contents, strings drawn
  by scripts, SVG text, glossary entries linked early, and headings or badges right under a prediction. Run content
  gates on the rendered page in reading order.
- **Answers that leak through what a hidden value implies.** After the stated answer was hidden, readers could still
  derive it: a neighbouring counter gave the hidden ratio, a chart's autoscaled axis gave the hidden total, a code tab
  numbered the kernels the question asked to count, and one click on a mode the chapter invites drew every chart in
  the answer's colours. Audit each question with one click on every control above it, and hide what lets the answer
  be computed, not only the answer.
- **A prose rewrite that kept every fact and still changed claims.** The meaning guard saw no lost number, yet about
  2 % of rewritten sentences drifted: "only", "may", "in practice" and "nothing else" dropped; "observed in this
  run" became "holds for this run"; "because" and "so" multiplied where the original only placed facts side by side.
  Follow every rewrite with a per-sentence meaning audit that lists hedges and connectives before and after.
- **A replaced question that kept its id.** Readers' answers are stored by question id, so returning readers saw
  new questions marked solved, or locked on an answer to the old one. Give a changed question a new storage key, or
  ship a one-time migration that clears exactly the changed ids, and test it by seeding old values.
- **A leak fix that hid the teaching.** A late question re-asked a count that an earlier chapter teaches, and the fix
  covered that chapter's own figures. Cover only what a reader meets before the teaching; after it, the question is a
  check of that chapter, and the explanation should say so.
- **Graders that pass skipped work.** Every assignment harness checked correctness once and then timed calls it never
  checked, so an empty kernel "passed" the speed target. Give a grader cheat variants as positive controls (skip the
  work after a few calls, redefine the check macros, call the library, special-case the timed size, run on a
  side stream); each must fail, the reference must pass, and the starter must fail. Record all of them.
- **Instructions written from documentation, not from a run.** A lab's "run your own program" steps, taken from
  the repositories at the pinned commits, could not run anything: the recorded runs had used a later kernel. Run the
  reader's steps once, end to end, and write down exactly what worked, including the flags nobody documents.
- **Evidence timed by two clocks.** A run on another host looked as if it began before its pre-registration was
  committed; the host's clock was two minutes behind. Measure the offset when the run happens and record it.
- **"As if published" is not "published".** When the owner wants material written as if a private repository were
  open, link it, but do not call it public; add one line for readers who cannot open it yet.
- **Timings that measured the harness.** A per-call benchmark of kernels launched from Python timed the host's issue
  rate, and a configuration search on those times reported one shape "2.4 times slower" at M = 1 than at M = 4 with
  identical configurations. Time kernels as GPU time (CUDA-graph replay or profiler durations) beside the per-call
  time, repeat them, and treat the first shape in a cold process (compiling, clocks still low) as confounded. Log the
  clocks.
- **A new check over all existing material broke the reader's extension path.** Running a new transform on every
  example made the course's own "add an operation" recipe crash for readers who had not reached the chapter that
  teaches the transform. When a gate grows to cover every example, also run the documented extension steps.
- **A course that opened at the deep end.** In three courses, readers met questions before the terms they needed:
  - a front-page question that needed the first chapter's model to answer;
  - a first chapter whose opening paragraph used five terms it defined three sections later;
  - a chapter that depended on a later chapter's notation;
  - predictions keyed to facts the page stated only after the question, so a reader who reasoned correctly from
    what had been taught was marked wrong.

  Each chapter had passed fact, voice and design review. None of those reviews reads in order as a novice, so none
  could see it. Audit the order of presentation explicitly, over the whole course.
- **A visual fix that broke layout elsewhere.** Screenshot every page at all widths before reporting.
- **"Fully updated" reported while a planned item was still open.**
