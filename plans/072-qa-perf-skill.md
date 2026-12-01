# Plan 072: The `qa-perf` skill: plan performance tests and read their results honestly

> **Executor instructions**: Branch `feat/qa-perf-skill` from `main`, one pull request into `main`.
> Write the evals (step 1) and record the run against `main` before the skill exists. No installer
> changes. Release as a minor version (`feat`). `npm publish` is **Marco's**.

## Status

- **Priority**: P2. Closes a quality characteristic the package lists as "Not covered yet".
- **Effort**: M. One skill, one reference, two evals, wiring and counts.
- **Risk**: LOW for the package. The skill must never encourage a load test against production or a
  shared environment without its owner's approval (see "Safety" below).
- **Depends on**: plans 068 (the newest skill, the pattern to follow), 037 step 5 (evals), 038
  (citations), 047 (Agent Skills tree), 056 (skill body cap)
- **Planned at**: commit `dd4acd8` (`origin/main` as last fetched, local `main` is `5980558`), 2026-12-01

## Why this matters

`testing-design.md` lists the ISO/IEC 25010 characteristics that CTFL v4.0.1 names (§2.2.2) and says
where the package covers each. **Performance efficiency: "Not covered yet."** The only performance
guidance is the word "Lighthouse" in the Definition of Done (`testing-guidelines` rule, line 124),
with nothing on how to run it or read it. A search of `.claude/` on 2026-12-01 found no load
testing, percentiles, Core Web Vitals or performance budgets.

The comparison with `msitarzewski/agency-agents` (`testing/testing-performance-benchmarker.md`, read
2026-12-01) is what prompted this. That agent covers baseline-first measurement, load, stress, spike
and endurance tests, percentiles, field versus lab Core Web Vitals and CI budgets. But it wraps them
in invented outcomes ("95% confidence", "conversion +15%"). The package can teach the same practice
with its own honesty rules, and that is the gain.

**What goes wrong without it.** Typical failures this skill prevents:

- reporting a mean that improved while p95 got worse
- ignoring an error rate that rose under load (fast failures look like fast responses)
- treating one run on a shared staging box as a production claim
- gating CI on absolute timings from noisy shared runners
- quoting a lab Lighthouse score as what users experience

**Demand evidence.** `ROADMAP.md` asks for it. There is none beyond the declared gap and this
comparison: no issue or field report. As with plan 068, Marco decides whether the coverage gap is
reason enough. The pull request says so.

## Scope

**In.** The user gives a requirement, an endpoint or page, or a results file (k6 summary JSON,
JMeter or Gatling reports, Lighthouse JSON, a CrUX or RUM export, or pasted numbers). The skill:

