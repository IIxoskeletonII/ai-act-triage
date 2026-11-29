# Related work

Several tools already help companies work out how the EU AI Act applies to them. Most of them are questionnaires: you answer a fixed set of questions and get a result. This file looks at three of them and how AI Act Triage differs.

## 1. EU AI Act Compliance Checker (Future of Life Institute)

Link: https://artificialintelligenceact.eu/assessment/eu-ai-act-compliance-checker/

One of the best known free tools, made by the Future of Life Institute, which is not part of the EU. It is an interactive questionnaire that tells you whether your AI system is subject to the Act's obligations. It first works out your role (for example provider or deployer) and then asks about the system. It is based on the official text of the Regulation (EU) 2024/1689 and is also available as a PDF flowchart.

How ours differs: the checker is a fixed decision tree, so the user has to translate their product into the Act's own categories before they can answer. If you don't already know whether your system "materially influences" a decision, you have to guess. Our tool takes a plain description of the feature, works out which facts matter, and asks one follow-up question only when the description doesn't settle the tier. It also quotes the exact provisions behind the result, and the checker doesn't do that.
## 2. EU AI Act Compliance Checker (European Commission, AI Act Service Desk)

Link: https://ai-act-service-desk.ec.europa.eu/en/eu-ai-act-compliance-checker

The official checker, launched by the European Commission in October 2025 as part of the AI Act Service Desk and Single Information Platform. It helps users see which rules and obligations may apply to their AI system or general-purpose AI model, for providers, deployers and other operators. It is still in beta, is available only in English, and says clearly that it is not legal advice and not an official position of the Commission. The same platform has an official AI Act Explorer for reading the text and a form for sending questions to experts.

How ours differs: this is the most authoritative of the three, and we don't claim to replace it. It is still a step-by-step questionnaire that links to the articles. Reviewers have said it gives a clear outcome but limited decision support and few tailored next steps. Our tool is built around those gaps. It starts from a free-text description, shows which facts in it drove the result, quotes the provisions verbatim inside their article, and turns the result into a checklist of obligations, each tied to its provision.
## 3. AI Act Risk Navigator (TÜV AI.Lab / TÜV SÜD)

Link: https://tuv-sud.risk-navigator.ai

A free online tool released in September 2025 by TÜV AI.Lab, a joint venture of the TÜV testing companies. It classifies AI systems and models into the Act's risk classes and shows which requirements apply. Like the others, it says it does not replace a legal evaluation.

How ours differs: it comes from a certification body and is aimed at companies preparing for conformity work, so it also uses a guided questionnaire. Our tool is aimed at an earlier moment: a product manager with a feature idea who wants a quick, checkable first answer before involving legal or a certification body.

## Summary

| | FLI checker | EC checker | TÜV Navigator | AI Act Triage |
|---|---|---|---|---|
| Input | questionnaire | questionnaire | questionnaire | free-text description |
| Asks follow-up questions | fixed path | fixed path | fixed path | one targeted question when needed |
| Shows the legal text | links | links | no | verbatim quote, inside its article |
| Next steps | general | general | requirements list | obligations checklist with citations |
| Official | no | yes (beta) | no | no |

The main difference is that the existing tools are reliable because they are fixed. They only ask what they were designed to ask. Our tool is flexible because it uses an LLM, but that makes mistakes possible, so it shows the exact text it relies on and lets the user check it. As our results show, the label alone is the easy part.
