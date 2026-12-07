# Intent-Aware Product Discovery: version history

[Project overview](README.md) · [V3 evaluation and next-run criteria](V3-EVALUATION.md) · [V3 replay](https://husain-motiwala-product-portfolio.husain-im13.chatgpt.site/discovery-replay/)

The project asks whether a shopping shortlist can understand the buyer’s wording without silently relaxing a requirement. All evaluations use synthetic headphones and authored queries. Results across versions answer different questions; they are not a single benchmark or evidence of live shopper impact.

## V3 · Semantic matching and stronger eligibility

**What changed:** The synthetic catalog grew from 42 to 60 products and records separate evidence for noise cancellation, transparency, open-ear design, and microphone noise suppression. The embedding model (Gemini in the pilot, chosen for available free-tier API access) returns vectors, not product recommendations. Code enforces firm requirements, compares the eligible product vectors with the query vector, and ranks matches. The design does not depend on that provider.

**What we learned:** On the same catalog, the focused pilot found a useful first result for 9/10 everyday queries with semantic ranking versus 2/10 with rules alone. “Hear gate announcements” initially still failed; richer descriptions alone did not fix it. A targeted feature rule subsequently moved three useful products into the top three for that example, up from zero.

**What broke in the broader test:** “$150 max” was not treated as a firm cap; a $189 product ranked second. After the parser fix, the same search returned $99, $110 and $124 products. Across the same 60 synthetic queries, queries with any firm-requirement violation fell from **11/60 to 0/60**, correct no-result decisions rose from **6/10 to 10/10**, and useful first results for the feature-aware ranker rose from **41/50 to 42/50**. With the shared fixes, top-result usefulness was **28/50** for rules only, **40/50** for semantic only, and **42/50** for feature-aware semantic ranking. The 31 offline tests passed.

**Status:** The fresh 30-query follow-up is frozen and **not yet run**. The public experience is a saved replay, not a live model connection. See the [V3 evaluation](V3-EVALUATION.md) for the thresholds and limits.

## V2B · Shared eligibility and explainable rules

**What changed:** The engine exhaustively scanned all 42 synthetic products. It separated eligibility from ranking and used the same firm requirements for both intent-aware and keyword ranking modes. It showed which preferences contributed to the ordering. If nothing qualified, the system stayed at no match unless the shopper explicitly relaxed a requirement.

**What was tested:** Fifteen offline behavior checks covered the contract for conflicts, negation, missing evidence, and explicit relaxation. These were policy checks, not a fresh relevance-lift study. A recognized price cap was enforced, but the parser still missed the exact wording “$150 max.”

[Try V2B](https://husain-motiwala-product-portfolio.husain-im13.chatgpt.site/demo/) · [Ranking engine](dist/demo/engine.js) · [Offline tests](tests/ranking.test.cjs)

## V2A · Initial measured intent-ranking comparison

**What changed:** The rules-based prototype used shopper wording to shortlist, explain, and ask clarifying questions on a 42-product synthetic catalog. It compared intent-aware ranking with a simpler price-led keyword baseline.

**What the original case study reported:** On 20 authored queries, top-three relevance rose from **65% to 80%** and hard-constraint pass rate from **85% to 100%**. Original query-level labels and outputs were not recovered, so these are reported historical V2A aggregates, not a rerun or V2B results. The archived source recognized “under $150” but not “$150 max” and did not map “quiet headphones for the train” to noise reduction.

[Open the archived V2A demo](https://husain-motiwala-product-portfolio.husain-im13.chatgpt.site/demo/v2a.html)

## V1 · Separate implementation not recovered

The earliest recoverable portfolio source, dated September 22, 2026, already labels the project V2A. Its demo is the same Git blob as the V2A snapshot archived at the V2B release. A later evaluation commit changed the write-up, not the demo. The simpler price-led keyword baseline is a comparison arm within V2A, not evidence of a distinct V1 build. No separate V1 demo, implementation, or evaluation is currently verified, so this history does not assign V2A features or metrics to V1.
