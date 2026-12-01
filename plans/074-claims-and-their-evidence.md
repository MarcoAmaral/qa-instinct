# Plan 074: Every claim in a QA report names its evidence, and `/qa-agentic` checks coverage, not only format

> **Executor instructions**: Branch `feat/claims-and-evidence` from `main`, one pull request into
> `main`. No installer changes. Release as a minor version (`feat`). `npm publish` is **Marco's**.

## Status

- **Priority**: P2. Pushes a rule that is only stated today down to a checklist and one automatic
  check.
- **Effort**: S. One reference section, one `/qa-agentic` step, pointers.
- **Risk**: LOW. `/qa-agentic`'s contract gains a read-only step. Its output files do not change.
- **Depends on**: plans 024 C3 (`/qa-trace`), 030 (`/qa-agentic` honest output), 041 (`qa-release`)
- **Planned at**: commit `dd4acd8` (`origin/main` as last fetched, local `main` is `5980558`), 2026-12-01

## Why this matters

The `code-style-qa` rule says: "Never say a spec passes or a bug is fixed without this run's output."
`qa-a11y` forbids "conformant" from a scan, `qa-flaky` writes "0 failures in N runs" instead of
"not flaky", and `qa-release` collects evidence per criterion. Each skill guards its own claim. What
the package lacks is the general form, a step that lists every claim in a report and the evidence
behind it, before the report goes out.

The Reality Checker and Evidence Collector of `msitarzewski/agency-agents` (`testing/`, read
2026-12-01) are built around that step. They cross-check every claim in an earlier agent's report
against files and run output. They record what could not be tested as NOT TESTED, not as a defect.
And they treat a perfect score with no evidence as a red flag. The step is worth taking. Their
default verdict ("NEEDS WORK until overwhelming proof") is not. That is the opposite bias, and their
own Evidence Collector was later revised to "zero reproducible issues is a valid finding for the
tested scope".

`/qa-agentic` shows the gap concretely. Step 4 ("Check") runs `validate-tc-format.sh`, which checks
fields and frontmatter only. Nothing checks that every requirement in `requirements.md` has a test
case, or that every case cites a requirement that exists. `/qa-trace` already does exactly that,
read-only, on a `/qa-agentic` folder, but the pipeline never calls it.

## Scope

**In.**

1. **"Claims and their evidence"**, a short section in `test-reporting.md`, next to "Reporting Every
   Case". Before any report, summary or "done" message, list each claim it makes and give it one of
   three states:
   - **backed**: names the run output, file and line, or artifact
   - **not verified**: says what would verify it
   - **removed**

   The claims that need this: Pass, Fixed, Covered, Conformant, No findings or zero defects, Not
   flaky, Ready. "No findings" is backed only with the scope it covers. The section names this
   package's existing guards (above) as instances, so they are not restated.
2. **`/qa-agentic` step 5, "Trace".** After the format check, run `/qa-trace` read-only on the ticket
   folder and append its gap list (No test, Inferred only, No requirement) to the pipeline's closing
   message. Gaps are reported to the user, not fixed by editing `testcases.md`. The traceability rule
   (re-run the stage, never re-feed the ticket) stays as is.
3. **Pointers.** `qa-release`, `qa-a11y` step 5 and `/qa-review`'s summary each point to the new
   section in one line.

**Out.**

- A verifier subagent. See rejected approaches.
- A default-negative verdict. The package's honest default is "not verified", not "fails".
- A script that parses free-form reports for claims. Reports vary too much for a regex to be
  honest, and the checklist stays human judgement. The pull request says plainly that item 1 is
  **Stated** and item 2 is **Enforced**.

## Steps

1. Write the section (item 1), with three worked lines: a Pass backed by a run log, a "no findings"
   with its scope, and a "fixed" downgraded to "not verified" because no red-green run exists.
2. Add step 5 to `/qa-agentic` (item 2). Include how the closing message shows the gaps when
   `/qa-trace` reports none ("0 gaps across N requirements") and when it reports some.
3. Add the pointers (item 3).
4. Checks:
   - `npm test` and `tests/test-qa-trace.sh` (the agentic folder fixture should still trace)
   - the `/qa-agentic` agents' contract check (plan 055)
   - `./generate-adapters.sh` and `tests/verify-adapters.sh`
   - markdownlint

## Decisions for Marco

- **D1, gaps block or inform.** Default: inform, listed in the closing message, because the user
  decides whether a requirement needs a case. Alternative: send the writer back once on a "No test"
  gap, like the format failure. That changes the traceability rule, because the writer would then
  read `requirements.md`.

## Rejected approaches

- **A fourth agent that audits the other three.** It costs one more model call per ticket, and
  `/qa-trace` already answers the question without one. CTFL's independence (§1.5.3) is better served
  by the user reviewing the gap list than by another instance of the same model.
- **"Default to NEEDS WORK."** It replaces one bias with another. The package's answer is to say what
  is backed and what is not, and let the gate in the team's own plan decide.

## Benchmark

Not checked while planning: whether a plan 048 task runs `/qa-agentic`. Read the task list before
the full collection. If one does, step 5 adds one read-only `/qa-trace` run to condition D's
transcript, and plan 048 records that with a dated note.
