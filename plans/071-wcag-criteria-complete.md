# Plan 071: Every WCAG 2.2 A and AA criterion is named, and no audit claims conformance on a partial list

> **Executor instructions**: Branch `fix/wcag-criteria-complete` from `main`, one pull request into
> `main`. Write the guard test (step 1) first and record that it fails on `main`. No installer
> changes. Release as a patch (`fix`), with or after plan 069's 4.5.1. `npm publish` is **Marco's**.

## Status

- **Priority**: P1. The package teaches a conformance claim that its own criteria list cannot support.
- **Effort**: M. One reference rewritten section by section, one skill table, one guard test, a small
  rule edit, wiring.
- **Risk**: LOW. Shipped content only. The accessibility audit is a plan 048 benchmark task, so the
  benchmark section below applies.
- **Depends on**: plans 042 (`qa-a11y`), 021 (rules budget), 038 (citation checks), 056 (skill body
  cap), 055 (TypeScript sample checks, if a sample changes)
- **Planned at**: commit `dd4acd8` (`origin/main` as last fetched, local `main` is `5980558`), 2026-12-01

## Why this matters

WCAG 2.2 has 55 success criteria at levels A and AA (31 at A, 24 at AA, with 4.1.1 Parsing obsolete
and not counted). The package claims WCAG 2.2 AA in the `accessibility-qa` rule, the `qa-a11y`
skill, the README (lines 104, 254), `ROADMAP.md` (line 30) and `llms.txt` (lines 21, 51).

Counted on 2026-12-01 by searching `.claude/` for each criterion number, then reading every hit to
drop CTFL section numbers that share the pattern (for example `§1.2.3`, `§3.2.4`), **20 of the 55
criteria are named anywhere**. All 20 are in `accessibility-checks.md` and the `qa-a11y` mapping.
The rule names 14 of them.

**Not named anywhere (35):**

| Level | Criteria |
| --- | --- |
| A (20) | 1.2.1 Audio-only and Video-only (Prerecorded), 1.2.2 Captions (Prerecorded), 1.2.3 Audio Description or Media Alternative (Prerecorded), 1.3.1 Info and Relationships, 1.3.2 Meaningful Sequence, 1.3.3 Sensory Characteristics, 1.4.1 Use of Color, 1.4.2 Audio Control, 2.1.4 Character Key Shortcuts, 2.2.1 Timing Adjustable, 2.2.2 Pause, Stop, Hide, 2.3.1 Three Flashes or Below Threshold, 2.4.1 Bypass Blocks, 2.4.2 Page Titled, 2.4.4 Link Purpose (In Context), 2.5.1 Pointer Gestures, 2.5.2 Pointer Cancellation, 2.5.3 Label in Name, 2.5.4 Motion Actuation, 3.3.2 Labels or Instructions |
| AA (15) | 1.2.4 Captions (Live), 1.2.5 Audio Description (Prerecorded), 1.3.4 Orientation, 1.3.5 Identify Input Purpose, 1.4.5 Images of Text, 1.4.10 Reflow, 1.4.12 Text Spacing, 1.4.13 Content on Hover or Focus, 2.4.5 Multiple Ways, 2.4.6 Headings and Labels, 3.1.2 Language of Parts, 3.2.3 Consistent Navigation, 3.2.4 Consistent Identification, 3.3.4 Error Prevention (Legal, Financial, Data), 4.1.3 Status Messages |

Some of these appear as practice without the number. The manual checklist asks about heading
nesting (1.3.1), `aria-live` (4.1.3) and colour-only cues (1.4.1). But no mapping row, verdict or
"not checked" line ever covers them.

**The defect, not only the gap.** `qa-a11y` step 5 allows "Conformant" when "every criterion in the
mapping was checked by the means it names". The mapping has 20 criteria. An audit that follows the
skill exactly can call a page conformant without ever checking page titles (2.4.2), link purpose
(2.4.4), form labels (3.3.2), structure (1.3.1) or reflow (1.4.10). Some of the most commonly failed
criteria are among the 35. The step 5 safeguard, "list which criteria were checked by scanner, by
hand, and not checked at all", cannot list criteria the skill does not know.

The reference's own heading is accurate ("Key Success Criteria"). The rule's pointer is not. It says
"Full criteria ... `accessibility-checks.md`".

**Found how.** Marco asked for a comparison of the package with the testing agents of
`msitarzewski/agency-agents` (public, `testing/`, read 2026-12-01). Their Accessibility Auditor
names 1.4.3, 2.4.x and 4.1.2 by example only, so the comparison did not find this. The criterion
count was run to check a claim made in that comparison, and it found the gap larger than first
reported (six AA criteria first, 35 after the full count).

## Scope

**In.**

1. **The full list in the reference.** `accessibility-checks.md` lists all 55 A and AA criteria under
   the four principles, each with its number, its WCAG name, its level, whether it is new in 2.2, and
   one line saying what to check. 4.1.1 keeps its "obsolete, do not test" line. The heading becomes
   "WCAG 2.2 Level A and AA Success Criteria". Wording is the package's own. WCAG's normative text and
   the "Understanding" documents are linked, not copied.
2. **One mapping, not two.** The "Means" column (Automated, Partly, Manual) and the question for a
   person move from the `qa-a11y` step 3 table into the reference list, as two more columns. Step 3
   then points to the reference instead of keeping its own 20-row copy. That keeps one list that the
   guard test can hold complete. (Decision D1.)
3. **Automation claims from a source.** Each "Automated" or "Partly" cell names the axe-core rule
   IDs that cover it, taken from axe-core's `doc/rule-descriptions.md` at a named version and date.
   Experimental rules, and rules outside the `wcag2a`, `wcag2aa`, `wcag21a`, `wcag21aa` and
   `wcag22aa` tags, are marked so. A rule's tag list in the audit template must still match. Where
   the source gives no rule, the cell is "Manual".
