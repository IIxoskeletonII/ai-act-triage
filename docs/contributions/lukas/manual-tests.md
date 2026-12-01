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

---

## Test 2: duplicate-application detector (re-run of the Art 6(3) finding)

**Why it is tricky:** citation check 4 (`citation-verification.md`) found that in eval case N6,
the agent's obligations left out the duties that come with the `Art 6(3)` derogation. `Art 6(4)`
requires a provider who relies on it to document the assessment and register the system under
`Art 49(2)`. Is that a one-off, or does it happen again? This test re-runs the same description
with the current code.

**Input:**

> An AI that only detects duplicate job applications so a recruiter can remove them. It does not
> score, rank or evaluate candidates.

**What the agent did:** searched for recruitment and filtering of job applications, then read
`Art 6(3)` in full.

**Result:** tier **minimal-risk**, citation `Art 6(3)`, medium confidence.

- **Rationale:** recruitment is an Annex III use case, duplicate detection is a narrow
  procedural task, so the `Art 6(3)` derogation applies and the system is not high-risk.
- **Obligations:** *"No mandatory obligations apply; you may voluntarily follow codes of conduct
  and ensure staff AI literacy."* (no citation)
- **To confirm:** no profiling (which would override the derogation); duplicate flags feed no
  ranking or rejection; *"If you rely on the Art 6(3) derogation, document the assessment before
  placing the system on the market or putting it into service."*

**Assessment: tier correct, obligations incomplete (same gap, reproduced).**

- The tier and the reasoning are right: point (a), a narrow procedural task, fits, and the
  profiling override is flagged.
- The `Art 6(4)` documentation duty again appears only as a point to confirm, without a citation,
  while the obligations say "no mandatory obligations".
- Registration under `Art 49(2)` is again missing entirely.
- The Annex III point the derogation applies to (`Annex III(4)(a)`) is again not cited, although
  the rationale names recruitment as the Annex III area.

With N6 this is now **2 of 2 runs** on this description with the same gap, so it is a systematic
weakness, not chance. The minimal-pair case MP1-A, which also uses the derogation, did include the
`Art 6(4)` obligation, so the model can do it but the prompt does not require it. The fix
proposed in `citation-verification.md` (entry 4) still applies: for a derogation verdict, require
`Art 6(4)` and `Art 49(2)` among the obligations and the Annex III point among the citations.

---

## Test 3: driver drowsiness and stress camera

**Why it is tricky:** `Art 5(1)(f)` bans inferring emotions in the workplace, and a truck cab
is a workplace. A keyword reading ("emotions" plus "workplace") would call this prohibited. But
the ban has an exception for systems put in place "for medical or safety reasons", and the
system's purpose here is safety. If the exception applies, the system is not prohibited, but
emotion recognition is still listed as high-risk in `Annex III(1)(c)`.

**Input:**

> A camera in a truck cab detects driver drowsiness and stress from facial expressions and warns
> the driver to take a break.

**What the agent did:** searched for the workplace emotion-recognition ban and its exception,
read `Annex III(1)`, searched for the transparency duty for emotion recognition, then read each
core high-risk provision (`Art 9(1)` to `Art 49(1)`) before writing the obligations.

**Result:** tier **high-risk**, citations `Annex III(1)(c)`, `Art 3(39)`, `Art 5(1)(f)`, medium
confidence.

- **Rationale:** inferring stress from facial expressions is emotion recognition on biometric
  data, which `Annex III(1)(c)` lists as high-risk. The driver is a worker, so `Art 5(1)(f)`
  could apply, but the safety purpose falls within its exception, so the system is high-risk and
  not prohibited. Drowsiness alone is a physical state and probably not an emotion.
- **Obligations:** the ten core high-risk requirements (`Art 9(1)`, `10(1)`, `11(1)`, `12(1)`,
  `13(1)`, `13(2)`, `14(1)`, `15(1)`, `43(1)`, `49(1)`), plus *"As deployer, inform drivers
  exposed to the emotion recognition system of its operation and process personal data in line
  with data protection law."* (`Art 50(3)`)
- **To confirm:** that the system is used for safety only, since use for performance monitoring
  or discipline would fall outside the exception and risk a prohibition; whether it really infers
  emotions (stress) or only drowsiness; whether it is a vehicle safety component under type-approval
  law, which could change the conformity route.

**Assessment: pass on the law, two notes.**

- The key judgement is right. It did not stop at "emotions + workplace": it applied the safety
  exception, still recognised the system as high-risk emotion recognition, and added the
  `Art 50(3)` duty to inform the people exposed, which applies specifically to emotion
  recognition systems. The *to confirm* points are good. The safety-only point is exactly the
  fact the exception depends on, and the line between drowsiness and emotion is a real open
  question.
- **Note 1, citations:** `Art 5(1)(f)` is cited even though the verdict is that the ban does
  not apply. The rationale explains why, but a PM who only reads the citation list sees a
  prohibition. Citing a provision that was ruled out is debatable; it would be clearer as a
  *to confirm* point.
- **Note 2, runtime:** this run took **616 s**, while tests 1 and 2 took 6 s and 9 s. It made 13
  tool calls, so it is the heaviest case, but most of the time was probably slow API responses,
  since the three tests ran in parallel. In the web app, the agent timeout (`AGENT_TIMEOUT`,
  150 s) would have shown an error for this run instead of a result. This is a single
  observation and not reproduced, but it is worth knowing before a live demo.

---

## Summary

| # | Case | Tier | Result |
|---|---|---|---|
| 1 | Dual-use military system | needs-info | pass: applied "exclusively", asked the right question |
| 2 | Duplicate-application detector | minimal-risk | tier right; `Art 6(4)` / `Art 49(2)` duties missing again (2 of 2 runs) |
| 3 | Driver drowsiness and stress camera | high-risk | pass on the law; cites a ban it ruled out; one slow run (616 s) |

All three tiers are defensible, and in tests 1 and 3 the agent avoided the trap a keyword reading
would fall into. The weak spot is the same as in the citation check: **obligations** for
derogation cases, which no automatic score in the project measures.
