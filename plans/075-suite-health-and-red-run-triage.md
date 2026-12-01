# Plan 075: Suite health metrics, and triage of a red run by shared cause

> **Executor instructions**: Branch `docs/suite-health-and-triage` from `main`, one pull request into
> `main`. No installer changes. Release as a minor version (`feat`, a new `/qa` route).
> `npm publish` is **Marco's**.

## Status

- **Priority**: P3. Daily practice the references do not describe. No defect.
- **Effort**: S. Two reference sections, a pointer in `qa-flaky`, one `/qa` route.
- **Risk**: LOW. Shipped content only.
- **Depends on**: plans 040 (`qa-flaky`), 035 (monitoring and control, §5.3)
- **Planned at**: commit `dd4acd8` (`origin/main` as last fetched, local `main` is `5980558`), 2026-12-01

## Why this matters

Two things that the Test Results Analyzer and the Test Automation Engineer of
`msitarzewski/agency-agents` (`testing/`, read 2026-12-01) do, and the package does not:

1. **Suite health as metrics.** `test-reporting.md` ("Monitor: Choose Metrics Up Front") lists
   progress, defect, coverage, risk and cost metrics, all from CTFL §5.3.1. Nothing covers the health
   of an automated suite:
   - its duration per run (the tagging taxonomy sets targets, smoke under 10 minutes, but never asks
     anyone to watch them)
   - its first-attempt pass rate
   - its pass-on-retry rate (the flake signal `qa-flaky` uses per test, never trended for the suite)
   - its quarantine size (the `testing-guidelines` rule says escalate above 5%, but no metric feeds it)
2. **Triage of a red run.** When 40 tests fail in one pipeline, the cause is usually one to three
   things: an environment down, a deploy mid-run, broken test data or one product defect. `qa-flaky`
   handles tests whose verdict changes on unchanged code, and lists deterministic failures apart.
   Nothing teaches grouping a run's failures by error signature, finding the shared cause, and
   filing one report per cause instead of one per test.

What not to take from the Test Results Analyzer:

- machine-learning defect prediction (its scaffold leaves every method unimplemented)
- confidence intervals and ROI in dollars without data
- invented success metrics ("95% accuracy")

## Scope

**In.**

1. **"Automation suite health"**, a metric group in `test-reporting.md`'s Monitor section:
   - duration (p50 and the slowest run per suite tag, against the taxonomy targets)
   - first-attempt pass rate
   - pass-on-retry rate
   - quarantine share (against the rule's 5%)
   - the slowest tests

   Each with the decision it informs. Marked as not ISTQB content (§5.3.1 supports choosing metrics,
   not these ones).
2. **"Retries measure, they do not treat"**, two lines in `automation-ci.md`. A test that passes only
   on retry goes to `qa-flaky`. As flakes are fixed, the retry count goes down, not up.
3. **"Triage a red run"**, a section in `automation-ci.md`:
   1. Read the machine report (Playwright JSON or JUnit XML), not the console.
   2. Normalise each failure's error message (strip ids, timings and URLs) and group by message plus
      failing step.
   3. Check the environment and the deploy log for the run window first.
   4. Name one cause per group, using CTFL §1.2.3's distinction (a failure may have an environment
      cause, not a defect).
   5. File one defect report per product cause (`/qa-defect`), send environment causes to their
      owner, and send test causes to the test's owner.
   6. Re-run once the cause is fixed, as confirmation testing (§1.1.2).
4. **Routing.** `qa-flaky` step 1 points to the triage section for a run where many tests fail at
   once, and `/qa` routes "CI is red", "pipeline failed" and "many tests failing" there.

**Out.**

- A shipped script that groups failures. The procedure fits in prose, and a script would need to
  support each runner's format. Decision D1 can reopen this.
- Dashboards and alerting setup.

## Steps

1. Items 1 and 2.
2. Item 3, with one worked example: a 40-failure run that resolves to 3 groups.
3. Item 4.
4. Checks: `npm test`, markdownlint, `./generate-adapters.sh`, `tests/verify-adapters.sh`,
   `tests/test-ctfl-citations.sh`.

## Decisions for Marco

- **D1, a grouping script.** Default: none, prose only. Alternative: a small Node script for
  Playwright's JSON reporter only, shipped beside `check-test-evidence.sh`, with its own test.

## Rejected approaches

- **Folding triage into `qa-flaky`.** Its subject is verdicts that change on unchanged code, with a
  ledger. A red run is usually not flaky at all, and mixing the two would blur the "list
  deterministic failures apart" rule.
- **A new skill.** Two sections and a route are enough (`ROADMAP.md`: no skills added for the count).