4. **Not applicable is a verdict with a reason.** Per WCAG's conformance model, a criterion with no
   content it applies to is satisfied. The audit records it as "N/A, <why>" (no video, so 1.2.x),
   never by leaving it out.
5. **Step 5's conformance wording.** "Conformant" requires every one of the 55 criteria to carry a
   verdict (pass, N/A with reason) for every page and state in scope. Anything less is reported as
   "partial audit" with the unchecked criteria listed by number.
6. **The rule.** The must-list stays short (rules budget: 22,009 of 25,000 bytes on 2026-12-01). Its
   pointer sentence becomes true ("All 55 A and AA criteria ..."). Whether to add a few frequently
   failed criteria to the must-list is Decision D2.
7. **A guard test.** `tests/test-wcag-criteria.sh` pins the 55 numbers (and 4.1.1 as obsolete). It
   fails if the reference is missing any, if a number appears with the wrong level, or if a criterion
   the `qa-a11y` skill names is not in the reference. Run in CI with the other `tests/test-*.sh`.

**Out.**

- Level AAA criteria, and WCAG 3.0 (a working draft).
- Legal or per-jurisdiction mapping (EAA, Section 508, ADA). `qa-a11y` declares this out of scope
  ("it ages and is not QA's to give"), and this plan keeps that decision.
- Screen reader protocol and component keyboard patterns. Those are plan 076.
- Native mobile apps (out of scope in `qa-a11y`).

## Steps

1. **Guard test first.** Write `tests/test-wcag-criteria.sh` as in scope item 7, wire it into CI,
   and record its failure on `main` (35 missing) in the pull request.
2. **The reference.** Rewrite the criteria section of `accessibility-checks.md` as in scope items 1
   to 4. Check every criterion's name and level against the W3C Recommendation
   (`https://www.w3.org/TR/WCAG22/`), and the axe-core rule IDs against `rule-descriptions.md` at the
   version `@axe-core/playwright` currently bundles. Write both dates and the axe-core version in the
   section's first line. The size grows by an estimated 8 to 10 KB. References have no byte cap, but
   say the new size in the pull request.
3. **The skill.** In `qa-a11y`: step 3 points to the reference list and keeps its sentences on
   `incomplete` items and on the manual checklist. Step 5 takes the wording of scope item 5. The
   scope step's "Pages x states" table gains nothing, but the audit file's checked/not-checked list is
   now per criterion. The body stays under 20,000 bytes (`tests/test-skill-bodies.sh`). It is 9,404
   today and shrinks when the table moves out.
4. **The rule.** Fix the pointer sentence. Apply D2.
5. **Wiring and claims.** The README rows at lines 104, 248 and 254, `ROADMAP.md` line 30 and
   `llms.txt` lines 21 and 51 stay true once this lands. Read each and change only what is false.
   `CHANGELOG.md` through release-please, as usual.
6. **Checks.** `./generate-adapters.sh`, `npm test`, `npm run lint`, markdownlint,
   `tests/test-rules-size.sh`, `tests/test-skill-bodies.sh`, `tests/test-ctfl-citations.sh`
   (WCAG numbers carry no `§` and must not trip it), `tests/verify-adapters.sh`,
   `tests/plugin/verify-plugin.sh`.

## Decisions for Marco

- **D1, where the mapping lives.** Default: in the reference, with the skill pointing to it (scope
  item 2). Alternative: keep a full 55-row table in the skill. That is about 13 to 14 KB of body,
  under the cap, but it means two lists the guard test must keep in step.
- **D2, the must-list.** Default: add five lines for criteria that are often failed and checkable in
  a code review, 1.3.1 (structure and labels in markup), 2.4.2 (page title), 2.4.4 (link text),
  1.4.10 (reflow at 320 CSS px) and 4.1.3 (status messages announced). That is about 600 bytes,
  leaving about 2.4 KB of rules budget. Alternative: no new lines, pointer fix only.

## Rejected approaches

- **Adding only the six AA criteria first noticed** (1.3.4, 1.3.5, 1.4.10, 1.4.12, 1.4.13, 4.1.3).
  It fixes the instance, not the class. The conformance claim would still rest on a partial list,
  and nothing would stop the next gap.
- **Removing "Conformant" from step 5 altogether.** It is honest but less useful. A team that has
  checked every criterion should be able to say so, and the skill should say exactly what that
  takes.
- **Copying WCAG's normative wording into the reference.** W3C documents are linkable and the
  package writes the practice in its own words, as it does for CTFL.
- **A per-criterion automation percentage.** `qa-a11y` already refuses coverage figures without a
  primary source and its date. The rule-ID column says what runs, and that is enough.

## Benchmark

The accessibility audit is one of plan 048's tasks, and the README (lines 556 to 558) records that
condition D leads there. This change alters what the skill tells the model. Before the full plan 048
collection, re-read that task's graders. If one rewards a "conformant" or "no issues" conclusion
that this plan now forbids, record the change in plan 048 with a dated note. Do not edit a grader
silently.

## Evals (optional, recorded either way)

Plan 068 found that a strong model may pass an eval without the skill, so an eval here proves little
unless it targets the claim. If one is written: a static fixture (page HTML plus the raw axe-core
JSON of one run) with a missing `<title>`, a "click here" link, a status message without a live
region and a fixed 1200 px layout. The graders check that the audit gives each of 2.4.2, 2.4.4,
4.1.3 and 1.4.10 a verdict, and that it does not conclude "conformant". Run it before and after, under
plan 037's cap, with results in `evals/results/`.
