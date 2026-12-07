# Husain Motiwala | Product Portfolio

Personal product work in AI, search, advertising, ranking, experimentation, and commerce. These projects explore how to make AI recommendations useful, explainable, and safe to act on.

[Live portfolio](https://husain-motiwala-product-portfolio.husain-im13.chatgpt.site/) · [GitHub commit history](https://github.com/husainmotiwala/product-portfolio/commits/main/)

## AdPilot

An AI campaign copilot that screens performance across campaigns and previews evidence-backed budget changes for human approval.

**What I built and tested:** Phase 1 screened 1,000 synthetic campaigns before sending a small shortlist to Gemini. An offline comparison showed that a meaningful either/or budget choice could fit within the same shortlist limit. The prototype is not connected to a live ad platform, and the tests do not establish advertiser impact.

[Project files and code](adpilot/) · [Case study](https://husain-motiwala-product-portfolio.husain-im13.chatgpt.site/adpilot/) · [Evaluation](https://husain-motiwala-product-portfolio.husain-im13.chatgpt.site/adpilot/evaluation/)

## Intent-Aware Product Discovery

A shopping prototype that turns a natural-language request into an explainable shortlist. It separates hard requirements, such as “under $200” or “must be wireless,” from preferences, such as a better microphone for work calls. The first set determines what qualifies; the second helps rank the matches. If nothing qualifies, the prototype says so instead of quietly relaxing a requirement.

**What I built and tested:** I used a synthetic 42-product headphones catalog to compare intent-aware ranking with a keyword baseline under the same hard constraints. The 15 V2B behavior tests cover constraint adherence, conflicting requests, missing evidence, and no-match cases. They do not establish shopper impact or measured relevance lift.

**Latest V3 headphone pilot:** An embedding model (Gemini in this pilot) returns vectors; code filters, matches, and ranks the products. The provider was chosen for free-tier API access and is not required by the design. On the same 60 synthetic requests, stricter eligibility reduced searches returning any disallowed product from 11/60 to 0/60. The feature-aware semantic ranker returned a useful first result in 42/50 answerable searches after the fix, versus 28/50 for rules only with the same filters. The fresh 30-query follow-up met the ranking bar (16/20 useful first results) but failed the guardrails (6/30 firm-requirement violations). The public demo remains a saved replay.

[Try the V3 replay](https://husain-motiwala-product-portfolio.husain-im13.chatgpt.site/discovery-replay/) · [Read the V3 evaluation](intent-aware-product-discovery/V3-EVALUATION.md) · [Version history](intent-aware-product-discovery/VERSION-HISTORY.md) · [Project files](intent-aware-product-discovery/) · [Try the V2B demo](https://husain-motiwala-product-portfolio.husain-im13.chatgpt.site/demo/)

The portfolio site is hosted separately. Its site files remain in [`dist/`](dist/).
