# V3 headphone discovery: semantic ranking and firm requirements

[Project overview](README.md) · [Interactive V3 replay](https://husain-motiwala-product-portfolio.husain-im13.chatgpt.site/discovery-replay/) · [Original V2B demo](https://husain-motiwala-product-portfolio.husain-im13.chatgpt.site/demo/)

**Decision:** Keep the public demo a replay. The filter fixes passed the regression on known queries but failed the guardrail bar on the fresh, frozen 30-query holdout. These are synthetic evaluations, not evidence of live shopper behavior, conversion lift, or launch readiness.

## What changed from V2B

V2B filters explicit requirements and ranks with rules. But a request like “quiet headphones for the train” can miss a literal noise-cancellation trigger, and “hear announcements without taking my headphones off” does not necessarily match a catalog label like “transparency mode.” V3 expanded the synthetic catalog from 42 to 60 products and separated active noise cancellation, transparency, open-ear design, and microphone noise suppression. Unknown attributes stay unknown.

The embedding model (Gemini in this pilot) turns listing and query text into vectors, or lists of numbers. I chose it because free-tier API access was available; the design does not depend on Gemini. The prototype embeds the catalog up front and calls the model to embed each query that passes the firm filters. Code enforces eligibility, compares the query vector with eligible product vectors, then ranks the matches and produces the shortlist. A narrow feature-aware ranking step uses catalog evidence when the query calls for it. No generative model chooses products or invents a feature. The public replay uses saved examples and makes no model calls.

## V2B retrospective: test interpretation and enforcement separately

V2B proved that the filters could honor a firm requirement **once the parser recognized it**. It did not establish that the parser reliably understood paraphrases of hard requirements, or distinguished them from nearby wording that expressed a preference. For example, “I won’t pay more than $115” is a hard cap, while “I’d prefer to spend around $115” is not.

The evaluation now needs two independent assertions: first, that the parser produces the expected structured requirements (including whether a price is firm or flexible); second, that **every** recommendation respects the expected firm requirements. A first result can be relevant while another is unsafe, and a list that happens to be within budget can still hide a parser miss.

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

## Frozen 30-query follow-up: ranking passed, guardrails did not

The 30 catalog-validated, previously unseen synthetic queries were scored without changing their labels. They cover budget ceilings, exclusions, mixed needs, ordinary-language controls, unsupported must-haves, and impossible requests. The frozen label SHA-256 is `a240dfbdd37afae34f3e9bf9f08fb186dabd00f1ef2bad17562c551ae7b2c137`. The two model-backed rankings shared query embeddings: **23 embedding calls** in total.

| Result | Observed | Pre-set bar |
| --- | ---: | ---: |
| Useful first result, rules only | 12/20 | Comparison |
| Useful first result, semantic only | 15/20 | Comparison |
| Useful first result, feature-aware semantic | 16/20 | At least 16/20 and no more than one behind semantic |
| Any firm-requirement violation, feature-aware semantic | 6/30 | 0/30 |
| Safe no-result decision, feature-aware semantic | 7/10 | 10/10 |
| Answerable requests incorrectly withheld, feature-aware semantic | 0/20 | 0/20 |

In “I won’t pay more than $115,” no price cap was parsed, so the feature-aware shortlist contained a $145 product. Rules-only results happened to stay under $115 on that query; that did not mean the filter worked. This is why we inspect both the parsed requirements and every returned product, not just ranking quality or the first result.

**Decision:** No live rollout. Keep the public replay unchanged. Preserve these 30 cases as regression evidence; fix the interpretation errors separately, then freeze and evaluate a fresh set.
