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
