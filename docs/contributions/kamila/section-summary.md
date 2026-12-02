# Section summary: what the tool does and related work

Presented by Kamila.

## What the tool does

AI Act Triage takes a plain-English description of an AI feature and gives a first-pass reading of how the EU AI Act applies: the risk tier, the facts in the description that led there, the provisions behind it quoted from the real text, the obligations that follow, and what still needs confirming. If the description doesn't settle the tier, it asks one clarifying question first.

The example I use is the CV summariser. "We use AI to summarise job applications" gets a question back. If a recruiter reads every application, the result is minimal-risk under Art 6(3). If the AI ranks candidates and only the top ten are reviewed, it is high-risk under Annex III(4)(a). One sentence moves the result two tiers, and that's why the tool asks before it answers.

## Related work

I compared three existing tools: the Future of Life Institute's compliance checker, the European Commission's official checker (AI Act Service Desk, beta since October 2025) and TÜV AI.Lab's AI Act Risk Navigator. All three are questionnaires with a fixed path. They are reliable, but the user has to translate their product into the Act's categories, and the output is a label with links or general requirements.

Our tool starts from free text, asks a targeted question only when needed, quotes the provisions verbatim and gives an obligations checklist tied to each provision. The trade-off is that an LLM can make mistakes where a fixed questionnaire can't, which is why every citation is checked against the Act and shown to the user.

## Manual tests

I ran five feature descriptions through the tool locally: the CV summariser, emotion detection in online classes, AI loan approval, AI exam proctoring and AI-generated marketing videos. All five tiers looked right and every citation passed the check. The keyword baseline got only one of the five right. Full results are in manual-tests.md.

## Likely question: how is this different from a checklist?

A checklist asks "is it used in recruitment?" and stops at yes. This tool asks how the output is used and who acts on it, which is the fact that actually decides the tier, and then shows the exact text so the answer can be checked.

## Files

- docs/user-guide.md
- docs/related-work.md
- docs/contributions/kamila/manual-tests.md
