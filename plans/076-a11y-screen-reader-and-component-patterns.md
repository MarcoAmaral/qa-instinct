# Plan 076: `qa-a11y` gains a screen reader protocol and keyboard patterns per component

> **Executor instructions**: Branch `feat/a11y-screen-reader-protocol` from `main` **after plan 071
> has merged**, one pull request into `main`. No installer changes. Release as a minor version
> (`feat`). `npm publish` is **Marco's**.

## Status

- **Priority**: P3. Deepens the manual half of an audit. No defect once plan 071 lands.
- **Effort**: S. One new reference file, pointers from `qa-a11y`.
- **Risk**: LOW. Shipped content only.
- **Depends on**: plan 071 (the criteria list this protocol cites), plan 042 (`qa-a11y`)
- **Planned at**: commit `dd4acd8` (`origin/main` as last fetched, local `main` is `5980558`), 2026-12-01

## Why this matters

`qa-a11y` rightly says that a screen reader pass is a person with a screen reader. But it gives that
person one checklist item of three bullets (`accessibility-checks.md`, manual checklist item 4:
headings, `aria-expanded`, `aria-live`). The keyboard checks are general (Tab, Escape, focus order)
and never say what keys a tab list, menu, combobox or grid should answer to. So an auditor can pass
a custom widget that a keyboard or screen reader user cannot work.

The Accessibility Auditor of `msitarzewski/agency-agents` (`testing/`, read 2026-12-01) carries:

- a screen reader protocol: setup, navigation, interactive components, dynamic content
- keyboard expectations per component: tabs, menus, carousels, data tables
- common ARIA misuse (`aria-hidden` on focusable elements, redundant roles, `role="menu"` on site
  navigation)
- single-page-app traps: a route change that announces nothing, portals that break focus order
- a "what's working well" section in its report

**Kept out on purpose.** That agent also lists legal and regulatory awareness. `qa-a11y` declares
legal and per-jurisdiction mapping out of scope ("it ages and is not QA's to give"), and this plan
keeps that decision.

## Scope

**In.** A new reference, `.claude/skills/qa-reference/references/accessibility-manual.md`
(Decision D1), holding:

1. **Screen reader protocol.**
   - **Pairings**: which screen reader with which browser, chosen from the product's users where
     known, otherwise a commonly used pairing per platform. Name the source and its date (for example
     the WebAIM screen reader survey) rather than a fixed list.
   - **Checks, in order, each tied to its criterion from plan 071's list**:
     1. Page title announced on load and after a client-side route change (2.4.2)
     2. Landmarks and skip link (2.4.1)
     3. Heading outline (1.3.1, 2.4.6)
     4. Link list read out of context (2.4.4)
     5. Form fields: name, instructions and error announced (1.3.1, 3.3.1, 3.3.2, 4.1.2)
     6. Status and toast messages announced without moving focus (4.1.3)
     7. Dialog: focus moves in, the dialog's name is read, and focus returns on close (2.4.3)
     8. Content that changes in place (4.1.2)
   - Each check gets a verdict, a page and state, and a recording or written note. "A screen reader
     pass is a person" stays.
2. **Keyboard patterns per component**, from the W3C ARIA Authoring Practices Guide:
   - tabs
   - disclosure navigation versus menu and menubar (and why site navigation is usually not a
     `menu`)
   - combobox, listbox, dialog, accordion, carousel, grid and data table, tree

   For each: the expected keys, where focus goes, and what state is exposed. The guide is guidance,
   not normative WCAG, so a deviation from it is a finding only when it breaks a criterion (2.1.1,
   2.4.3, 4.1.2). Otherwise it is a note.
3. **ARIA misuse**, a short list of the patterns that make things worse than no ARIA. Each links to the
   criterion it breaks.
4. **Single-page apps**: route-change announcement and focus placement, and focus lost into a portal
   or a removed element.
5. **Report**: `qa-a11y`'s audit gains an optional "Working well" list, so fixes do not remove good
   patterns. It is never written as a conformance claim.

**Out.**

- Legal mapping (above).
- Screen reader automation (out of scope in `qa-a11y`).
- Native mobile (out of scope in `qa-a11y`).

## Steps

1. Write the reference (items 1 to 4). Check the pattern keys against the Authoring Practices Guide,
   and write the date checked.
2. In `qa-a11y` step 3, replace the one-line screen reader pointer with the new reference, and point
   the keyboard checks to the component patterns. In step 4, add the optional "Working well" list
   (item 5). Keep the body under 20,000 bytes.
3. In `accessibility-checks.md`, manual checklist item 4 points to the new reference and keeps its
   three bullets as the short form.
4. Checks:
   - `npm test`, markdownlint and `./generate-adapters.sh`
   - `tests/verify-adapters.sh` and `tests/test-skill-bodies.sh`
   - plan 071's `tests/test-wcag-criteria.sh` (every criterion the new file names must be in the
     list)
   - `tests/test-reference-links.sh`

## Decisions for Marco

- **D1, a new file or a longer `accessibility-checks.md`.** Default: a new reference, because the
  automated template and the manual protocol are read at different moments. Alternative: one longer
  file.

## Rejected approaches

- **Treating the Authoring Practices Guide as a requirement.** W3C publishes it as guidance. A finding
  must cite a WCAG criterion.
- **A fixed list of screen reader and browser pairings.** Usage shifts. The reference names how to
  choose and where the current numbers are.

## Benchmark

The accessibility audit is a plan 048 task. The new reference is read on demand, so condition D sees
it only when the skill sends the model there. Record the change in plan 048 with a dated note.
