# 04 — Orchestration Pitfalls

Patterns I have seen kill 6sense + Marketo + Salesforce orchestrations after a strong first quarter. Each one looks like a small operational issue. None of them are small.

The orchestration's first quarter is almost always successful — the team is paying attention, the configuration is fresh, alerts get worked. The third quarter is where these pitfalls accumulate and the team quietly stops trusting the system. By the fifth quarter, someone proposes renegotiating the 6sense contract because "we're not getting value." The contract is fine; the operating layer broke.

Each pattern below: what it looks like, why it kills the motion, how to fix or prevent it.

---

## 1. The target account list never gets refreshed

**What it looks like:** the target account list was created when 6sense was implemented. 18 months later, it still has the same accounts. Some have been acquired. Some have churned out of the ICP. Some have a different product line now. Nobody owns the list refresh.

**Why it kills the motion:** the buying-stage signals are evaluated against this list. Stale accounts pollute the signals. Newly-ICP-fit accounts are invisible to the model. Over time, the gap between "what 6sense reports" and "what the team should actually be working" widens.

**Fix:** quarterly refresh ritual. Marketing ops + sales ops + ABM lead, 90 minutes, looking at the current list against the current ICP. Add, remove, retier. Document changes in the ABM wiki.

---

## 2. Alerts go to the wrong rep because territory changed and routing didn't

**What it looks like:** sales reorganized at the start of the quarter. New territory assignments, new account ownership. The routing rules in Marketo still point to the old reps. Some old reps still receive alerts on accounts they no longer own; some new reps receive nothing.

**Why it kills the motion:** alerts that go to the wrong rep get ignored. The new rep does not know they are missing alerts. The old rep does not push back, because "not my account, not my problem." Coverage gaps form silently.

**Fix:** territory changes trigger a same-week update to the routing rules. The RevOps lead owns the reconciliation. A monthly check confirms every assigned account has a working alert path. Build a simple dashboard: "accounts with alerts firing in the last 30 days, by AE." Gaps surface immediately.

---

## 3. SDR queue is overflowing and nobody adjusts the surge threshold

**What it looks like:** the SDR team is receiving 80 intent-based alerts per day. They are working through perhaps 15. The other 65 pile up. Within a month, the team stops opening the alert email because it feels hopeless.

**Why it kills the motion:** under-coverage of alerts is functionally the same as having no alert system. Sales leadership sees the alert volume in the dashboard and assumes coverage. They are wrong.

**Fix:** monthly capacity check. Calculate alerts-per-rep-per-day and compare to the rep's stated capacity. If volume > capacity, *raise the surge threshold* to reduce volume. Lower-quality alerts going unworked is worse than fewer alerts being worked. Sales leadership signs off on threshold changes.

---

## 4. The 6sense buying stage and the lifecycle stage point in opposite directions

**What it looks like:** an account is in 6sense "Decision" stage — strong intent, comparison-stage research signals. But the leads at that account are in Marketo's "early nurture" lifecycle stage, because they haven't individually hit MQL. Marketing keeps sending them top-of-funnel content while the account is buying.

**Why it kills the motion:** the messaging mismatch is visible to the buyer. They are getting "what is marketing automation?" emails while their team is evaluating vendors. The brand looks naive. Worse, the marketing team and the ABM motion are running uncoordinated.

**Fix:** account-stage-aware lifecycle. A lead at a Consideration-stage account is removed from top-of-funnel nurture (or moved to a higher-intent nurture stream) even if their per-person score has not crossed threshold. The Marketo lifecycle program reads the account-stage field and adjusts membership accordingly.

---

## 5. Intent topics never get retired

**What it looks like:** the topic list grew organically over 18 months. There are now 35 active topics. Some were added for a campaign that ended a year ago. Some refer to a product that was sunsetted. Operators have no idea which topics are still meaningful.

**Why it kills the motion:** topic noise. The top-surging-topics field on the account is dominated by stale topics. Sales sees alerts citing topics that are no longer relevant, and learns to discount the topic field.

**Fix:** topic audit every quarter. Pull the topic list. For each, evaluate: how many alerts did this topic drive? How many alerts on this topic were acted on by sales? If the topic is not producing actionable alerts, retire it. Cap the active topic list at 15.

---

## 6. The buying-committee pattern is configured but never fires correctly

**What it looks like:** the team has set up a buying-committee detection rule (2+ known persons at the same account engaged within 14 days). Six months in, nobody has received a buying-committee alert. The rule is not firing.

**Why it kills the motion:** because buying-committee detection is one of the highest-value patterns in ABM, a misconfigured rule is a major missed opportunity. The team is sourcing alerts only at the per-person MQL level and missing account-level buying signals.

