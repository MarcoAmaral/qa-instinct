# Plan 073: Playwright groundwork: parallel-safe auth and data, controlled time, third parties stubbed, sharded CI, a stability bar for new tests

> **Executor instructions**: Branch `docs/playwright-groundwork` from `main`, one pull request into
> `main`, one commit per numbered item. No installer changes. Release as a minor version (`feat`),
> because `/qa-automate` gains a step. `npm publish` is **Marco's**.

## Status

- **Priority**: P2. Corrects two samples that teach a flaky setup and fills gaps in the automation
  references.
- **Effort**: M. Two references, one command, new TypeScript samples that CI type-checks.
- **Risk**: LOW. Shipped content only. Every new sample must compile (plan 055) or carry a ts-check
  skip with its reason.
- **Depends on**: plans 040 (`qa-flaky`), 055 (sample type-checks), 036 (FIRST, test doubles)
- **Planned at**: commit `dd4acd8` (`origin/main` as last fetched, local `main` is `5980558`), 2026-12-01

## Why this matters

The Test Automation Engineer of `msitarzewski/agency-agents` (`testing/`, read 2026-12-01) has a
"build the foundation before tests" step. Checked against `.claude/` on 2026-12-01, the package's
own samples miss parts of that foundation, and two of them teach a flake:

1. **One shared login for every worker.** `playwright-patterns.md` ("Auth Setup Fixture", "playwright.config.ts")
   saves one `storageState` file that every project and worker reuses, with `workers: 2` in CI. Tests
   that change the signed-in user's data then share it across parallel workers. That is the "order
   or shared data" class `qa-flaky` classifies, created by the package's own template. There is no
   per-worker account pattern ("worker-scoped" has 0 hits).
2. **A selector wait in the auth fixture.** It waits with
   `page.waitForSelector('[data-testid="user-profile-badge"]', { timeout: 30_000 })`. The
   `code-style-qa` rule and `automation-ci.md` both teach web-first assertions instead.
3. **No trace on a first failure.** The config uses `trace: "on-first-retry"` with `retries: 0`
   locally. A local failure leaves no trace, which `automation-ci.md` calls "your best tool".
4. **No test data ownership.** The tree has a `test-data/` folder. Nothing teaches creating each
   test's data through the API, naming it uniquely per worker, cleaning it up, or not depending on a
   seed record another test changes.
5. **No API setup pattern.** `/qa-automate` ("Reach Every Screen Through the Interface") already
   allows direct navigation "for setup only". It gives no way to seed state through the API
   (`request` fixture) while the steps under test still go through the UI. Only `qa-api` mentions API
   setup.
6. **No control of time.** There are 0 hits for `page.clock`. Flows that depend on dates (due dates,
   expiry, "today") are tested against the real clock, which the FIRST "Repeatable" row in
   `automation-code.md` warns against without showing how.
7. **Third parties not isolated.** There is no `page.route` pattern for blocking analytics or stubbing a
   third party in E2E runs. The one HAR mention is in `/qa-defect`.
8. **No sharding.** `automation-ci.md` has one GitLab pipeline without parallel jobs, and sharding
   appears only in `qa-migrate`. There is no merge of shard reports and no rule about artifacts on
   failure.
9. **No stability bar for a new test.** `--repeat-each` appears only for diagnosing a flake. Nothing
   asks a new or changed spec to pass repeated runs, with more than one worker, before it is called
   done.

## Scope

**In.**

- **Item 1**: per-worker accounts in `playwright-patterns.md`, following Playwright's documented
  pattern (one account per parallel worker, keyed on `parallelIndex`). Say when the existing shared
  login stays fine (read-only tests) and when it is not (tests that change user data).
- **Item 2**: replace the `waitForSelector` wait with a web-first assertion.
- **Item 3**: `trace: "retain-on-failure"` in the sample config, with one line on the storage cost.
  Keep `screenshot` and `video` as they are.
- **Item 4**: a "Test data" section: create through the API in a fixture, unique names (a prefix plus
  the worker index plus a timestamp), teardown in the fixture, and never read a record another test
  writes.
- **Item 5**: an "API setup, UI steps" sample, cross-referenced from `/qa-automate`'s "Reach Every
  Screen" section so the two read as one rule, not two.
- **Item 6**: a `page.clock` sample for a date-dependent flow, linked from the FIRST row in
  `automation-code.md`.
- **Item 7**: a `page.route` sample that blocks analytics and stubs one third party. It notes that a
  stub can drift from the real service and points to `qa-api`'s contract checks for that.
- **Item 8**: sharding in `automation-ci.md`, with GitLab `parallel:` plus `--shard`, blob reports
  merged with `merge-reports`, `forbidOnly` in CI, and artifacts uploaded on failure. The file's
  existing pipeline is GitLab, so the example stays GitLab.
- **Item 9**: a stability step in `/qa-automate`. A new or changed spec runs N times with more than
  one worker before it is called done, and any failure goes to `qa-flaky`. N is Decision D1. Say
  plainly that this is not ISTQB content.

**Out.**

- **Test impact analysis.** Playwright's `--only-changed` runs changed test files and their imports,
  not tests affected by an application change. Teaching it as impact analysis would overclaim, and
  real impact analysis needs a dependency graph the package cannot assume. It is left out (Decision
  D2 can add it as a pre-push speed-up with that caveat).
- **Visual regression.** `testing-design.md` already places it, and a separate plan would cover it.
- **Cypress samples.** `qa-migrate` covers moving away from Cypress.

## Steps

1. Items 1 to 3 in `playwright-patterns.md`, one commit each. Check every API against the Playwright
   docs and write the version checked in the section.
2. Items 4 to 7 in `playwright-patterns.md` (new sections), and the cross-references in
   `automation-code.md` and `/qa-automate`.
3. Item 8 in `automation-ci.md`.
4. Item 9 in `/qa-automate`. In its "Where the Detail Lives" table, the `playwright-patterns.md` row
   names the new sections.
5. Checks:
   - `tests/test-ts-samples.sh` (every new sample compiles or carries its skip reason)
   - `npm test`, `npm run lint`, markdownlint and `./generate-adapters.sh`
   - `tests/verify-adapters.sh` and `tests/test-skill-bodies.sh` (`/qa-automate` is 7,239 bytes and
     becomes an Agent Skill in other editors)

## Decisions for Marco

- **D1, the stability bar.** Default: 10 repeats with 2 or more workers, matching the agency agent
  and `--repeat-each=10`. Alternative: 5, for slow suites, with the reason recorded.
- **D2, `--only-changed`.** Default: out. Alternative: one paragraph as a local pre-push speed-up,
  never replacing the full run on the main branch.

## Rejected approaches

- **A new skill for E2E infrastructure.** These are patterns and one step, and they belong where
  `/qa-automate` already sends the reader.
- **Logging in through the API everywhere.** It contradicts `/qa-automate`'s rule that the steps under
  test go through the interface. Setup through the API is allowed. The login flow itself keeps a UI
  test.
- **Retries as the fix.** Retries stay a measurement (pass-on-retry is the flake signal, `qa-flaky`),
  never the treatment.

## Benchmark

Plan 048 has no automation-infrastructure task that reads these sections. If a task scaffolds
Playwright, the new samples are visible to condition D. Record that in plan 048 if so.
