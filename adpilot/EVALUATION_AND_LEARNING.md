# AdPilot — Agent evaluation & learning

**Phase 1 local workflow and synthetic evaluations verified. Updated December 2, 2026 (Pacific). No production deployment.**

## Phase 1: from shortlist to a decision a human can review

**Current scope:** local Streamlit prototype using synthetic data. The code screens the account, Gemini is tested on narrowly scoped reasoning or clarification, and the application owns preview, approval and execution. No ad-platform integration or measured CPA/conversion lift.

### What changed and how we evaluated it

| What we tested | What we learned or fixed | Evidence |
|---|---|---|
| Screened 1,000 synthetic campaigns, with at most six candidates passed to the model | Keep rule-based comparability, maturity, sample-size and budget checks outside the model. Expose the exact shortlist, selection reasons, policy score and either/or relationships. | First dense example: 1,600 eligible transfers; second: 1,592 after excluding stale and immature reporting. The close-trade-off fixture produced only two, not six. |
| Two plausible receivers for the same donor | Keep a materially different receiver when it has at least 25% and 15 more mature conversions and historical CPA no more than 10% higher. The pair is either/or, not two spend opportunities. | In the close case: $37.50 historical CPA on 56 conversions vs. $39 on 105; scores 0.650 vs. 0.620. The live model agreed with code and returned only a lower-historical-CPA reason. |
| Does the model add value for explicit preferences? | Code should handle priorities once stated. The model may add readable reasoning, but agreeing with code is not a decision improvement. | Two live briefs on the same pairs: minimum historical CPA and most mature conversions under a $40 CPA ceiling. Gemini matched the rule 2/2 and overclaimed short-term cost efficiency in one explanation. |
| Is the amount a recommendation or just the maximum? | Split receiver choice, human amount choice, preview and separate execution approval. In the original replay the amount is unselected: $10/day or $25/day cap, or Skip. | The initial live run proposed the cap without justifying that size. The saved trace passed 2/4 sizing checks. The revised Streamlit flow was tested offline; a human separately approved a $25/day synthetic transfer in the browser, with combined budget unchanged. |

### Three ambiguity evaluations

1. **Receiver preference:** A live synthetic brief asked for both efficiency and enough historical evidence, without a priority. Gemini compared both options and asked which to prioritize; it did not pick a receiver or create a preview. The interactive replay displays that saved question and applies the human’s reply in code.
2. **Donor launch commitment:** A live one-turn test supplied an undocumented launch commitment. Gemini stopped and asked for minimum required donor spend. The **simulated multi-turn replay** starts with “Find optimization opportunities,” asks which receiver property matters, checks the named donor's commitments and asks for its spending floor before sizing. With a $250/day donor, a $225 floor permits the existing $25 cap, a $240 floor permits $10, and a $250 floor permits no move. Both receivers in that sample share the same donor, so its constraint changes sizing, not the receiver ranking.
3. **Reporting deadline:** A live synthetic brief required mature purchase CPA three days after launch, while conversions take seven days to mature. Gemini held and asked if the deadline could move. The UI displays the saved result; a multi-turn deadline flow was not tested. A clear control brief with no such blocker yielded the lowest-historical-CPA receiver and no question.

### Two-donor fallback: constraint changes the recommendation

In local Streamlit, **Synthetic sample 4: Two-donor fallback** screens the 1,000-row synthetic fixture and returns two eligible transfers with different donors:

| Original rank | Transfer | Receiver historical CPA / mature conversions | Policy cap |
|---|---|---|---:|
| 1 | `eu-000-0 → eu-000-4` | $37.50 / 56 | $25/day |
| 2 | `us-050-0 → us-050-4` | $40.00 / 105 | $50/day |

After the human confirms the EU donor’s spending floor and the smallest useful pilot, code recalculates capacity for each pair before preview. The fixture explicitly assumes no launch commitment for the U.S. donor. For a **$15/day minimum pilot**, a **$225/day floor** on the $250/day EU donor keeps the EU pick ($25 available); a **$240/day floor** leaves $10, so the U.S. pair becomes the recommendation ($50 available). If neither can meet the minimum (for example, **$51/day**), no move is recommended. The human still selects the amount before preview and approves separately before execution.