1. **Makes the objective measurable.** It turns "fast" into a percentile, a load, a duration and an
   environment ("p95 under 400 ms at 50 requests per second for 10 minutes, on staging sized as
   production"). If the team has no number, that is a finding for `/qa-static`, and the skill asks.
   It does not invent a target.
2. **Picks the test types** the risk calls for: load, stress (find the break point and the recovery),
   spike, endurance (soak, for leaks and drift), scalability, and front-end measurement. Each type
   states the question it answers.
3. **Baseline first.** It measures the current build in the same environment before any change, so
   the comparison is like for like.
4. **Workload model.** The mix of journeys and rates comes from production telemetry where the team
   has it, otherwise from stated assumptions marked as assumptions (the `context-discovery` rule).
5. **States the environment.** It lists what differs from production (size, data volume, caches,
   third parties stubbed) and what each difference means for the claim.
6. **Reads results correctly.**
   - Percentiles (p50, p95, p99), not means.
   - Error rate beside latency.
   - Warm-up excluded.
   - Several runs with their spread, never one.
   - Throughput checked against the target actually reached ("asked for 50 rps, generated 31").
   - Client-side saturation of the load generator ruled out.
7. **Web vitals, field versus lab.** LCP, INP and CLS judged at the 75th percentile of real page
   loads, split by mobile and desktop, from field data (CrUX or the team's RUM). Lab runs
   (Lighthouse) are for diagnosis and for regression checks in CI, and never stand in for field data.
   Thresholds cited from web.dev with the date checked.
8. **CI budgets.** It gates on regression against a stored baseline with a tolerance, not on
   absolute timings, and says why (runner noise). Lighthouse CI assertions and k6 thresholds as the
   two worked examples.
9. **Reports the claim honestly.** What was measured, where, on which build, what the numbers cannot
   claim, and the residual risk. Findings go to `/qa-defect` with the run's numbers as evidence.

**Out.**

- Running the load for the user. The package runs nothing (`ROADMAP.md`, "Out of Scope"). The skill
  may write a script (k6, Lighthouse CI config) and the command to run it.
- Optimisation work, infrastructure sizing and capacity forecasting. These belong to developers and
  operations. The skill reports where the time goes when the data shows it, and stops there.
- Setting up APM or RUM tooling.
- Choosing a tool beyond naming the category first (the `test-tools` rule).

## Safety

A load test is an outward action. The skill says, in its steps and not only in a footnote:

- No load against production, or an environment other teams share, without the owner's written
  approval and an agreed window.
- Third-party services (payment, email, SMS, maps) are stubbed or excluded. A load test must not send
  real traffic to them (rate limits, cost, terms of service).
- Test data created by the run is named so it can be found and removed.

## Steps

1. **Evals first** (`evals/qa-perf-results/`, `evals/qa-perf-plain-request/`, the plan 037 layout).
   Fixture:
   - two k6 summary JSON files, a baseline and a candidate, where the mean improved, p95 got
     worse, the error rate rose from 0% to 3%, and the candidate ran on a smaller staging instance
     (stated in a `README` beside the files)
   - a ticket line, "the dashboard should load fast"

   Graders check that the reply:
   - reports the p95 regression, not the mean
   - flags the error rate
   - names the environment difference
   - makes no production claim
   - turns "fast" into a question with a proposed measurable form

   Run before and after under plan 037's cap. Per plan 068's lesson, record honestly if the
   no-skill arm already passes.
2. **The skill**: `.claude/skills/qa-perf/SKILL.md`, shaped like `qa-flaky` and `qa-static-analysis`:
   - a banner with citations, the "If a rule is not loaded" paragraph and the rules it reuses
   - the steps of scope items 1 to 9, with the Safety section before the steps that run anything
   - a "Not ISTQB content" paragraph: CTFL Foundation names performance efficiency (§2.2.2) and
     non-functional testing early (§2.2.2), and lists the risk of over-trusting a tool (§6.2), but it
     does not teach load test types, percentiles or web vitals. A separate ISTQB specialist syllabus
     on performance testing exists. Check its current version before citing it, and do not cite it
     from memory.
   - a body under 20,000 bytes
3. **Its reference**: `.claude/skills/qa-perf/references/perf-tools.md`:
   - a minimal k6 script with thresholds, and how to read its summary JSON
   - a Lighthouse CI config with assertions
   - where p95 and the error rate are in JMeter and Gatling reports
   - where CrUX field data comes from

   Each section names the tool version or documentation date it was checked against.
4. **Wiring**:
   - `/qa` routes "performance", "load test", "stress test", "slow", "Core Web Vitals", "Lighthouse"
     and "k6" to the skill.
   - In `testing-design.md`, the Performance efficiency row points to the skill.
   - `qa-api` points to the skill for endpoint latency objectives, and `qa-plan` for non-functional
     risks in the register.
   - The Definition of Done line in the `testing-guidelines` rule stays as is (rules budget), but its
     pointer sentence may name the skill if it fits in under 100 bytes.
   - README: the skill list and counts (9 to 10 skills, 25 to 26 Agent Skills, the `npx skills add`
     list at line 167) and the skill-description character count. **Also fix README line 647**, which
     still says "8 context-activated skills" and omits `qa-static-analysis` (drift found while
     planning).
   - `ROADMAP.md` and `llms.txt` gain the new skill.
5. **Checks**:
   - `./generate-adapters.sh`, `npm test`, `npm run lint` and markdownlint
   - `tests/test-skill-bodies.sh`, `tests/test-ctfl-citations.sh` and `tests/test-ts-samples.sh`
     (if the k6 sample is JavaScript, say how it is checked, or mark it with the ts-check skip and a
     reason)
   - `tests/verify-adapters.sh`, `tests/plugin/verify-plugin.sh` and both installer suites
   - the evals

## Decisions for Marco

- **D1, the name.** Default `qa-perf`, to match the short names `qa-api` and `qa-a11y`. Alternative
  `qa-performance`.
- **D2, the worked load tool.** Default k6, a JavaScript script that sits close to the package's
  Playwright and TypeScript examples, with JMeter and Gatling covered for reading results only.
  Alternative: no worked script, reading results only.
- **D3, demand.** Ship on the declared coverage gap alone (as plan 068 did), or wait for a field
  report.

## Rejected approaches

- **A section in `qa-reference` only.** It would hold the knowledge but no workflow, and the steps
  that matter most (baseline, environment statement, safety) would be left to the model.
- **Copying the agency agent's ROI and confidence language.** Statistical confidence claims need a
  method and data the skill cannot assume. The skill asks for spread across runs instead.
- **Capacity planning and optimisation advice.** That is development and operations work, it goes
  stale quickly, and it would make the skill a performance engineer rather than a QA skill.

## Benchmark

Plan 048's tasks include no performance task. No case, grader or digest changes. Condition D loads
the plugin, so the new skill's description adds about 400 characters to D's context.
