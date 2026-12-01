# Plan 077: Compatibility: a browser and device matrix chosen from real usage, and what emulation can and cannot claim

> **Executor instructions**: Branch `docs/compatibility-matrix` from `main`, one pull request into
> `main`. No installer changes. Release as a minor version (`feat`). `npm publish` is **Marco's**.

## Status

- **Priority**: P3. Closes the second "Not covered yet" row in `testing-design.md`.
- **Effort**: S. One reference section, the table row, one sample config change.
- **Risk**: LOW, unless Decision D1 changes the `test-evidence` rule's wording.
- **Depends on**: plan 073 (it edits the same `playwright-patterns.md` config sample, so land 073
  first)
- **Planned at**: commit `dd4acd8` (`origin/main` as last fetched, local `main` is `5980558`), 2026-12-01

## Why this matters

`testing-design.md` lists **Compatibility: "Not covered yet."** ISO/IEC 25010 splits compatibility
into co-existence and interoperability. Interoperability with other systems is already API and
contract work (`qa-api`). What is missing is the user-facing half: which browsers, devices and
viewports a web product is tested on, and how.

The package already has a matrix without explaining it. The `playwright-patterns.md` config runs
Chromium on everything and Firefox and WebKit on `@smoke` only. Nothing says why those three, why
smoke only, or what a WebKit pass says about Safari on an iPhone. A search on 2026-12-01 found 0
hits for "responsive", device emulation, `prefers-color-scheme` or `forced-colors`.

The Evidence Collector and Reality Checker of `msitarzewski/agency-agents` (`testing/`, read
2026-12-01) capture every page at desktop, tablet and mobile sizes, plus dark mode, as full-page
shots. The full-page part conflicts with the `test-evidence` rule (viewport only, never
`fullPage`). The idea of a deliberate device and theme matrix is worth taking.

## Scope

**In.** A "Compatibility matrix" section in `testing-design.md`, or in `playwright-patterns.md` for
the config part:

1. **Choose from usage.** Pick the browser and device rows from the product's own analytics (share of
   sessions, and the share of revenue or key journeys). Without analytics, state the assumption.
   Never use a fixed industry list.
2. **Tier the matrix.** Run everything on the primary row, smoke on the others, and the full suite
   on another row only for a change that touches what differs there (layout, input, storage). This
   explains the existing config.
3. **Emulation is not a device.** Playwright's WebKit is not Safari, and `devices[...]` emulation
   sets viewport, user agent and touch, but not real device performance, OS pickers or the iOS
   keyboard. Say which checks need a real device or a device cloud, and mark emulated passes as
   emulated.
4. **Themes and user preferences as rows.** Dark mode (`colorScheme`), forced colours, and reduced
   motion (`reducedMotion`) through Playwright's emulation, where the product supports them. The last
   two link to `qa-a11y`.
5. **Responsive breakpoints.** Test one width on each side of each breakpoint the CSS declares (read
   from the code, per the `context-discovery` rule). 320 CSS px links to 1.4.10 Reflow (plan 071).
6. **Evidence per row.** Each project has its own fixed viewport, and a compatibility case's evidence
   names its project and viewport. See Decision D1 for how this reads against the `test-evidence`
   rule.

**Out.**

- Native mobile apps.
- Device cloud vendor choice (the `test-tools` rule covers choosing a tool).
- Visual regression baselines per browser (a separate plan if wanted).

## Steps

1. Write the section (items 1 to 6). Check Playwright's emulation options against its docs, and write
   the version.
2. In `testing-design.md`, the Compatibility row points to the section and to `qa-api` for
   interoperability.
3. In the config sample, add a comment on the tiering (item 2) and one mobile emulation project
   marked as emulated.
4. Checks: `tests/test-ts-samples.sh`, `npm test`, markdownlint, `./generate-adapters.sh`,
   `tests/verify-adapters.sh`.

## Decisions for Marco

- **D1, the evidence rule's "one fixed viewport size (default 1440x900)".** Default: no rule change.
  "Default" already allows another fixed size, so the reference states that each matrix row has its
  own fixed viewport. Alternative: add "per project" to the rule (about 20 bytes, rules budget fine).

## Rejected approaches

- **Full-page captures per device**, as the agency agents do. This conflicts with the evidence rule and
  hides what a user sees in the viewport.
- **One fixed browser list** (for example "last 2 versions of each"). It tests what nobody uses and
  misses what the product's users do use.
