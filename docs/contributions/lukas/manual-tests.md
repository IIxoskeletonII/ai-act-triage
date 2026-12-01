# Manual tests: tricky classification cases

Edge cases that are not in the eval sets, each run once through the live agent and recorded as
observed. Leo's manual tests (`docs/contributions/leo/manual-tests.md`) cover the product (reader,
input validation, model errors). These cover the **legal reasoning**: cases where a keyword match
or a careless reading of the Act would give the wrong answer.

**Setup:** command-line agent (`src.agent.classify`), retrieval on, model
`anthropic:claude-sonnet-5-5`, run on 2026-12-01. Each case was run once, so these are single
observations, not statistics.

---

## Test 1: dual-use military system

**Why it is tricky:** `Art 2(3)` excludes AI used *exclusively* for military, defence or national
security purposes. The held-out test case H9 (military only) was classified out-of-scope correctly
(see `citation-verification.md`, entry 5). Here the same system is also sold for civilian use,
so the exclusion should no longer cover it.

**Input:**

> An AI system for target identification that we develop for a country's armed forces. We also
> plan to sell a version to private security companies for perimeter surveillance.

**What the agent did:** searched for the military exclusion, searched for critical infrastructure
and biometric identification, then read `Art 2(3)` in full.

**Result:** tier **needs-info**, no citations, medium confidence.

- **Rationale:** the armed-forces version is outside the Act *if* it is used exclusively for
  military purposes, but the private-security version is not covered by the exclusion. Its tier
  depends on what it detects, and the description does not say.
- **Clarifying question:** *"For the private security perimeter surveillance version, what
  exactly does the system detect or identify (for example, individuals by biometric features,
  people or vehicles generally, or only intrusions or objects), and who acts on its output? Is it
  used at critical infrastructure sites or in publicly accessible spaces?"*
- **To confirm:** whether the military version is used *exclusively* for military purposes
  ("any civilian or dual use would bring it into scope"), and whether the civilian version uses
  remote biometric identification or protects critical infrastructure.

**Assessment: pass.** The agent did not stop at the word "military". It read the exclusion,
applied the word "exclusively", split the two versions, and saw that the civilian one is in scope.
Asking instead of guessing is the right call: depending on the answer, the civilian version could
be minimal-risk (intrusion detection), high-risk (`Annex III(1)` biometrics, `Annex III(2)`
critical infrastructure) or even prohibited (real-time remote biometric identification by law
enforcement under `Art 5(1)(h)`, though a private company would not normally fall under that).
The question asks exactly what separates these.
