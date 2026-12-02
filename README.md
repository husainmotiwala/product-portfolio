# Husain Motiwala | Product Portfolio

Two hands-on projects in AI-assisted advertising and product discovery. Each project has its own folder with the files, evaluation, and product decisions.

[Live portfolio](https://husain-motiwala-product-portfolio.husain-im13.chatgpt.site/) · [Repository commit history](https://github.com/husainmotiwala/product-portfolio/commits/main/)

| Project | What it does | Explore |
| --- | --- | --- |
| [AdPilot](adpilot/) | A campaign copilot that screens campaign performance and previews evidence-backed budget changes for human approval. | [Case study](https://husain-motiwala-product-portfolio.husain-im13.chatgpt.site/adpilot/) · [Evaluation](adpilot/EVALUATION_AND_LEARNING.md) |
| [Intent-Aware Product Discovery](intent-aware-product-discovery/) | A shopping prototype that separates hard requirements from preferences, then explains its ranked shortlist against a keyword baseline. | [Live demo](https://husain-motiwala-product-portfolio.husain-im13.chatgpt.site/demo/) · [Code, catalog, and tests](intent-aware-product-discovery/#whats-in-this-repo) |

## Project notes

- **AdPilot:** Validated a human-approved budget preview workflow in a synthetic sandbox. Phase 1 screened 1,000 synthetic campaigns, and an offline comparison tested a shortlist that surfaced a meaningful trade-off without increasing model input. This is not a live ad-platform integration or evidence of performance lift. [Phase 1 findings](https://husain-motiwala-product-portfolio.husain-im13.chatgpt.site/adpilot/evaluation/)
- **Intent-Aware Product Discovery:** The V2B ranking engine includes a synthetic 42-product catalog and 15 behavior tests. These check ranking and constraint behavior, not shopper outcomes.

The published portfolio is hosted separately. Its site files are in [`dist/`](dist/); this repository change does not republish the live site.