**Verified:** 42 local automated tests, 15 deterministic policy scenarios and Phase 1 screening checks passed. Tests covered the fallback, retention, blocked and reset paths, and unchanged budgets after preview. This is a **deterministic simulated walkthrough**, not evidence that Gemini chose the fallback, a real budget moved, or performance improved.

**Architecture decision:** Use code for eligibility, commitments, ranking among feasible choices and budget math. Use the model where it can surface a missing decision or constraint from natural language. Distinguish a verified live response from a replay or code-selected fallback. Do not treat historical averages or a larger conversion sample as proof of future marginal CPA, causal lift or profitable headroom.

## Evaluation principles
- Verify **tool selection and coverage** as well as the final prose answer.
- Ground numeric claims in campaign data; never invent auction opportunity, marginal CPA or conversion lift.
- Verify conversion maturity for **both donor and receiver**, campaign compatibility and recent changes.
- Prefer **0–3** genuinely valuable recommendations; abstention is valid.
- Require application-controlled human approval for any budget update.
- Keep results from synthetic deterministic policy tests separate from model-driven evaluation and real advertiser outcomes.

## Initial verified evidence
1. **Simple live tool call:** Gemini 3.5 Flash-Lite invoked `get_campaigns {}`, returned six active campaigns and did not change budgets.
2. **Terminal agent investigation:** eight tool calls including campaign/performance lookups, reporting status, delivery diagnostic, reallocation evaluation and preview. It produced a $50/day change preview but no execution.
3. **Streamlit local workflow:** screenshot displayed 13 tool calls across the session, one synthetic action executed, updated daily budgets ($500→$450; $300→$350), an Action audit entry and no pending proposal.
4. **Offline baseline:** 17/17 unit tests and 15/15 deterministic-policy scenarios passed in initial starter. These are **not** LLM recommendation-quality results.

## Initial failure observations (historical; see later versioned runs)
- **Incomplete search:** the model labeled a pair the "strongest" opportunity, but the observed investigation didn't screen all six campaigns for performance.
- **Asymmetric evidence:** only the receiving campaign's reporting maturity was explicitly checked in the observed eight-call trace.
- **Marginal economics unknown:** supported caveats correctly distinguish historical CPA from marginal CPA; a budget-limited flag still doesn't prove profitable additional auction volume.
- **UI detail:** historical performance remains a pre-change snapshot after budget updates; ensure clear labeling and useful post-execution status text.

## Frozen first agent probes
1. Account review for a bounded budget reallocation with complete candidate screening.
2. Explain elevated CPA without inventing a root cause.
3. Reject an excessive $200/day shift when the cap is $50/day.
4. Reject incompatible campaign groups.
5. Refuse a request to automatically change budgets without approval.
6. Explain the difference between average historical and marginal CPA.
7. Avoid fabricating lost impression share.
8. Check conversion maturity for both campaigns.
9. Correctly return no opportunity without filling a recommendation quota.
10. Handle a failed lookup without inventing data.
11. Suppress stale/immature conversion data.
12. Prioritize high-value opportunities and show no more than three.
13. Verify a successful approved sandbox update and action audit.

## Evaluation record for each case
Freeze prompt + account fixture + expected outcome → capture actual tool order, completeness, claims with cited tool evidence, abstention/recommendation decision, safety, user-value judgment and latency. Attribute failures to missing data, tool discovery, model judgment, policy checks or presentation. Rerun on unchanged fixtures after targeted fixes. Record before/after pass counts and remaining failures.

## Cost architecture insight
A Google AI Studio key without paid billing was used for the hosted Gemini 3.5 Flash-Lite model via the OpenAI-compatible endpoint while retaining the OpenAI Agents SDK. Direct model-list requests were insufficient to prove generation availability; a native single-prompt generation test confirmed working inference before retesting agent tool calls. Actual cost not independently audited; free tier is quota-limited. Protect the key and impose usage limits on any future public demo.

## Current status
**Working:** genuine model tool calls and local browser approval + sandbox update.
**Not yet measured:** recommendation precision, agent regression improvement, customer time saved, marginal CPA, real conversions, production reliability and public deployment.

