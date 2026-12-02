# Section summary: How we built it (Lukas, Member B)

My part of the project: the methodology documentation, the citation testing, and the three
"How we built it" slides (architecture, methods, evaluation).

## What I contributed

| File | What it is |
|---|---|
| `docs/methodology.md` | How the system works, in four sections: overview and why one agent; retrieval over the Act; the typed verdict and the citation guardrail; the clarifying question, obligations and the critic |
| `docs/contributions/lukas/citation-verification.md` | Five citations the tool produced, each checked with Eliya against the official text on EUR-Lex |
| `docs/contributions/lukas/manual-tests.md` | Three tricky classification cases run through the live agent and recorded as observed |

## How we built it, in short

- **One agent, two tools.** The agent reads the description as data and decides itself when to
  search the Act (`search_ai_act`: dense + BM25 hybrid search, fused by reciprocal rank fusion,
  over 1,246 provisions with real citation ids) and when to read a provision in full
  (`get_provision`).
- **A typed verdict.** Tier, key facts, citations, obligations and points to confirm come back
  as a checked object, not free text, so code can score and verify every field.
- **Two checks.** A code guardrail rejects any cited id that is not a real provision. An
  independent critic model, given only the cited text, judges whether each obligation says what
  the law says. It is advisory (precision 2/4 = 50%), but its true flags led to a real prompt
  fix.
- **Why not more agents:** one agent already scores 20/20 on the dev set and 12/12 on the
  held-out test. Extra agents would add cost, latency and failure modes, not accuracy.

## What my testing found

**Citation verification (5 citations, one per tier):**
- text matches EUR-Lex: 5/5, so the ingestion pipeline does not alter the law;
- right provision: 5/5;
- claim fully supported: 4/5.

**Manual tests (3 edge cases):**
- the agent avoided the keyword trap in both cases built around one: the dual-use military
  system, and the emotion camera covered by the safety exception;
- one weakness reproduced across runs.

**The finding:** when a system is minimal-risk because of the `Art 6(3)` derogation, the
obligations leave out the `Art 6(4)` duties: document the assessment and register the system
(`Art 49(2)`). It happened in 2 of 2 runs on the same case, while a similar case (MP1-A) got it
right, so the prompt allows it but does not require it. Every automatic check passes this case,
because the tier and the citation are right. A one-line rule for derogation verdicts would fix it.

**What this means for the thesis:** the label is the easy part. The tier was defensible in every
case I checked. Where the tool falls short is in what comes *after* the label, the obligations,
and that is also the part our automatic scores do not measure.

## Other observations for the team

- The README says Python 3.10+, but `pydantic-ai-slim==2.71.0` needs **3.11+**. On Windows on
  ARM, chromadb only installs with an x64 Python.
- `docs/ARCHITECTURE.md` still describes the earlier 24-provision keyword search.
- One manual test run took 616 s, longer than the web app's 150 s agent timeout. It is a single
  observation, but worth checking before the live demo.