**Fix:** test the rule. Pull a list of accounts that *had* 2+ persons engaged in a 14-day window in the last quarter. Compare to the list of accounts that fired the buying-committee alert. If the second list is shorter than the first, the rule is broken. Common causes: persons not being correctly associated to accounts in Marketo, the window being calculated against the wrong field, or the threshold being too high.

---

## 7. AEs receive alerts they don't read

**What it looks like:** Tier 1 AEs receive an account-level visibility alert weekly. They have not opened the email in three months. The data is good; the alert is just one more email in a flooded inbox.

**Why it kills the motion:** alerts that don't get read are alerts that don't drive action. The team is doing the operational work and producing the data, but the human in the loop has dropped out.

**Fix:** consolidate alerts into a Monday-morning ABM digest, *not* daily emails. The digest highlights changes since last week — new accounts at stage X, accounts that advanced, accounts that regressed. Include 1–2 specific recommendations per account. Track open rate on the digest as a leading indicator of whether sales is engaging.

---

## 8. The Marketo program serving the ABM motion gets cloned for every campaign

**What it looks like:** instead of one persistent ABM lifecycle program, the team has cloned the program 14 times for various campaigns. Each clone has slight modifications. Smart campaigns reference different versions. Sync to Salesforce is inconsistent.

**Why it kills the motion:** the ABM motion is a *persistent* operational layer, not a campaign. Cloning it for campaigns destroys the operational continuity. Account-level data flows through the original program and not the clones. Reporting becomes unreliable.

**Fix:** *one* ABM operational program in `[Year]-EVR/OPS/ABM/`. Campaigns are separate programs that *reference* the ABM operational program for member context. The operational program is updated rarely and with care. Campaign programs come and go without touching the operational layer. See [`marketo-naming-conventions/02-programs-and-folders.md`](https://github.com/vadim-koenen/marketo-naming-conventions/blob/main/02-programs-and-folders.md).

---

## 9. No win/loss feedback into the model

**What it looks like:** the 6sense model produces buying-stage classifications. Some accounts buy from us. Some buy from competitors. Some never buy. None of that outcome data ever feeds back into the team's understanding of the model.

**Why it kills the motion:** the team cannot tell if the model is right. Without measuring the relationship between predicted buying stage and actual purchase behavior, the team is operating on faith. After several quarters of faith, the faith erodes — without evidence one way or the other.

**Fix:** quarterly win/loss analysis includes 6sense data:
- What buying stage was each closed-won account in at the start of the cycle? How did the stage progress?
- What buying stage were closed-lost accounts in? Did they advance or stall?
- What buying stage were accounts that never converted? Did they stay in Awareness forever or did they exit the ICP?

This analysis is the only way to know whether the model's stages match reality. Without it, you are operating a system whose outputs you cannot validate.

---

## 10. The "6sense person" inside the company leaves

**What it looks like:** one person on the marketing ops team was the 6sense champion. They configured everything, they understand it, they communicate with the vendor. They leave for another job. Within three months, nobody else can debug the integration.

**Why it kills the motion:** key-person risk. The system becomes unmaintainable. The next person inherits an opaque configuration and either pretends to maintain it (worst case) or rebuilds from scratch (better, but expensive).

**Fix:** documentation discipline from day one. The 6sense configuration, topic list, routing rules, and integration touchpoints are documented in the wiki. The vendor relationship is held by at least two people. Vendor calls have a second attendee from RevOps. Onboarding for new marketing ops hires includes a 6sense walk-through.

---

## How to use this catalog

Once per quarter, walk through the ten pitfalls. Score the team's exposure to each:

- [ ] **Pitfall 1**: target account list refreshed in last 90 days? Y/N
- [ ] **Pitfall 2**: routing reconciled after last territory change? Y/N
- [ ] **Pitfall 3**: alert volume measured against rep capacity in last 30 days? Y/N
- [ ] **Pitfall 4**: lifecycle reads account stage? Y/N
- [ ] **Pitfall 5**: topic list audited in last 90 days? Y/N
- [ ] **Pitfall 6**: buying-committee rule tested in last quarter? Y/N
- [ ] **Pitfall 7**: AE digest open rate above 50%? Y/N
- [ ] **Pitfall 8**: one persistent ABM operational program (not cloned)? Y/N
- [ ] **Pitfall 9**: win/loss analysis includes 6sense stage data? Y/N
- [ ] **Pitfall 10**: at least two people can debug the 6sense integration? Y/N

Anything less than 8/10 is an action list for the next quarter. Most teams I have audited score 4–6 in their second year.

## Contributing

PRs welcome with additional orchestration failure modes — especially ones you have seen kill an otherwise-working 6sense deployment after the first quarter.
