# Kamila — manual tests

Run locally (http://127.0.0.1:5000, model anthropic:claude-sonnet-5-5). For each test I typed a feature description into the app, answered the clarifying question if there was one, and wrote down the result. The last line of each test is my own view on whether the result looks right.

## Test 1 — CV summariser (clarifying question)

**Input:** "We use AI to summarise job applications."

**What happened first:** the tool did not classify straight away. It returned Needs info and asked: "How is the summary output used in your hiring process, and who acts on it?" It explained that a summary that only helps a recruiter could fall under the Art 6(3) derogation, while one used to rank or filter candidates would not.

**My answer:** "The system also ranks candidates and only the top ten are reviewed by a recruiter."

**Final verdict:** high-risk, high confidence. The header showed "Updated by your answer: Needs info → High-risk".

- Basis: Annex III(4)(a), Art 6(2)
- Rationale: the ranking decides who a recruiter sees, which is recruitment and selection of natural persons (an Annex III area). The recruiter's review of the top ten does not remove it from scope, because the ranking filters out everyone else.
- Facts it used: the system summarises job applications (from the description); it ranks candidates and only the top ten are reviewed (both marked "from your answer").
- Still to confirm: whether we are the provider or the deployer, and whether the system is used in the EU.
- Next steps: 10 obligations, including a risk management system (Art 9(1)), data quality (Art 10(1)), technical documentation (Art 11(1)), logging (Art 12(1)), transparency to deployers (Art 13(1), 13(2)), human oversight (Art 14(1)), accuracy and robustness (Art 15(1)), conformity assessment (Art 43(2)) and EU database registration (Art 49(1)).
- Check: all 12 cited ids are real provisions of the Act; 16 provisions retrieved, 12 read in full, 12.5 s.
- A keyword baseline would have said Out of scope.

**My view:** correct. The question was the right one to ask, and my answer clearly moved the result, which is exactly the behaviour the project is built around.
