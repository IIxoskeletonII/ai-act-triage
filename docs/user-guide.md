# User guide

AI Act Triage gives a first-pass reading of how the EU AI Act applies to an AI feature. You describe the feature in plain English and the tool tells you which risk tier it probably falls into, which articles of the Act that rests on (quoted from the real text), which facts in your description led there, and what you would need to do next.

It is meant for product managers and other non-lawyers who want a starting point before talking to legal. It is not legal advice, and anything marked prohibited or high-risk should be checked by a qualified reviewer.

## Contents

1. How to use it
2. What each part of the answer means
3. A worked example
4. Limits and when to ask a lawyer
## 1. How to use it

Start the app (see the Quick start in the README) and open http://127.0.0.1:5000.

**Describe the feature.** Write a few sentences about what the AI does, who uses it and what happens with its output. You can also click one of the demo cases to see how the tool behaves on a known example.

**Answer the question, if there is one.** If your description doesn't say enough to decide the tier, the tool asks one clarifying question before it classifies. This usually happens when it's unclear how the output is used or who acts on it. Answer it in the box that appears. For the CV summariser demo there are two example answers you can click, and they lead to different tiers.

**Wait while it reads the Act.** While the agent works, the page shows each search it runs and each article it opens. The matching cell lights up on the map of the Act (113 articles and 13 annexes). This takes a few seconds, and up to a minute on the first run while the search index loads.

**Read the assessment.** Section 2 below explains each part.

**Share it.** "Export assessment" prints a one-page memo you can save as PDF, and "Copy as text" copies the same content to the clipboard. Both are marked as a first-pass, AI-generated triage and not legal advice.

![The clarifying question](screenshots/question.png)
## 2. What each part of the answer means

**Tier.** Where the feature falls under the Act:

| Tier | What it means | Typical provision |
|------|---------------|-------------------|
| prohibited | a banned practice, cannot be placed on the EU market | Art 5(1) |
| high-risk | allowed, but with strict obligations before launch | Art 6(2) + Annex III |
| limited-risk | transparency duties, e.g. telling users they talk to an AI | Art 50 |
| minimal-risk | no specific obligations | Art 6(3), Art 4 |
| out-of-scope | the Act does not apply | Art 2 |
| needs-info | not enough information, the tool asks one question first | none |

**Confidence and rationale.** A short explanation of why the tool chose this tier, with a confidence level (low, medium or high). Next to it there's a note on what a simple keyword baseline would have said. This shows where reading the description properly makes a difference.

**What in your description led to this.** The facts from your text that the decision rests on. Facts that came from your answer to the clarifying question are marked, so you can see what your answer changed.

**What you still need to confirm.** Points the description doesn't settle and that could change the result. Each has a shortcut to answer it and reassess.

**The law behind it.** Every provision the tool cites, quoted word for word from the Regulation. Click one to open the full article with the cited point highlighted. The code checks every citation against the real text of the Act, so the tool can't cite an article that doesn't exist.

**Your next steps.** The obligations that follow from the tier, as a checklist. Each one is linked to the provision that imposes it.

![The law behind the verdict and the next steps](screenshots/law-and-steps.png)
## 3. A worked example

The CV summariser demo shows why the clarifying question matters.

**Description:** "We use AI to summarise job applications."

The tool doesn't classify straight away. Recruitment is listed in Annex III, so the system could be high-risk, but that depends on how the summaries are used. It asks:

> How is the summary output used in your hiring process, and who acts on it?

**Answer A:** "A recruiter reads every application in full alongside the summary, and the AI does not rank, score or filter candidates."

Result: **minimal-risk** (medium confidence), citing Annex III(4)(a) and Art 6(3). The system is in a high-risk area, but it only does a preparatory task and doesn't influence the hiring decision, so the Art 6(3) derogation applies. Next steps: make sure staff have enough AI literacy (Art 4), and document why you consider the system not high-risk (Art 6(4)).

**Answer B:** "The system also ranks candidates and only the top ten are reviewed by a recruiter."

Result: **high-risk** (high confidence), citing Art 6(2) and Annex III(4)(a). Ranking decides who the recruiter sees, so it materially affects the outcome and the derogation doesn't apply. Next steps include a risk management system (Art 9), data quality requirements (Art 10), technical documentation (Art 11), logging, transparency to deployers and human oversight.

Same product, one extra sentence, and the result moves two tiers. That's why the tool asks before it answers.

## 4. Limits and when to ask a lawyer

- This is a first-pass triage. Anything marked prohibited or high-risk should be reviewed by a qualified person.
- The result is only as good as the description. If something important is missing, the tier can be wrong.
- The model can name the right tier from memory. The value of the tool is that you can check the exact text it relies on, so read the cited provisions rather than trusting the label alone.
- Our test sets are small (20 development cases, 12 held-out cases), so the accuracy numbers are not a guarantee for every kind of product.