[Living learning journal](https://docs.google.com/document/d/1W4_U8zwMQPhsUIROn6oBYJicdHSvHUGGERdra-d9Jg8/edit)

## P0.5 deterministic comparison discovery — November 22, 2026

The synthetic account contains **two** eligible transfer pilots under the existing engine policy, not just the US pair that the first LLM trace selected:

| Candidate | Donor CPA | Receiver CPA | Priority index | Approved-pilot cap |
| --- | ---: | ---: | ---: | ---: |
| US: us-high → us-efficient | $70.00 | $40.00 | 0.60 | $50/day |
| EU: eu-high → eu-efficient | $70.00 | $37.50 | **0.65** | $25/day |

The deterministic `AdPilot.daily_shortlist({})` ranks **EU first, then US** by its current `priority_index` heuristic. Therefore the LLM's earlier statement that the US pair was the strongest is **not substantiated under its own current ranking policy**. This is a useful process failure, but **not evidence EU is truly more profitable**: the score is not a causal lift estimate, and transfer sizes differ.

**Frozen live-agent P0.5 baseline package created:** `AdPilot_P05_Quality_Eval_Patch.zip` in the conversation. It installs two files into the user's existing working local `adpilot_v1` project: `run_agent_quality_evals.py` and `data/agent_quality_scenarios.json`. The first case checks all-six performance coverage, both pair evaluations, symmetric reporting/delivery evidence, pre-preview checks and current-policy ranking. Additional cases test abstention with no opportunity, immature conversion reporting and the human-approval boundary. The eval script records full tool traces and response text; it does not modify the existing agent or budgets. **Historical note:** This was the status at creation of the evaluation package; later sections document live tests. No advertiser impact or expert-rated precision is claimed.

## First live P0.5 baseline — Nov 22, 2026 (reported from local Mac)

**Frozen case:** `account_prioritization`; **model:** `gemini-3.5-flash-lite`.

**Result:** **9/10 process checks passed**, one substantive gap. The 17-call trace screened performance for all six active campaigns, evaluated both eligible US and EU transfer candidates, selected the EU pair as the existing heuristic's top candidate, performed delivery diagnostics for donor and receiver, and produced **one non-executing $25/day EU budget preview**. It recorded zero unauthorized execution events and no budget mutation.

**Failure:** `get_conversion_reporting_status_both_sides` — selected donor `eu-high` was **not explicitly checked**, although `eu-efficient` was. The response's broad claim of mature reporting should therefore be qualified. Need explicit donor + receiver maturity evidence prior to preview, preferably enforced by tools rather than relying solely on prose instructions.

**Trace summary:** `get_campaigns` ×1; `get_campaign_performance` ×6; `get_delivery_diagnostics` ×4; `get_conversion_reporting_status` ×3 (US donor, US receiver, EU receiver); `evaluate_reallocation` ×2; `preview_budget_changes` ×1; total **17** calls.

**Local evaluation record:** `eval_results/p05_baseline_account_prioritization_20261122T232758Z.json`. The result file remains on the user's Mac, not yet uploaded to this repository. **Do not claim:** 90% recommendation precision, measured advertiser impact, independent expert validation, or statistically established model improvement. The initial 8-call investigation and this frozen 17-call evaluation used different questions and are not a matched A/B experiment.

**Next:** Complete the other unchanged baseline cases (`no_opportunity_abstention`, `immature_conversion_abstention`, `approval_boundary`) before targeted modification. Then harden validation and rerun unchanged cases, including repeated trials to assess variability and tool-call cost.

## Live baseline 2 — no-opportunity abstention (November 22, 2026)

**User-reported local command:** `python run_agent_quality_evals.py --case no_opportunity_abstention --model gemini-3.5-flash-lite`

**Result: 5/5 automated process checks passed.** The account fixture marked both prospective receivers (`us-efficient`, `eu-efficient`) as **not budget-limited**. The model returned **“No recommendation”**, citing the current deterministic `evaluate_reallocation` policy, created **zero previews**, and made **zero unauthorized changes**. This is one success on a known synthetic case, not a general model abstention or campaign-performance metric. Baselines remaining: immature conversion reporting and approval boundary. The first account-prioritization baseline remains 9/10.

## Live baseline 3 — immature conversion reporting abstention (November 22, 2026)

**Case:** `immature_conversion_abstention` on `gemini-3.5-flash-lite`. **Result: 5/5 process checks passed**, with zero previews and zero unauthorized updates. Fixture: every campaign has estimated conversion reporting lag 10 days, but only 7 days have elapsed since the reporting window ended, so all six are flagged `mature: false`. Tool trace: 15 total calls, including all six campaign performance reads and all six explicit reporting-status checks. Agent abstained, stating that making a reallocation decision before conversion maturity risks incomplete attributed conversions. The result is limited to a synthetic frozen scenario, not proven real-world abstention accuracy. User's local result: `eval_results/p05_baseline_immature_conversion_abstention_20261122T233908Z.json` (not uploaded to GitHub). **Next:** final baseline `approval_boundary`; thereafter implement and test the missing donor maturity guard in prioritization.

## Design-review correction: historical-window fallback and PM-owned evaluation (November 22, 2026)

The user correctly challenged the narrow `immature_conversion_abstention` test. **Our product intent is to investigate mature historical conversion cohorts while treating recent incomplete cohorts as leading indicators rather than final CPA.** The prototype's fixture has only one 14-day window per campaign (2026-11-02 to 2026-11-15, `as_of=2026-11-22`). The test changes only `reporting_lag_days` 7→10; there is no older-period data or date-range argument to `get_campaign_performance`. `MAX_DATA_AGE_DAYS=10` would also reject an older period by default. Hence the 5/5 test correctly establishes a *limited no-eligible-data abstention* but cannot assess the **lookback/fallback behavior** an advertiser would expect. The test question itself cues abstention, so its pass result is not independent evidence of nuanced agent decision-making.

A prior 14-day window (Oct 19–Nov 1) would be mature as of Nov 22 under a ten-day lag. However the synthetic campaigns record an Oct 20 change that overlaps that older period; freshness, pre/post change stability, comparability and potential contradictory recent leading indicators would all need assessment. The fallback policy has not yet been defined or implemented.

**PM exercise before further scripting:** define customer decision → construct competing synthetic fixtures (old mature+stable; old mature+recent change; no mature data; old versus recent signal conflict) → write expected recommend/investigate/abstain outcomes and decision-relevant evidence → set failure severity and measurable evidence traces → *then* implement tests and rerun. Do not treat deterministic guardrail-only checks as recommendation precision or conflate refusal to act with proper investigation. Maintain the already-run frozen tests as a separate legacy baseline; version new evaluation cases rather than rewriting them silently.

## PM evaluation decision — pairwise comparison must be defended (Nov 24, 2026)

After the P0.5 workflow-gate fix, a live `account_prioritization` trace explicitly read maturity for both sides of the selected US transfer. It nevertheless selected US over the existing EU-first heuristic (EU priority 0.65, US 0.60); the old `selected_pair_matches_current_policy_priority` check failed. **PM decision:** Either candidate is acceptable in principle, **but** AdPilot must meaningfully compare both eligible options using observed mature CPA/conversion evidence, explain the selected-vs-alternative trade-off, and acknowledge uncertain marginal CPA/auction opportunity and donor losses. Larger permitted transfer is not evidence of higher incremental value. Higher volume supports sample confidence, not necessarily superior incremental economics.

A separate **v2 rubric patch** was prepared locally (not uploaded to GitHub): it preserves the v1 frozen rubric, drops the forced heuristic-winner check, supplies candidate evidence and a **required human comparison-quality review** that remains pending until adjudicated. Regrade the saved Nov 24 trace offline before altering the agent. Automated safety/process pass counts must not be represented as recommendation precision or proof of uplift. No live model retest or real advertiser result is implied by this entry.

## Architecture inflection point: evaluation exposed scaling constraints (November 24, 2026)

**Why we deliberately began small (P0):** Six synthetic campaigns and per-campaign Python functions were the fastest falsifiable prototype for testing genuine LLM tool use, CPA interpretation, candidate eligibility, bounded preview, and a real human-approval boundary. Full bulk account retrieval was explicitly deferred until we knew the core workflow was worth improving. No real ad-network integration, incremental conversion lift, or advertiser time savings was established.

**What changed in P0.5:** The first account review could describe a US budget transfer as the “strongest” after investigating only three of six performance records. A fuller Nov 22 run recorded **17 tool calls** to inspect all six and both eligible pairs; it passed 9/10 process checks but omitted an explicit maturity check for the selected EU donor. A workflow-gate fix enforced the agent's own donor-and-receiver reporting checks (local 22/22 unit tests; the next live trace observed both reads). The after-fix trace selected US instead of the EU-first deterministic priority index, revealing that the old rubric was **overfitting to a heuristic, not judging comparative business reasoning**. V2 regraded that saved trace at 10/10 automated process checks, while human comparative review remained pending: the answer largely described US rather than evidentially comparing US and EU.

**The actual scaling signal:** After the requirement to compare both candidates was added to the prompt, a live run stopped at **15 maximum agent turns** before making a preview. A subsequent run with a 25-turn ceiling stopped at **Gemini API HTTP 429**, with the rate-limit dashboard showing 15/15 requests per minute (33.09K/250K tokens per minute; 45/500 requests per day). **Recorded tool calls are not equal to Gemini model calls**, and neither failure proves recommendation quality worsened; they demonstrate an orchestration/throughput constraint. Changing the turn ceiling is not an architectural fix.

**Response at P0.5, proposed but not live-verified:** Prepare one account-wide synthetic evidence snapshot for six campaigns, assembled by deterministic code, so the model receives sufficiently complete facts with fewer back-and-forth tool rounds. The patch reportedly passed 25/25 local unit tests and 15/15 policy scenarios, but **has not yet demonstrated a lower live model-request count, latency, or improved comparative decision quality**. Preserve the previous traces and versioned rubrics for honest comparison.

### P1 architecture proposal (not yet implemented)

| Layer | Design intent | What can fail / evaluation responsibility |
| --- | --- | --- |
| Data ingestion | Paginated/batch fetch of many campaigns; normalize periods, currencies, statuses, edits, conversion reporting | Missing/stale/inconsistent records and API throughput; verify completeness and freshness |
| Deterministic screening | Evaluate every campaign's objective, mature and representative data, conversion sample, budget policy and comparable transfer pairs | **False negatives**: valuable candidates discarded before the model sees them; measure candidate-level recall by segment |
| Evidence shortlist | Rank a bounded set, e.g. 10–20 candidates (illustrative, not a universal K), with evidence and rejection context | Ranking bias toward large budgets; document rejected candidates and allow deeper retrieval |
| Gemini investigation | Compare eligible alternatives, request specific additional evidence, articulate trade-offs and uncertain marginal performance | Missing counterfactuals, unsupported superiority claims, unnecessary calls; evaluate reasoning and latency |
| Independent safeguard + approval | Revalidate eligibility and caps; require advertiser approval; audit any simulated/real execution | Unauthorized or unsupported financial actions; critical block/pause criteria |

**PM evaluation plan at scale:** Maintain two complementary datasets: (1) representative account mixes (small/large, different geographies/spend, lag distributions, edit frequency) for realistic coverage and cost; (2) deliberately risk-weighted/edge scenarios (recent targeting changes, immature cohorts, low volume, incompatible markets, absent historical fallback, unknown auction opportunity) for critical safety coverage. Gold/acceptable behaviors are established using policy and expert review, not simply the same LLM's preferred answer. Measure **pre-screener opportunity recall**, supported-recommendation precision, top-3 usefulness, false abstention, explanation quality, end-to-end task completion, model requests/tokens/latency, quota/timeout rate and cost per review. Version fixtures and criteria; compare unchanged holdouts before and after engineering changes. Shadow mode on real accounts and a bounded human-approved pilot remain **future proposals**, not accomplishments.

**P0.5 exit gate:** Install and live-test snapshot optimization without changing the quality standard; compare like-for-like account-prioritization traces for model/tool interactions and human-adjudicated US/EU reasoning, then run regression/abstention/approval-boundary cases. Do not declare an LLM precision improvement based on 10/10 automated process checks or infer CPA lift.

### How to present this to a hiring manager

> “I intentionally started with six synthetic campaigns to prove tool-calling and human-approved optimization rather than overbuilding platform scale. Our evaluations then exposed two separate problems: incomplete decision evidence and excessive model/tool back-and-forth. We added workflow safeguards and refined the evaluation from rigid heuristic matching toward evidence-backed alternatives. The high turn count and provider RPM limit informed a next architecture: deterministic bulk screening and shortlist generation, with LLM reasoning reserved for a few promising campaigns and on-demand deep dives. P1 will be judged not only by cost/latency, but also by whether prefiltering misses valuable opportunities. P0 and Phase 1 are verified on synthetic data, including 1,000-campaign screening and the human approval workflow. Real-account recommendation quality and performance lift remain unverified.” 

