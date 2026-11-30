# Member C / Leo — results and limitations

## Main finding

The prototype’s defensible contribution is an inspectable first-pass assessment: it asks for missing facts, exposes the statutory passage and organises next steps. Our recorded experiments do not establish that retrieval improves the risk label, and the tool does not provide launch approval.

## What the existing evaluation shows

| Recorded benchmark | Full passes | Interpretation |
| --- | --- | --- |
| Keyword baseline, 20-case v2 development set | 9/20 | Combined expected-tier and expected-citation check |
| Current RAG agent, same development set | 20/20 | Development outcome after system revisions |
| RAG agent, separate 12-case test set | 12/12 | Small held-out project benchmark |
| No-retrieval agent, same separate test set | 12/12 | No measured retrieval advantage on these cases |

These are **previously committed team results, not experiments rerun on 30 November**. Development and test results must remain separate. A citation can match the expected ID without establishing that every proposed obligation is correctly scoped.

The older Sonnet/Haiku comparison likewise showed 18/20 correct tiers for all four configurations; its 16/20 versus 18/20 full-pass difference involved citations as well as labels. Equal totals did not imply identical failure sets. Model prior knowledge is a plausible explanation for strong no-retrieval performance, not a demonstrated training-data effect.

Source: [results summary and linked evaluation artifacts](../../results-summary.md).

## Fresh product checks on 30 November

The [product test record](manual-tests.md) gives execution context, inputs, expected versus observed behavior and reproduction steps. Tests used the actual Flask routes and committed statutory data at `9b8e2820d58f6dbb495175e6639af6abc10939cb`, in process with no classifier or retrieval mocks. They were API checks, not browser tests.

| Test | Observed outcome | Evidence boundary |
| --- | --- | --- |
| 8: statutory map and reader | PASS, 11/11 assertions; 113 articles, 13 annexes; exact highlighted-text match for Art 6(2) and Annex III(4)(a); unknown ID rejected | Two selected passages; does not establish model citation relevance |
| 9: input validation | FAIL, 24/30 assertions; wrong JSON container or numeric fields produce 500 on both routes, rather than 400 | Direct API robustness; not demonstrated through the browser form |
| 10: unavailable model configuration | PASS, 12/12 assertions; status reports missing setup and both routes return 503 without a tier | No key and missing packages; does not validate configured model execution |

The aggregate is 47 passed and six failed assertions across three functional scenarios. It is a diagnostic count, not a legal-accuracy measure. No new model-generated verdicts were produced. Live classification, retrieval, the clarification loop, streaming output and browser interaction remain untested in this session because the API key and optional dependencies are unavailable.

## Limitations that affect the conclusion

- The benchmark sets are small; development cases informed system changes, and passage-gold cases overlap with development examples. Independent expert validation is not established.
- Existence of a provision ID is weaker than relevance of the passage or correctness of an obligation. The prior critic evaluation had two accepted defects among four flags; recall was not measured.
- Freely generated obligations may vary between runs. The evidence does not establish an exhaustive checklist or repeated-run stability.
- Today’s API checks establish selected deterministic behaviors and a reproducible validation defect. They do not establish legal accuracy, user time savings or deployment readiness.

Source: [limitations and future work](../../limitations-and-future-work.md), including links to the historical critic and passage evaluations.

## Priorities

1. Validate JSON container and field types before string operations, return controlled 400 JSON errors, and rerun Test 9. This document records the defect; it does not fix production code.
2. Install the declared dependencies, build the index and configure server-side credentials. Then run and record real classification and clarification scenarios, citation relevance, obligation scope and the browser workflow.
3. Use reviewed obligation templates and a larger independently labelled test set, with separate metrics for tiers, citations, scope, completeness and repeated-run consistency.
4. Evaluate a shared hosted prototype with product managers against a simpler comparison, measuring task completion and unsupported conclusions as well as time.

The evidence supports continuing to develop the tool as review assistance, while making both the observed failures and the untested capabilities visible.
