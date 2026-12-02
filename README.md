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

[Try the live demo](https://husain-motiwala-product-portfolio.husain-im13.chatgpt.site/demo/) · [Project files](intent-aware-product-discovery/) · [Ranking engine](intent-aware-product-discovery/dist/demo/engine.js) · [Evaluation tests](intent-aware-product-discovery/tests/ranking.test.cjs)

The portfolio site is hosted separately. Its site files remain in [`dist/`](dist/).
