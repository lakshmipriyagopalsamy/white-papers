# CATS: An Engineering Practice for Absorbing Change Safely

**Version 1.0 · December 2026**  
Lakshmi Priya Gopalsamy, Independent Researcher · ORCID 0009-0002-3628-2540  
License: CC BY 4.0

**Cite as:** Gopalsamy, L. P. *CATS: An Engineering Practice for Absorbing Change Safely* (white paper,
version 1.0), 2026. doi:[10.5281/zenodo.24846940](https://doi.org/10.5281/zenodo.24846940)

## Summary

Every software system has a limit on how much change it can take in safely: how much it can verify,
integrate, observe, and decide on before quality starts to slip. AI coding assistants have raised how fast
teams produce change, but they have not raised that limit. When production outruns absorption, the
difference does not disappear. It builds up as delivery debt and comes back as rework, rollbacks,
incidents, and slower delivery.

CATS is a practice for keeping absorption in step with production. Its four controls are **C**ontracts,
**A**utomated verification, **T**elemetry, and **S**implification, resting on a foundation of named human
ownership. CATS began as a set of guardrails for refactoring in AI-accelerated teams. This paper
generalizes it to every kind of change across the software life cycle: features, integrations,
dependency upgrades, migrations, maintenance, and changes made by AI agents. It defines the absorption
model, shows where delivery debt hides, describes each control with a minimum practice and an observable
signal, pairs each DORA outcome metric with an earlier warning signal, and provides decision rules for
when to scale AI-assisted delivery, when to hold, and which control to strengthen first. It concludes with
two starting paths, a self-check, and an account of what has not yet been validated.

## 1. Introduction: when change outruns absorption

Consider a team six months after adopting an AI coding assistant [illustrative]. Engineers open more pull
requests, and larger ones. Deployment frequency rises and the delivery dashboard stays green. Then the
hidden costs arrive: hotfixes that are never logged as incidents, a rollback traced to a field whose
meaning changed without a version bump, and approvals of diffs too large for any reviewer to reason about.

None of this is caused by AI as such. It is a capacity problem. Producing a change is only the first step;
the system must then absorb it: checking that it behaves as intended, integrating it with everything it
touches, observing whether it fails in production, and having an accountable person decide that it is
right. AI has made producing change much faster. Absorbing change still depends on contracts, tests,
telemetry, architecture, and human judgment, none of which speed up automatically. DORA's research on AI
adoption reports lower delivery stability as AI usage rises [DORA 2024], which is consistent with an
absorption capacity gap seen from the outside.

I first described CATS in February 2026 as four refactoring guardrails for AI-accelerated delivery
[Gopalsamy 2026a], and later expanded it into a safety stack for routine refactoring: contracts, tests,
telemetry, and rollback controls [Gopalsamy 2026b]. Applying the model since then has made one thing
clear: refactoring is only one kind of change that requires these guardrails. A new feature, a schema
migration, a library upgrade, or a pull request opened by an AI agent raises the same three questions:

- If I change this, what else breaks?
- How will I know it broke?
- How quickly can I recover, and who decides?

CATS is the practice of making those questions cheap to answer for every change. This paper sets it out as
a general, tool-independent engineering practice.

## 2. The absorption model

The model uses three quantities, measured over a rolling window (monthly by default) and compared strictly
against the same team's own historical baseline.

| Symbol | Name | Meaning |
|---|---|---|
| *P* | Production | Volume of merged change, weighted by size so that a single massive change cannot dominate the count |
| *A* | Absorption | The subset of production absorbed safely: changes not reverted, hotfixed, or reworked within a short observation window (14 days by default) |
| *AR* | Absorption ratio | *A* ÷ *P*, between 0 and 1 |

Delivery debt (*D*) is the cumulative volume of change taken in but not safely absorbed:
**D = Σ (P − A)**. Because *A* is a subset of *P*, *D* only accumulates. Work that repairs earlier
unabsorbed change, such as defining a missing contract or adding omitted tests, is tracked separately as
remediation rather than counted as new absorption.

The single most useful warning signal is a falling *AR* while *P* rises: the team is taking on change
faster than its delivery system can absorb it. A steady *AR* is not proof of safety, however. Low
short-term rework can mean that changes were solid, or that nobody looked closely and defects surfaced
weeks later, outside the 14-day window. Three diagnostic checks belong alongside *AR*:

- **Review coverage:** how much of the absorbed change received substantive human review.
- **Late-arriving fixes:** whether corrective fixes are arriving 15 to 90 days after the original change.
- **Escaped defects:** whether production incidents or customer-reported defects are rising.

Delivery debt is distinct from technical debt. Technical debt is a shortcut in code or design that speeds
delivery today at the cost of making future changes more expensive [Cunningham 1992]; it lives inside the
codebase. Delivery debt is change shipped faster than the delivery system could verify, integrate,
observe, and decide on. It can crystallize into technical debt (such as brittle tests or tighter
coupling), but it also accumulates outside the code, as blind spots in telemetry or decisions that nobody
owns.

| Dimension | Technical debt | Delivery debt |
|---|---|---|
| What it is | A shortcut in code or design | Change shipped faster than it could be verified, integrated, observed, and decided on |
| Where it lives | Inside the codebase | Across the codebase, delivery pipeline, production operations, and decision-making |
| How it shows | Rising cost of modifying the affected code | Rework, rollbacks, late defects, slower delivery, and DORA metrics that hold steady while warning signals worsen |

All three quantities are proxies. *AR* estimates the share of change absorbed without observable
short-term corrective work. It is not a direct measure of correctness, reliability, or software quality,
and it should never be used to compare one team against another.

## 3. Where delivery debt hides

Unabsorbed change accumulates in five places. Each has a characteristic symptom, an early warning signal,
and a corresponding control.

**Contracts.** Interfaces are assumed rather than declared. A field changes meaning, an event drops a
property, or a response shape shifts without a version bump. AI assistants amplify this risk because they
infer interfaces from nearby code rather than formal specifications. *Symptom:* consumers break after a
change that appeared local. *Early signal:* contract drift (breaking schema changes merged without a
version bump).

**Verification.** Tests exist and pass, but they mirror the implementation rather than verifying domain
behavior. AI-generated tests are especially prone to this: they confirm what the code currently does, not
what it ought to do. *Symptom:* green builds followed by production defects. *Early signal:* falling
verification effectiveness, or a rising share of code changes merged without corresponding test changes.

**Observability.** New code paths ship without the logs, metrics, or traces required to detect failure.
*Symptom:* failures are discovered by users or by accident. *Early signal:* falling telemetry coverage and
rising time to detect.

**Coupling.** Each change touches more of the system than the last. *Symptom:* routine features take
longer to ship, and local edits ripple into unrelated modules. *Early signal:* rising change cost,
measured as lines and modules touched per change.

**Decisions.** Code reviews become rubber stamps, hotfixes bypass tracking, and nobody clearly owns
high-risk calls. As pull requests grow larger and more frequent, the attention available per decision
shrinks. Decision latency, the elapsed time from recognizing that a decision is needed to acting on it,
can become a bottleneck in its own right [Gopalsamy 2026c]. *Symptom:* changes stall waiting for
approval, or get approved without being understood. *Early signal:* rising decision latency, falling
review depth relative to pull-request size, or a rising share of pull requests merged without review.

| Where debt hides | CATS control or layer | Early signal | Paired DORA metric |
|---|---|---|---|
| Contracts | **C**: versioned schemas, contract tests | Contract drift | Change failure rate |
| Verification | **A**: specification-based, property, and mutation tests | Verification effectiveness | Deployment frequency |
| Observability | **T**: SLOs, instrumentation in "done", rollback controls | Telemetry coverage, time to detect | Recovery time |
| Coupling | **S**: simplification budget, seams, deletion | Change cost | Lead time |
| Decisions | Ownership layer: named owners, pull-request caps, decision records | Decision latency, review depth, unreviewed share | Lead time |

## 4. The CATS controls

None of the underlying practices in CATS is new. What CATS adds is tying each control to a measurable early
signal and to a concrete rule on how fast to scale change.

### C: Contracts

A contract makes a boundary explicit: an API specification, an event schema, or a data contract that
defines field semantics, ownership, and versioning rules for breaking changes. Contracts tell reviewers,
automated tests, and AI assistants what must remain invariant. Consumer-driven contract tests go further:
each consumer specifies what it relies upon, and the provider's build fails if a change would break that
expectation [Robinson 2006].

- **Minimum practice:** every external interface has a machine-readable, versioned schema in the
  repository, with CI configured to fail on unversioned breaking changes.
- **Signal:** contract drift per 100 changes.
- **In AI-assisted work:** supply the contract explicitly as context to AI assistants, and classify any
  modification to a contract file as high-risk, requiring human approval.

### A: Automated verification

Automated verification tests domain rules rather than merely exercising code paths. Acceptance tests
written from specifications, property-based tests that assert invariants, and mutation testing, which
checks whether test suites detect injected faults [Jia and Harman 2011], measure behavioral rigor rather
than line coverage. Characterization tests lock down existing behavior before risky modifications
[Feathers 2004].

- **Minimum practice:** critical domain rules known by engineers but implicit in code are codified as
  executable tests.
- **Signal:** mutation score on critical behavior, or the share of critical requirements covered by
  automated checks (as a lightweight proxy, the share of code changes merged without test changes).
- **In AI-assisted work:** humans define the invariants; AI assistants generate candidate test cases to
  cover them. Review AI-written tests for what they assert, not merely whether they pass.

### T: Telemetry

Telemetry makes failure visible: structured logs, metrics, and distributed traces tied to user-facing
behavior, backed by service-level objectives (SLOs) and actionable alerts [Beyer et al. 2016], with
instrumentation enforced as part of the definition of "done". Visibility alone is insufficient, however.
The second half of the control is fast recovery: feature flags, canary releases, and reversible
migrations, so that detected failures can be mitigated immediately [Gopalsamy 2026b].

- **Minimum practice:** every change ships with the instrumentation needed to observe failure, and every
  high-risk change ships with a documented rollback procedure that a single on-call engineer can execute
  alone.
- **Signal:** telemetry coverage, time to detect, and recovery time.
- **In AI-assisted work:** verify that AI-generated diffs do not strip, silence, or bypass existing
  logging, metrics, or tracing.

### S: Simplification

Simplification keeps future changes inexpensive. It removes duplication, hidden coupling, and dead code
while establishing seams: deliberate architectural boundaries where an implementation can be swapped
without rewriting neighboring modules [Feathers 2004; Parnas 1972]. Seams enable incremental migration:
building a new path, validating it in parallel, cutting over, and retiring the legacy path [Fowler 2004].
Simplification also reduces the cognitive load placed on reviewers and maintainers, which limits delivery
speed [Gopalsamy 2026d]. Refactoring is the primary mechanism of simplification [Fowler 2018], and it
works best as small, continuous improvements bundled with feature work rather than as isolated cleanup
projects [Gopalsamy 2026a].

- **Minimum practice:** maintain an explicit capacity budget for simplification, scaled to the volume of
  AI-generated code entering the repository.
- **Signal:** change cost, measured as lines and modules touched per change.
- **In AI-assisted work:** use AI assistants to surface duplication and propose modular extractions, but
  keep every refactoring pull request small and independently reviewable.

### The ownership layer

Ownership is the foundation beneath all four controls, not a fifth letter. A named individual owns product
intent, domain behavior, the definition of done, and every high-risk call. The four CATS controls make
those decisions cheaper and better informed; they cannot make the decisions themselves. AI lowers the cost
of generating options, but it does not alter who is accountable for choosing among them.

- **Minimum practice:** every high-risk change has a named owner; oversized pull requests require explicit
  justification; significant architectural or risk trade-offs leave a lightweight decision record.
- **Signal:** decision latency, review depth relative to change size, and the share of changes merged
  without independent human review.

## 5. CATS across the software life cycle

Although CATS originated in refactoring workflows, the same controls apply at every point where change
enters a system.

| Stage | Contracts | Automated verification | Telemetry | Simplification | Ownership |
|---|---|---|---|---|---|
| Requirements and design | Interfaces and data semantics declared before coding | Acceptance criteria written as executable tests | Failure modes and SLOs defined up front | Boundaries chosen to keep changes local | Product and architecture owners named |
| Building features | Changes stay within declared contracts | Tests derived from specifications, not implementation | Instrumentation included in "done" | Leave touched code cleaner than found | Reviewer demonstrates understanding of the change |
| Integration | Consumer-driven contract tests between services | Integration tests at system boundaries | Distributed traces propagated across service calls | Synchronous dependencies minimized | Interface owner approves boundary changes |
| Release | Version bump required on breaking changes | Release gates enforce critical behavioral checks | Canary rollout, feature flags, and rollback ready | Releases kept small and reversible | Release owner makes an explicit go or no-go call |
| Operation | Schemas validated at runtime | Synthetic checks monitor critical paths | Alerts tied to SLO burn rates | Dead paths and stale flags retired promptly | On-call owner empowered to act alone |
| Maintenance and refactoring | Contracts preserved across internal changes | Characterization tests written before edits | Observability kept at baseline levels | Seams, staged migration, and dead-code deletion | Named owner per migration phase |
| Dependency upgrades | Compatibility verified against declared contracts | Full critical-behavior suite executed | Error rates and latency watched after the upgrade | Third-party libraries isolated behind wrappers | Named owner accountable for each dependency |
| Changes by AI agents | Agents receive formal contracts as context | Agent output passes the same CI gates as human code | Agent-authored changes tagged and traceable | Agent diffs kept small and reviewable | A named human approves every agent change |

The final row grows more critical each year. Autonomous agents that open pull requests or modify systems
generate change faster than any human team can inspect manually. The CATS response is neither blind trust
nor blanket prohibition, but parity: holding agent-generated changes to the same contracts, verification
gates, telemetry standards, and ownership rules as human engineers, so that the system's absorption
capacity, rather than the agent's speed, sets the pace of delivery.

CATS also reframes long-term maintenance. A codebase with explicit contracts, behavioral tests,
observability, and clean seams can be evolved safely by humans or AI agents without starting from
scratch. A codebase lacking them invites costly rewrites every time complexity compounds.

## 6. Paired metrics

DORA's four key metrics measure delivery outcomes [Forsgren et al. 2018], which makes them lagging
indicators by design. CATS pairs each DORA outcome with an earlier signal drawn from the controls that
sustain it.

| DORA metric (lagging outcome) | Paired CATS indicator (leading signal) |
|---|---|
| Deployment frequency | Verification effectiveness (mutation score on critical behavior, or share of critical requirements with automated checks; proxy: code changes merged without test changes) |
| Lead time | Decision latency and change cost (lines and modules touched per change) |
| Change failure rate | Contract drift (unversioned breaking schema changes) |
| Recovery time | Telemetry coverage and time to detect |

The signature of accumulating delivery debt is a DORA outcome metric that holds steady or improves while
its paired indicator deteriorates. For example [illustrative], deployment frequency may climb for three
consecutive months while the share of changes merged without tests climbs alongside it: the team is
shipping faster, not safer. Whether these paired indicators reliably lead their DORA outcomes across
organizations is a hypothesis proposed for validation (Section 10).

## 7. Decision rules: scale, hold, or address

Each decision rule evaluates signals against the team's own baseline: by default, the trailing three
months against the preceding six. A shift triggers a rule only when it exceeds normal month-to-month
variation and crosses a practical minimum. These rules are starting heuristics for local calibration, not
universal constants.

| Rule | Trigger | Action |
|---|---|---|
| **R0 · Scale cautiously** | *AR* is steady or rising, and no leading indicator has degraded | Expand AI-assisted delivery incrementally while continuing to monitor the paired indicators |
| **R1 · Hold** | Production (*P*) is rising while the absorption ratio (*AR*) is falling | Pause further AI expansion; use Section 3 to diagnose which control is the bottleneck |
| **R2 · Harden contracts** | Contract drift is rising | Invest in **C** first |
| **R3 · Harden verification** | Verification effectiveness is falling, rework is rising, or escaped defects are rising, while contract drift remains flat | Invest in **A** |
| **R4 · Harden telemetry** | Time to detect or recovery time is rising, or telemetry coverage is falling | Invest in **T** |
| **R5 · Invest in simplification** | Change cost (lines and modules per change) is rising | Invest in **S**, with a simplification budget proportional to the share of code AI writes |
| **R6 · Address decision debt** | Decision latency is rising, review depth is falling as pull requests grow, or unreviewed merges are increasing | Cap pull-request size; require substantive review and lightweight decision records for high-risk changes |

When several rules fire at once, the default order is C → A → T → S: contracts define what to verify,
verification defines what to observe, and simplification lowers the cost of maintaining all three.
Prioritize S earlier when architectural coupling is the main constraint. Address decision debt (R6) in
parallel at all times, because human ownership underpins every control. This order is itself a
hypothesis.

## 8. Getting started

### Path A: measure first (30 days)

Best for teams establishing visibility before changing workflows:

- **Week 1, baseline:** compute *P*, *A*, and *AR* over the trailing six months from version-control merge
  history. Focus on the trend rather than absolute values.
- **Week 2, leading indicators:** add rework rate, contract drift, and decision latency (using pull-request
  review timestamps if available).
- **Week 3, evaluate the rules:** run the Section 7 rules against your baseline and agree as a team on
  what the signals indicate.
- **Week 4, target one control:** select the highest-priority control the rules identify, set a concrete
  target for its indicator, and assign a single owner. Measure again after 30 days.

### Path B: fix first (two weeks)

Best for teams that already know where delivery pain is concentrated:

- **Week 1, boundaries:** review rework rate and review queue time over the past three months. Identify
  the two or three interfaces that break most often, formalize each as a versioned contract with a named
  owner, and enforce schema validation in CI.
- **Week 2, verification, telemetry, and one simplification:** codify critical domain invariants as
  automated tests. Add drift alerts plus a standard feature-flag and rollback template for high-risk
  changes. Remove one hidden dependency as part of a feature already in progress.

Four weeks later, measure *AR* and the leading indicators against your initial baseline. Neither path
requires halting feature delivery.

## 9. Self-check

Answer yes or no for a single team or service. Every "no" points to a control to strengthen. This
self-check has not been validated; use it to structure a team retrospective rather than as a scorecard.

- **Contracts:** does every external interface have a versioned, machine-readable schema in version
  control, with CI failing on breaking changes and documented field semantics and owners?
- **Automated verification:** are core domain rules tested from specifications rather than implementation
  details, do critical paths use property-based or mutation testing, and are AI-generated tests reviewed
  for what they assert?
- **Telemetry:** does "done" include failure-mode instrumentation, do services maintain SLOs with
  actionable alerts, do risky changes ship behind flags with a rollback one person can run, and does the
  team track its time to detect?
- **Simplification:** does the team protect an explicit budget for reducing coupling and dead code, track
  files or modules touched per change, and enforce architectural boundaries?
- **Ownership:** does every high-risk change have a named owner, are oversized pull requests capped or
  explicitly justified, and do major technical trade-offs leave a decision record?

## 10. Limitations and open questions

- **All measures are proxies.** *AR* estimates absorption from observable short-term corrective work; it
  misses silent fixes and defects that never surface as repository rework.
- **Rework attribution is approximate.** Linking corrective commits to the changes that induced them is
  inherently noisy. An initial hand-labelled check of an automated linking rule found substantial
  over-counting in a high-velocity repository; a stricter attribution rule is under evaluation.
- **Thresholds and order are hypotheses.** The default windows, rule triggers, and the C → A → T → S order
  have not yet been validated across diverse engineering organizations.
- **CATS is not an AI detector.** The same absorption strain appears whenever change production outpaces
  verification and review capacity, whether it is driven by AI assistants, rapid hiring, deadline
  pressure, or large migrations.
- **Compare a team only with itself.** Codebases, risk profiles, and workflows vary too widely for
  cross-team *AR* benchmarking to be valid.

### Open questions

1. Do the paired CATS indicators reliably move ahead of their DORA outcomes, and by what typical lead
   time?
2. Which control yields the greatest gain in absorption capacity per unit of engineering effort, and does
   the C → A → T → S order hold in practice?
3. How should a team's simplification budget scale with the share of code authored by AI?
4. What items and weighting would make a validated self-check?

## 11. Relation to existing practice and standards

CATS builds on established software engineering research and is designed to complement existing
frameworks rather than replace them:

- DORA metrics [Forsgren et al. 2018] capture lagging delivery outcomes; CATS supplies the leading signals
  behind them.
- The SPACE framework [Forsgren et al. 2021] broadens developer productivity beyond raw output; CATS
  focuses on one constraint, the system's capacity to absorb change safely.
- Technical debt [Cunningham 1992] explains how design shortcuts raise future modification costs; delivery
  debt extends this lens to the pipeline, observability, and decisions.
- Repository-mining and code-review research [Śliwerski et al. 2005; Sadowski et al. 2018] underlies the
  rework-linking heuristics and review-depth indicators.

CATS also relates to international software and systems engineering standards, which may help
organizations adopt it within existing governance structures: life-cycle processes in ISO/IEC/IEEE 12207,
requirements engineering in ISO/IEC/IEEE 29148, architecture description in ISO/IEC/IEEE 42010, and
software maintenance in ISO/IEC/IEEE 14764. Two open questions merit further work in standards-aligned
settings: which engineering work products must remain explicit and machine-checkable when AI generates
most of the code, and how maintenance can evolve existing artifacts rather than regenerating them.
Policy-as-code [Gopalsamy 2026e] offers one practical way to enforce such work products automatically
within internal developer platforms.

## 12. Measuring it in practice

Teams can apply CATS by hand with a monthly spreadsheet that tracks merged changes, changes reverted or
hotfixed within 14 days, changes merged without test updates, unversioned breaking schema changes, lines
and modules touched per change, and time to first review. It can also be automated with tooling that
reads version-control and CI/CD data. absorption-meter [Gopalsamy 2026f] is one open-source reference
implementation; the CATS practice does not depend on any specific tool.

## AI use

AI tools were used for sentence formation and to organize the structure of
this article. The ideas, the CATS framework, the absorption model and the prior work it builds on are the
author's own, and the author is responsible for the content.

## References

*Peer-reviewed literature and standards*

- [Beyer et al. 2016] B. Beyer, C. Jones, J. Petoff, and N. R. Murphy, eds. *Site Reliability Engineering:
  How Google Runs Production Systems*. O'Reilly Media, 2016.
- [Cunningham 1992] W. Cunningham. The WyCash portfolio management system. *OOPSLA '92 Experience Report*;
  *ACM SIGPLAN OOPS Messenger* 4(2):29–30, 1993.
- [Feathers 2004] M. Feathers. *Working Effectively with Legacy Code*. Prentice Hall, 2004.
- [Forsgren et al. 2018] N. Forsgren, J. Humble, and G. Kim. *Accelerate: The Science of Lean Software and
  DevOps*. IT Revolution, 2018.
- [Forsgren et al. 2021] N. Forsgren, M.-A. Storey, C. Maddila, T. Zimmermann, B. Houck, and J. Butler. The
  SPACE of developer productivity: there's more to it than you think. *ACM Queue* 19(1):20–48, 2021.
- [Fowler 2018] M. Fowler. *Refactoring: Improving the Design of Existing Code*, 2nd ed. Addison-Wesley,
  2018.
- [Jia and Harman 2011] Y. Jia and M. Harman. An analysis and survey of the development of mutation
  testing. *IEEE Transactions on Software Engineering* 37(5):649–678, 2011.
- [Parnas 1972] D. L. Parnas. On the criteria to be used in decomposing systems into modules.
  *Communications of the ACM* 15(12):1053–1058, 1972.
- [Sadowski et al. 2018] C. Sadowski, E. Söderberg, L. Church, M. Sipko, and A. Bacchelli. Modern code
  review: a case study at Google. In *Proc. 40th International Conference on Software Engineering: Software
  Engineering in Practice (ICSE-SEIP)*, pp. 181–190, 2018.
- [Śliwerski et al. 2005] J. Śliwerski, T. Zimmermann, and A. Zeller. When do changes induce fixes? In
  *Proc. 2005 International Workshop on Mining Software Repositories (MSR)*, pp. 1–5, 2005.
- ISO/IEC/IEEE 12207:2017. Systems and software engineering — Software life cycle processes.
- ISO/IEC/IEEE 14764:2022. Software engineering — Software life cycle processes — Maintenance.
- ISO/IEC/IEEE 29148:2018. Systems and software engineering — Life cycle processes — Requirements
  engineering.
- ISO/IEC/IEEE 42010:2022. Software, systems and enterprise — Architecture description.

*Author's related work*

- [Gopalsamy 2026a] L. P. Gopalsamy. AI-accelerated delivery needs refactoring guardrails. *Medium*,
  February 2026.
- [Gopalsamy 2026b] L. P. Gopalsamy. When AI writes more code, safety becomes the bottleneck: a refactoring
  playbook. *IEEE Computer Society Tech News*, July 2026.
- [Gopalsamy 2026c] L. P. Gopalsamy. Decision latency as a first-class performance metric in AI-native
  engineering organizations. *Journal of Information Systems Engineering and Management* 11(2s), 2026.
  doi:10.52783/jisem.v11i2s.14423
- [Gopalsamy 2026d] L. P. Gopalsamy. Cognitive load as a first-class constraint in enterprise platform
  engineering. *International Journal of Computational and Experimental Science and Engineering* 12(1),
  2026. doi:10.22399/ijcesen.4968
- [Gopalsamy 2026e] L. P. Gopalsamy. Policy-as-code for AI risk governance: translating AI risk frameworks
  into platform guardrails. *Journal of Computational Analysis and Applications* 35(3), 2026.
- [Gopalsamy 2026f] L. P. Gopalsamy. *absorption-meter* (software). Zenodo, 2026.
  doi:10.5281/zenodo.24521870

*Practitioner and grey literature*

- [DORA 2024] Google Cloud DORA. *Accelerate State of DevOps Report 2024*. Google Cloud, 2024.
- [Fowler 2004] M. Fowler. Strangler fig application. martinfowler.com, June 2004.
- [Robinson 2006] I. Robinson. Consumer-driven contracts: a service evolution pattern. martinfowler.com,
  June 2006.

## Version history

| Version | Date | Changes |
|---|---|---|
| 1.0 | December 2026 | First public release. Generalizes CATS from refactoring guardrails [Gopalsamy 2026a, 2026b] to a life-cycle engineering practice |
