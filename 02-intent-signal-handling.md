# 02 — Intent Signal Handling

Intent topics and surge signals are 6sense's account-level behavioral data — what topics accounts are researching, how that research has changed recently, and (depending on tier) the specific keywords driving the signal.

Intent is the most over-trusted and under-governed data in most ABM stacks. Teams treat intent signals as primary triggers without understanding what they actually measure, then either over-rotate (firing alerts on every surge) or under-rotate (ignoring intent because they got burned once and never recalibrated).

This file is about handling intent honestly: what it is, what it isn't, and where it belongs in your stack.

---

## What intent data actually measures

Intent platforms detect research activity — primarily third-party (research on sites the vendor has bid/visit data for), supplemented by first-party (your own site's behavior). They roll that up to the account level and identify topics the account is researching more than its historical baseline.

Important distinctions:

- **Intent is account-level, not person-level.** You know "company X researched topic Y" — you do not know which specific person researched it. (For first-party intent, you sometimes know the person; for third-party, almost never.)
- **Intent is correlational, not causal.** A surge in research on topic Y at account X is correlated with eventual buying, but it does not mean account X is buying. They may be writing a research report, exploring an adjacent problem, or have one employee who is curious.
- **Intent is laggy.** The signal aggregates over a window (often a week). By the time you see a surge, the research may have already happened. The decision could be made by the time you outreach.
- **Intent vendors vary.** 6sense, Bombora, ZoomInfo, G2, TrustRadius — each has different data sources. Their signals for the same account often disagree. Treating one vendor's signal as ground truth without acknowledging the noise is a discipline failure.

If your team treats intent as a guarantee that an account is in-market, the team will get burned. Once that happens, they will stop trusting intent entirely. The trick is to use intent for what it is good at, and not for what it isn't.

---

## What intent is good at

Three jobs intent does well:

1. **Surfacing accounts you wouldn't have found otherwise.** Intent picks up accounts that are not in your CRM yet, or are in your CRM but have shown no first-party behavior. These are net-new sources of potential pipeline.

2. **Confirming a hypothesis about the buying motion.** If you already think account X is in-market (because they downloaded a high-value asset, attended a webinar, or your AE is hearing chatter), intent can confirm or contradict. A surge corroborates; the absence of a surge is a small flag to investigate.

3. **Topic-level signal for content targeting.** If a cohort of accounts is surging on a specific topic, that is a signal for content investment, paid-media bidding, and sales talking points — even if the per-account signal is weak.

What it is *not* good at:

1. **Predicting per-account purchase timing.** Surges do not have a predictable lag between signal and purchase. Some accounts surge and buy within weeks; others surge and never buy.

2. **Replacing per-person scoring.** A high-intent account with no first-party engagement is not the same as a high-intent account with a known buyer engaged. The first is a target; the second is an opportunity.

3. **Triggering immediate sales calls without context.** A cold call referencing intent data ("I see you've been researching X") is one of the most disliked outreach moves in B2B today. It signals to the buyer that they're being watched.

---

## Topic selection and topic governance

Most platforms let you select intent topics from a large taxonomy. The temptation is to track 50+ topics. Don't.

Topic discipline:

- **Pick 8–15 topics maximum.** Anything more, and the team cannot tell which topics matter when surfacing alerts.
- **Topics fall into three categories:**
  - **Solution topics**: keywords that name your product category. ("Marketing automation platform.") Surges here are strong buying signals.
  - **Problem topics**: keywords that name the buyer's problem. ("Lead lifecycle management.") Surges here are early-stage research signals.
  - **Competitive topics**: competitor names and their product categories. Surges here are mid-to-late-stage signals.
- **Review topics quarterly.** Retire topics that aren't producing actionable alerts. Add new topics as the market or your positioning shifts.

Document the topic list in the wiki with the rationale for each topic. New topic additions require sign-off. Operators do not add topics ad hoc.

---

## Surge thresholds

Most platforms have a default surge threshold. Most teams accept the default and never revisit. This is a mistake.

Surge thresholds should be calibrated to your motion:

- **High-volume motion (SMB, high-velocity)**: lower surge threshold. You want more alerts, faster, even if some are noise. Sales can work through volume.
- **Low-volume motion (enterprise, low-velocity)**: higher surge threshold. You want fewer, higher-confidence alerts. Each alert gets a serious follow-up.

If your sales team is complaining "intent alerts are noise," the threshold is probably too low. If they're complaining "I never see useful intent data," it's too high. Sales feedback is the calibration input — not the vendor's default.

---

## Keeping intent out of per-person scoring

The biggest temptation when implementing 6sense alongside Marketo is to feed account-level intent into the per-person behavior score. ("If the account is surging, add 20 points to every person at that account.")

Don't.

Why:

- **It conflates account behavior with person behavior.** A person whose company is surging has done nothing themselves — their score should not reflect activity they did not perform.
- **It corrupts the behavior model.** Suddenly a chunk of the score is account-level, not person-level. Decay logic stops working correctly (account surges decay differently than person behaviors). Threshold meaning shifts.
- **It makes the alert ambiguous.** Sales sees a high score and cannot tell if the person did something or if the company did something. See [`scoring-model-design-patterns/01-what-scoring-is-actually-for.md`](https://github.com/vadim-koenen/scoring-model-design-patterns/blob/main/01-what-scoring-is-actually-for.md), section "Two scores, not one" — this is the same problem.

The right pattern: keep intent signals at the *account level* in Marketo and Salesforce. Create dedicated fields:

- `ABM_AccountBuyingStage_c` (from 6sense)
- `ABM_AccountIntentScore_c` (account-level only)
- `ABM_TopIntentTopics_c` (top 3 surging topics, refreshed weekly)
- `ABM_AccountTier_c` (your tier classification, not from 6sense)

The routing rule uses both per-person scoring (BehaviorScore + FitScore) *and* account-level intent, evaluated separately. Both visible on the alert. See [`03-routing-logic.md`](./03-routing-logic.md).

---

## The buying-committee pattern

The pattern most worth investing in: detecting buying committees.

A buying committee is multiple people at the same account exhibiting first-party signals within a short window. This is the highest-value pattern in B2B intent because it indicates an *active* internal evaluation, not a single curious researcher.

Operational implementation:

- **Window**: 14–21 days, depending on your sales cycle.
- **Threshold**: 2+ unique known people at the same account, each with at least one secondary signal in the window.
- **Action**: account-level alert to the AE, not per-person MQL alerts. The AE works the *account*, not the individual.
- **Suppression**: do not also fire per-person MQLs for the same people; that creates duplicate noise.

If 6sense + Marketo + Salesforce produce no other operational benefit, the buying-committee pattern alone often justifies the spend. It is the orchestration most teams underbuild.

---

## Decay of intent signals

Intent signals decay faster than first-party behavior. Most platforms surface signals over a 14-day or 30-day rolling window; outside that window, the signal is no longer current.

In Marketo, mirror this decay:

- `ABM_AccountIntentScore_c`: recalculated weekly from the 6sense feed. Last week's score does not accumulate with this week's; it is *replaced*.
- `ABM_TopIntentTopics_c`: same. Replaced weekly. No historical accumulation.
- `ABM_LastSurgeDate_c`: track the most recent surge date for trend visibility, but it does not feed into the routing score directly.

Account-level intent that "accumulated" from 90 days ago is no longer actionable. Decay it.

---

## What to do when intent data is wrong

It will be wrong sometimes. An account flagged as surging will turn out to be a competitor employee researching, a student writing a paper, or a one-off curiosity.

When sales rejects an intent-driven alert:

1. **Capture the rejection reason.** Build a small picklist in Salesforce: "not in-market," "competitor research," "wrong contact," "account too small," "irrelevant topic."
2. **Aggregate rejection reasons quarterly.** If "irrelevant topic" dominates, retire that topic from the list. If "wrong contact" dominates, your routing is matching surges to the wrong people at the account — adjust persona-mapping logic.
3. **Do not "fix" intent by tightening the model after a single bad alert.** Single bad alerts are noise. Patterns of bad alerts over a quarter are signal.

Continue to [`03-routing-logic.md`](./03-routing-logic.md) for the actual routing matrix and [`04-orchestration-pitfalls.md`](./04-orchestration-pitfalls.md) for failure patterns to avoid.
