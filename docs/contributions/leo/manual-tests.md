# Leo — product checks

## Execution context

Executed on 30 November 2026 at 13:38 UTC (14:38 Rome), using Python 3.10.2 and production code/statutory data at commit `9b8e2820d58f6dbb495175e6639af6abc10939cb`.

These are **in-process API checks with Flask’s test client**, not browser usability tests or a fresh model benchmark. Requests reach the real Flask routes; no classifier, retriever, response or statutory data was mocked. A listening web server could not be started in this execution environment.

There is no `ANTHROPIC_API_KEY`, `pydantic_ai` or `chromadb` in this environment; retrieval warm-up fails. Live classification, retrieval ranking, clarification-driven verdict changes, model streaming and front-end workflows were **not tested**. Existing benchmark scores remain earlier team results.

## Test 8 — statutory map and provision reader

**Purpose:** check source fidelity, containing-article context and rejection of unknown citations.

**Method:** request `/api/act`; count articles and annexes. Request `/api/provision` for `Art 6(2)` and `Annex III(4)(a)`; compare the joined lines marked `cited` exactly with the corresponding committed source chunk and verify the root. Request `Art 999(1)`.

| Check | Expected | Observed |
| --- | --- | --- |
| Act outline status | 200 | 200 |
| Outline coverage | 113 articles, 13 annexes | 113 articles, 13 annexes |
| Art 6(2) reader | 200; root Art 6 | 200; root Art 6 |
| Art 6(2) highlighted text | Exact source-chunk match | Exact match |
| Annex III(4)(a) reader | 200; root Annex III | 200; root Annex III |
| Annex III(4)(a) highlighted text | Exact source-chunk match | Exact match |
| Unknown provision | 404 and explicit error | 404; `{"error":"No provision with that id."}` |

**Outcome: PASS, 11/11 assertions.** This verifies the reader for two selected provisions and outline coverage; it does not verify a model’s choice of citation or its legal interpretation.

**Reproduce from the repository root:**

```python
import app
c = app.app.test_client()
r = c.get("/api/act")
assert r.status_code == 200
items = [i for ch in r.get_json()["chapters"] for i in ch["items"]]
assert sum(i["id"].startswith("Art ") for i in items) == 113
assert sum(i["id"].startswith("Annex ") for i in items) == 13
for cid in ("Art 6(2)", "Annex III(4)(a)"):
    r = c.get("/api/provision", query_string={"id": cid})
    assert r.status_code == 200
    d = r.get_json()
    assert d["root"] == app._root(cid)
    text = "\n".join(line["text"] for line in d["lines"] if line["cited"])
    assert text == app._chunks()[0][cid]["text"]
r = c.get("/api/provision", query_string={"id": "Art 999(1)"})
assert r.status_code == 404
assert r.get_json() == {"error": "No provision with that id."}
```

## Test 9 — assessment input validation

**Purpose:** check that invalid descriptions and clarification answers are rejected before a model call, including direct API requests that bypass browser controls.

**Method:** send the following payloads to both `/classify` and `/api/assess`, recording status and, for the first six rows, the exact JSON error message. Results below are per route.

| Input | Expected status | Observed status | Observed message |
| --- | --- | --- | --- |
| Empty description | 400 | 400 | Describe the feature first. |
| Whitespace-only description | 400 | 400 | Describe the feature first. |
| 4,001-character description | 400 | 400 | Keep the description under 4000 characters. |
| 2,001-character clarification | 400 | 400 | Keep the answer under 2000 characters. |
| 4,000-character description | Accepted by validation; 503 without key | 503 | Set ANTHROPIC_API_KEY in .env or the shell, then restart the app. |
| 2,000-character clarification | Accepted by validation; 503 without key | 503 | Same missing-key message |
| Nonempty JSON array: `["not an object"]` | 400 | **500** | HTML server error |
| Numeric description: `{"description":123}` | 400 | **500** | HTML server error |
| Numeric clarification: `{"description":"A chatbot.","clarification":123}` | 400 | **500** | HTML server error |

**Outcome: FAIL, 24/30 assertions passed.** Six failures are the three wrong-type cases on each route. Empty and excessive-length strings are handled correctly, and the exact character limits reach the missing-key check. This does not demonstrate successful classification at those limits.

**Defect:** `_read_input` assumes an object with string-valued fields. A list raises `AttributeError` at `.get`; a nonzero integer field raises `AttributeError` at `.strip`. Both assessment routes therefore return 500 instead of a controlled client error. This is an API robustness finding; occurrence through the normal browser form was not tested.

**Suggested follow-up:** validate the JSON container and field types before calling `.get` or `.strip`; return a consistent JSON error with HTTP 400. This finding is documented here; production code has not been changed.

**Minimal reproducer (run once for each payload):**

```python
import app
c = app.app.test_client()
for route in ("/classify", "/api/assess"):
    for payload in (["not an object"], {"description": 123},
                    {"description": "A chatbot.", "clarification": 123}):
        response = c.post(route, json=payload)
        print(route, payload, response.status_code)
        # Observed: 500 for all six requests; expected: 400.
```

## Test 10 — missing-model and retrieval-unavailable behavior

**Purpose:** verify that an unconfigured installation reports its status and refuses assessment without fabricating a verdict.

**Method:** wait for startup to settle, GET `/api/status`, then POST a valid CV-ranking description to both assessment routes in the unchanged missing-key environment.

| Check | Expected | Observed |
| --- | --- | --- |
| Status endpoint | 200 | 200 |
| Key configured | false | false |
| Retrieval ready | false | false |
| Loading settled | true | `loading:false` |
| Retrieval diagnostic | Explicit failure | `ModuleNotFoundError: No module named chromadb` (module name quoted in actual Python error) |
| Agent diagnostic | Nonempty error | Nonempty error; agent dependency unavailable |
| Valid request to `/classify` | 503; no tier | 503; no tier |
| Valid request to `/api/assess` | 503; no tier | 503; no tier |
| Both error bodies | Missing-key remediation | `{"error":"Set ANTHROPIC_API_KEY in .env or the shell, then restart the app."}` |

**Outcome: PASS for the unavailable-configuration scenario, 12/12 assertions.** This confirms an explicit refusal and no invented assessment. It does not validate the configured application, the missing-index-only case with a valid key, network failures, API timeouts or browser error presentation. Setting a key alone would not repair the missing dependencies and index in this installation.

**Reproduce in an environment with no Anthropic key and missing optional agent/retrieval packages:**

```python
import app
app._ready.wait(10)
c = app.app.test_client()
r = c.get("/api/status")
s = r.get_json()
assert r.status_code == 200
assert s["key"] is False and s["ready"] is False
assert s["loading"] is False
assert "chromadb" in s["index_error"] and s["agent_error"]
for route in ("/classify", "/api/assess"):
    r = c.post(route, json={"description": "A tool that screens and ranks job applicants CVs."})
    assert r.status_code == 503
    assert r.get_json() == {"error": "Set ANTHROPIC_API_KEY in .env or the shell, then restart the app."}
    assert "tier" not in r.get_json()
```

## Coverage and follow-up

Three functional scenarios were executed, with **53 assertions: 47 passed and six failed**. The six failures are the wrong-type input variants in Test 9. This is a diagnostic check count, not an accuracy estimate or 53 independent user scenarios. No new legal-classification score is claimed.

Next: correct the input-type validation, rerun its reproducer, then use a fully configured app for live classification, the clarification loop, citation relevance, generated obligation scope and browser workflow checks.
