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
## Test 2 — emotion detection in online classes

**Input:** "An app that uses the webcam to detect students' emotions during online classes and reports to the teacher who is bored or stressed."

**Clarifying question:** none, it classified straight away.

**Verdict:** prohibited, high confidence.

- Basis: Art 5(1)(f), Art 3(39)
- Rationale: the app infers students' emotions (boredom, stress) from webcam data in an education setting, which Art 5(1)(f) prohibits. The only exception is for medical or safety reasons, and a teacher monitoring engagement is neither.
- Facts it used: webcam detects students' emotions during online classes; it reports to the teacher who is bored or stressed; it is used in an education setting.
- Still to confirm: that the system is not intended for a genuine medical or safety purpose.
- Next step: do not launch as described (Art 5(1)(f)).
- Check: both cited ids are real provisions; 5 provisions retrieved, 1 read in full, 4.9 s.
- The keyword baseline gave the same label, but none of the explanation or next steps.

**My view:** correct. It also quoted the Art 3(39) definition of an emotion recognition system, which shows why the app counts as one.
## Test 3 — AI loan approval at a bank

**Input:** "A bank uses AI to decide whether to approve personal loans based on applicants' financial history."

**Clarifying question:** none.

**Verdict:** high-risk, high confidence.

- Basis: Annex III(5)(b), Art 6(2)
- Rationale: evaluating the creditworthiness of natural persons is listed in Annex III point 5(b), so the system is high-risk. The exception in that point is for fraud detection, and it does not apply because the purpose here is loan approval.
- Facts it used: the bank uses AI to decide whether to approve personal loans; the decision is based on applicants' financial history; applicants are natural persons.
- Still to confirm: that it assesses creditworthiness and is not only for fraud detection; whether the bank built the system (provider) or bought it (deployer); whether a different conformity route applies under financial-services rules.
- Next steps: 10 obligations, from a risk management system (Art 9(1)) to EU database registration (Art 49(1)), including data quality, technical documentation, logging, transparency, human oversight, accuracy and conformity assessment.
- Check: 16 provisions retrieved, 12 read in full, 11 s.
- A keyword baseline would have said Out of scope.

**My view:** correct. Credit scoring is one of the standard high-risk examples, and it was good that it checked the fraud-detection exception instead of ignoring it.
## Test 4 — AI exam proctoring

**Input:** "An online exam platform that uses AI to watch students through the camera and flag possible cheating."

**Clarifying question:** none.

**Verdict:** high-risk, high confidence.

- Basis: Art 6(2), Annex III(3)(d)
- Rationale: monitoring students during tests to detect prohibited behaviour is listed in Annex III(3)(d), so the system is high-risk under Art 6(2). The Art 6(3) derogation is not relied on.
- Facts it used: an online exam platform uses AI to watch students through the camera; it flags possible cheating during exams.
- Still to confirm: that the system does not infer students' emotions (which would make it prohibited under Art 5(1)(f)); that it is used in educational or vocational training institutions; that a human reviews the flags.
- Next steps: the same 10 high-risk obligations as Test 3 (Art 9(1) to Art 49(1)).
- Check: 19 provisions retrieved, 14 read in full, 14 s.
- A keyword baseline would have said Limited-risk.

**My view:** correct. The most interesting part is the first open point: the same camera setup becomes prohibited if it starts reading emotions, which connects directly to Test 2.
## Test 5 — AI-generated marketing videos

**Input:** "A marketing tool that generates realistic videos of people saying our ad script."

**Clarifying question:** none.

**Verdict:** limited-risk, medium confidence.

- Basis: Art 50(2), Art 50(4), Art 3(60)
- Rationale: the tool generates synthetic video, so the Art 50 transparency rules apply. Realistic videos of people could be deep fakes, in which case the provider must mark the outputs as AI-generated and the deployer must disclose it. Marketing is not an Annex III area, so it is not high-risk.
- Facts it used: the tool generates realistic videos of people; the people say the company's ad script; the use is marketing.
- Still to confirm: whether the videos show real, identifiable people (which decides if they are deep fakes); whether we are the provider, the deployer or both; whether the content is an evidently creative or fictional work; whether we have consent to use anyone's likeness (a matter for other laws, not the AI Act).
- Next steps: as provider, mark outputs in a machine-readable way (Art 50(2)); as deployer, disclose that deep fake content is AI-generated (Art 50(4)).
- Check: all 3 cited ids are real provisions; 5 provisions retrieved, 2 read in full, 7 s.
- A keyword baseline would have said Prohibited.

**My view:** correct, and medium confidence makes sense because the answer depends on details the description does not give. It also correctly noted that consent is outside the AI Act.

## Summary

| Test | Feature | Tool's tier | Keyword baseline | Looks right? |
|------|---------|-------------|------------------|--------------|
| 1 | CV summariser (after answer) | high-risk | out of scope | yes |
| 2 | emotion detection in classes | prohibited | prohibited | yes |
| 3 | AI loan approval | high-risk | out of scope | yes |
| 4 | AI exam proctoring | high-risk | limited-risk | yes |
| 5 | AI marketing videos | limited-risk | prohibited | yes |

All five tiers look right, and every citation passed the check against the Act. The keyword baseline got only one of the five right. The tool asked a clarifying question only in Test 1, where the description really was ambiguous; the other four were clear enough to classify directly, which is the behaviour we want.
