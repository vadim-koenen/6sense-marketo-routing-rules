# 01 — Account Buying Stage Mapping

6sense classifies accounts into one of five buying stages: **Target**, **Awareness**, **Consideration**, **Decision**, and **Purchase**. The platform documentation explains what each stage *means* in the model. This file is about what to *do* when an account enters each stage.

The most common 6sense failure is treating buying stage as a label rather than as an action trigger. An account that surfaces in "Decision" should not just be tagged; specific things should *happen* — and the team should be able to say, in advance, what those things are.

If you cannot describe a concrete action for each buying stage, the platform is not yet operationally integrated. It is decoratively integrated.

---

## Stage: Target

**What 6sense thinks this means:** the account is in the target account list, but is showing no measurable intent or research activity. The account is in the ICP, but is not in-market.

**What we do:**

- **Marketing actions:**
  - Include the account in always-on awareness campaigns (paid social, display, sponsored content) at low frequency.
  - Do not send 1:1 sales outreach.
  - Do not send any "we've noticed you researching us" messaging — there is nothing to notice.
  - Use this stage to *build* familiarity, so when the account moves to Awareness, the brand is already familiar.

- **Sales actions:**
  - For named accounts, the assigned rep may do *very light* relationship-building (LinkedIn connection request, comment on the company's content) but not sales pitches.
  - For non-named target accounts, no proactive outreach. Wait for the stage to advance.

- **Operational rules:**
  - Account-level dashboard inclusion: yes, in the "monitored" category.
  - Email frequency cap: low (e.g., 1 marketing touch per week max).
  - Lifecycle implications: leads from this account stay in nurture, regardless of behavior score, unless they hit a primary signal (demo request, contact-sales form) on their own.

---

## Stage: Awareness

**What 6sense thinks this means:** the account is showing early research signals. People at the account are visiting the website, downloading early-stage content, or engaging with intent topics related to the problem space (but not yet our solution).

**What we do:**

- **Marketing actions:**
  - Increase ad frequency on the account. Move from low-frequency awareness ads to mid-frequency thought-leadership content ads.
  - Begin sending the account's known contacts into a category-education nurture (problem-space content, not product-feature content).
  - Avoid demo-request CTAs in early-stage messaging. The account is researching, not evaluating.

- **Sales actions:**
  - For named accounts: the assigned SDR (or AE for high-tier accounts) gets an alert that the account has moved to Awareness. The expected action is light *research* — review what we know about the account, look at the recent intent topics, prepare a relevant insight to share when the moment comes.
  - For non-named: no individual outreach yet, but the account is added to a sales-monitored list for visibility.

- **Operational rules:**
  - Account-level dashboard: yes, "actively monitoring" category.
  - Email frequency cap: medium (2–3 touches per week, depending on engagement).
  - Lifecycle implications: leads from this account who hit MQL thresholds via their *own* behavior should still be MQL'd — but the alert can be enriched with the account-stage context.

---

## Stage: Consideration

**What 6sense thinks this means:** the account is actively comparing solutions. They are visiting category-comparison pages, downloading product-feature content, and engaging with intent topics that include competitor names.

**What we do:**

- **Marketing actions:**
  - Shift the ad mix from thought-leadership to product-differentiation content. The account is now evaluating; the message has to be about why us.
  - Send the account's known contacts into a product-focused nurture — feature-led content, technical deep-dives, case studies in their vertical.
  - Begin sending direct mail or high-touch outreach for high-tier accounts (this is the right stage for premium touches — earlier is wasted, later is reactive).

- **Sales actions:**
  - For named accounts: assigned AE (not just SDR) gets a Consideration-stage alert. Expected action is *first proactive outreach* — a tailored message referencing the specific intent signals (without being creepy about it: "I saw an uptick in research from your team on X" is fine; "I see Joe visited page Y" is not).
  - For non-named: the SDR queue gets these accounts for active prospecting. Outreach within five business days.

- **Operational rules:**
  - Account-level dashboard: yes, "active opportunity preparation" category.
  - Email frequency cap: medium-high (3–5 touches per week, mix of marketing and 1:1).
  - Lifecycle implications: MQLs from this account are *prioritized* in the sales queue. They get faster SLA, and the alert is enriched with full account context.

---

## Stage: Decision

**What 6sense thinks this means:** the account is making a vendor decision. Pricing-page visits, ROI-calculator engagement, late-stage content (security/compliance docs, customer references). This is the highest-intent stage before purchase.

**What we do:**

- **Marketing actions:**
  - Suppress all generic-mass marketing to this account. The account is in active evaluation; cluttering inboxes with newsletters distracts from the sales motion.
  - Send sales-enablement content directly to the AE for use in the conversation, not to the account by mass email.
  - Activate competitive-differentiation messaging on paid channels — the account is comparing, and you want to own the air around them.

- **Sales actions:**
  - For named accounts: the AE should already be in active conversation. If not, this is an escalation — why is an account in Decision stage with no active sales motion? Flag for sales leadership.
  - For non-named that have entered Decision: this is the highest-priority bucket. SDR follow-up within 24 hours. Escalation to AE within 48 hours if engaged.

- **Operational rules:**
  - Account-level dashboard: yes, "active opportunity / decision stage" category.
  - Email frequency cap: low (suppress mass marketing; high-touch only).
  - Lifecycle implications: any MQL from this account is treated as an SAL escalation. The standard MQL → SAL handoff is compressed.

---

## Stage: Purchase

**What 6sense thinks this means:** the account is purchasing. Intent signals are at their peak (often including legal-page visits, contract-related content, security documentation downloads).

**What we do:**

- **Marketing actions:**
  - All mass marketing is suppressed. The account is buying; do not interrupt.
  - Sales gets full access to all signals; marketing is in support mode only.
  - For accounts that did not purchase from us (but purchased from a competitor): this is the moment to flag the loss for the win/loss analysis. We did not get to Purchase stage with this account; what does our funnel look like for them?

- **Sales actions:**
  - For named accounts: an active opportunity should exist in Salesforce. If not, escalate immediately — the account is buying without us in the conversation.
  - For non-named: this is too late to start an outbound motion in most cases. Focus on capturing the data for the next cycle.

- **Operational rules:**
  - Account-level dashboard: yes, "active opportunity / closing" or "competitive loss / re-engage in 6 months."
  - Email frequency cap: full suppression of mass marketing.
  - Lifecycle implications: post-purchase (won), the account moves to a customer-marketing motion. Post-purchase (lost), the account moves to a 6-month dormancy and re-evaluation.

---

## When the buying stage and the behavior signal disagree

Buying stage is account-level. Behavior signal is person-level. They can — and routinely do — point in different directions.

Scenarios and what to do:

- **Account in Target, person hits primary signal:** treat the person as you would any inbound primary-signal lead. MQL them, route to sales. The account stage does not override the person's explicit action. (Though the alert can be enriched with the context: "individual demo request; account is not yet in-market at the account level.")
- **Account in Decision, person is unengaged:** the buying group at the account is active, but this particular person is not the buyer. Continue to nurture; do not artificially escalate their lifecycle just because the account is hot. ABM motion picks up the account; lifecycle motion stays normal for this person.
- **Account in Awareness, multiple people hit secondary signals together:** the buying group is forming. This is a buying-committee signal — escalate to the AE even if no individual has hit MQL on their own. This is one of the highest-value patterns 6sense detects, and it is often missed by teams who orchestrate only on per-person MQL.

The general principle: account-level signals enrich the routing decision but do not override the person's explicit actions. A person who has not done anything does not become an MQL because their company is hot. But a buying committee — multiple people at the same account moving at the same time — is an account-level pattern that *should* override the per-person scoring model.

See [`03-routing-logic.md`](./03-routing-logic.md) for the full matrix.

---

## What changes with the account list

Buying stages only apply to accounts in the target account list. Out-of-list accounts do not have a 6sense stage — they have whatever lifecycle stage their behavior puts them in.

This is fine, but it has an implication: the target account list is the lever that determines what 6sense even talks about. If the list is wrong (too narrow, too broad, out of date), the buying-stage signals are operating on the wrong inputs.

Audit the target account list quarterly. Pair this with the ICP review from [`scoring-model-design-patterns/03-fit-scoring-patterns.md`](https://github.com/vadim-koenen/scoring-model-design-patterns/blob/main/03-fit-scoring-patterns.md). The list and the ICP should agree.

Continue to [`02-intent-signal-handling.md`](./02-intent-signal-handling.md) for intent topics and surge signals.
