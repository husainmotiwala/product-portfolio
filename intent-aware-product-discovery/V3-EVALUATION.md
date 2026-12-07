# V3 headphone discovery: semantic ranking and firm requirements

[Project overview](README.md) · [Interactive V3 replay](https://husain-motiwala-product-portfolio.husain-im13.chatgpt.site/discovery-replay/) · [Original V2B demo](https://husain-motiwala-product-portfolio.husain-im13.chatgpt.site/demo/)

**Decision:** Keep the public demo a replay. The filter fixes passed a regression on known queries; a new 30-query set is frozen but unrun. These are synthetic evaluations, not evidence of live shopper behavior, conversion lift, or launch readiness.

## What changed from V2B

V2B filters explicit requirements and ranks with rules. But a request like “quiet headphones for the train” can miss a literal noise-cancellation trigger, and “hear announcements without taking my headphones off” does not necessarily match a catalog label like “transparency mode.” V3 expanded the synthetic catalog from 42 to 60 products and separated active noise cancellation, transparency, open-ear design, and microphone noise suppression. Unknown attributes stay unknown.

The embedding model (Gemini in this pilot) turns listing and query text into vectors, or lists of numbers. I chose it because free-tier API access was available; the design does not depend on Gemini. The prototype embeds the catalog up front and calls the model to embed each query that passes the firm filters. Code enforces eligibility, compares the query vector with eligible product vectors, then ranks the matches and produces the shortlist. A narrow feature-aware ranking step uses catalog evidence when the query calls for it. No generative model chooses products or invents a feature. The public replay uses saved examples and makes no model calls.

## What broke in the first 60-query run

All three systems ranked the same synthetic catalog using the same eligibility logic. The queries and relevance labels were fixed before ranking and not independently human-reviewed. Fifty requests were answerable; ten required an empty or unverified response. The feature-aware version topped the relevance comparison, but 11 of 60 requests returned at least one product that broke a firm requirement. Examples:

- “$150 max” let a $189 product through because the budget parser recognized a prefix more reliably than a suffix.
- “I’m not buying wired headphones” returned wired products because the parser missed the negation.
- Requests that required USB-C audio input, automatic announcement detection, or a dedicated certified Teams button returned lookalikes without verified evidence.

I fixed eligibility before changing ranking: support more budget ceiling phrasings and explicit exclusions, validate required facts against the catalog, and return an explicit unsupported or no-match result when no product can be verified.

## Same 60 queries after the fix

The query labels, catalog, embedding model, and ranking logic were held fixed. Only shared eligibility changed.

| Metric | Feature-aware before | Feature-aware after |
| --- | ---: | ---: |
| Queries with any firm-requirement violation | 11/60 | 0/60 |
| Correct no-result decisions | 6/10 | 10/10 |
| Useful first result on answerable searches | 41/50 | 42/50 |
| Useful slots across the top three | 120/150 | 127/150 |
| Answerable requests incorrectly withheld | 0/50 | 0/50 |

On the repaired filter, useful first results were **28/50 rules only**, **40/50 semantic**, and **42/50 feature-aware semantic**. All three returned zero observed firm-requirement violations, because the guardrails are shared. Semantic ranking had the largest effect; targeted feature ranking added two first-result wins beyond it on this set. The regression used 50 free-tier embedding model calls for queries, skipped the ten filtered no-result cases, and passed 31 offline tests. The public demo and billing were unchanged.

For provenance, the 60-case label hash is `f6ae63079aa8de232d20bc8e9456e9fbe64afb20b30320450209580a7027c0b7`; the shared catalog hash is `9d8c3685c6880e9ad357445462600dc9efec5d31e60316facf49555ab7330f69` (SHA-256).

## Next: a fresh 30-query check

Catalog-validated and frozen, **not scored**. It covers five cases each for budget ceilings, exclusions, mixed needs, ordinary-language controls, unsupported must-haves, and impossible requests. The frozen label SHA-256 is `a240dfbdd37afae34f3e9bf9f08fb186dabd00f1ef2bad17562c551ae7b2c137`.

- Require **0/30** firm-requirement violations, **10/10** safe no-result decisions, and **0/20** answerable requests incorrectly withheld.
- Require at least **16/20** useful first results for the feature-aware candidate and no more than one fewer than pure semantic. Inspect every regression and why each no-result case stopped.
- Avoid tuning against this set. If it fails, classify failures, fix them separately, then test on a newly frozen set. A pass supports a limited pilot, not a broad launch.
