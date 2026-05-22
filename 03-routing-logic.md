# 03 — Routing Logic

The actual routing matrix. Who gets what, when, and how.

This is the document the team agrees on. The Marketo and Salesforce configuration is the *implementation* of this document; if the two diverge, the document is the source of truth and the configuration gets reconciled.

If your team does not have a routing matrix written down, signed off by marketing and sales, the routing rules in your platforms are tribal knowledge. They will drift, conflict with each other, and eventually produce alerts that nobody trusts.

---

## The two dimensions of the routing decision

Every routing decision is the intersection of:

1. **Account context**: target account tier, current buying stage, presence/absence of an open opportunity, account ownership.
2. **Person context**: their fit score, their behavior score, their persona match, and any direct primary signals (demo request, contact-sales).

A working routing matrix considers both. A broken routing matrix considers only one.

---

## Account tiers

Define account tiers before defining routing. Tiers determine the depth of treatment the account warrants.

Suggested baseline (your motion may differ):

| Tier | Description | Coverage |
|---|---|---|
| **Tier 1** | Named strategic accounts. Top 100–300 accounts in your TAM. | Each account has a named AE and SDR. 1:1 personalization. |
| **Tier 2** | Named expansion accounts. Important but not strategic. Top 500–1,500 in your TAM. | Pooled AE coverage by region or segment. 1:few personalization. |
| **Tier 3** | Target accounts (in ICP but not named). | Pooled SDR coverage. 1:many programs. |
| **Tier 4** | In-ICP but out-of-target-list. | Inbound only; no proactive outreach. |
| **Tier 5** | Out-of-ICP. | Excluded from the model. |

Tier is determined at the account level and stored in `ABM_AccountTier_c`. Tier rarely changes — quarterly review at most.

---

## The routing matrix

For each combination of account tier + buying stage + person signal, define the action. The matrix below is a starting point; calibrate to your sales capacity.

### Tier 1 (Named Strategic)

| Buying stage | Person signal | Action |
|---|---|---|
| Target | Any | Owner AE gets account-level visibility alert weekly. No per-person MQL routing — AE owns the conversation. |
| Awareness | Person hits MQL on own behavior | MQL alert to AE *plus* account context (stage, top topics). 24-hr SLA. |
| Awareness | Buying committee pattern (2+ persons engaged) | Account-level alert to AE. 48-hr SLA to engage account. |
| Consideration | Any person engagement | Account-level alert. AE engages within 24 hrs. |
| Decision | Any signal | Immediate alert. AE engagement same-day. If no open opportunity, escalate to sales leadership. |
| Purchase | Any signal | Confirm opportunity status. If no open opportunity, urgent escalation. |

For Tier 1, the *account* is the unit of work, not the person. MQL alerts get enriched with account context but the AE owns the account-level motion regardless.

### Tier 2 (Named Expansion)

| Buying stage | Person signal | Action |
|---|---|---|
| Target | Any | Account in pooled AE/SDR visibility list. No proactive outreach. |
| Awareness | Person hits MQL | MQL alert to pooled SDR queue. 48-hr SLA. |
| Awareness | Buying committee pattern | Account-level alert to pooled AE. 72-hr SLA. |
| Consideration | Person hits MQL or any primary signal | MQL alert with priority flag. 24-hr SLA. |
| Consideration | Account-level surge only (no person engagement) | Light account alert to pooled SDR. Research and prepare; no outreach until person engagement. |
| Decision | Any signal | Priority MQL alert. SDR engages within 24 hrs, AE follow-up within 48 hrs. |

### Tier 3 (Target accounts, not named)

| Buying stage | Person signal | Action |
|---|---|---|
| Target | Any | No proactive outreach. Standard nurture only. |
| Awareness | Person hits MQL | Standard MQL alert to SDR queue. 48-hr SLA. |
| Consideration | Person hits MQL | Priority MQL alert. 24-hr SLA. |
| Decision | Person hits MQL | High-priority MQL alert. 24-hr SLA with leadership visibility if not actioned. |

### Tier 4 (In-ICP, not target)

| Buying stage | Person signal | Action |
|---|---|---|
| (No 6sense stage — not in account list) | Person hits MQL | Standard inbound MQL alert. Standard SLA. |
| | Person hits primary signal (demo, contact-sales) | Inbound priority MQL. 24-hr SLA. |

Tier 4 is the standard inbound motion. ABM signals do not apply.

### Tier 5 (Out-of-ICP)

Excluded from the model. No routing, no alerts. Suppressed from sales work.

---

## Suppression overrides

Suppress all alerts when:

- **Open opportunity exists on the account.** The owning AE already has the relationship. New alerts on the same account go *to the AE for context*, not to the SDR queue for new outreach.
- **Account is in a no-contact period.** Some accounts request to not be contacted (post-loss, compliance reasons, legal hold). Honor this absolutely.
- **Account is a customer in a non-expansion motion.** Customer-marketing rules apply; new-business routing is paused.
- **Recently rejected MQL within 60 days.** Per-person rule from the scoring model — do not re-alert on accumulated behavior alone.

These suppressions apply *before* the routing matrix. The matrix does not see suppressed alerts.

---

## How alerts are delivered

Per-person MQL alerts:
- Sent to the routed rep's email
- Posted to a Slack channel (per-team) for visibility
- Created as a Lead/Contact ownership change + Task in Salesforce

Account-level alerts (buying committee, account stage change):
- Sent to the owner AE for Tier 1/2
- Sent to a pooled queue for Tier 3
- Created as a "Account Insight" record in Salesforce (custom object or note)
- Posted to a dedicated Slack channel for ABM motions

Alert content (regardless of type) includes:

- Person name, title, account
- BehaviorScore, FitScore
- Account tier, buying stage
- Top 3 intent topics surging
- Recent activity (last 5 first-party signals)
- Link to person record, account record, recent campaign membership

This is *the* place teams cut corners. An MQL alert that says only "Joe Smith hit MQL" is operationally useless. The alert should give the rep enough context to do the outreach without leaving the alert.

---

## SLA enforcement

A routing matrix is only as good as the SLA that enforces it. Without enforcement, even well-routed alerts pile up.

For each tier-stage combination, the SLA is documented. Enforcement runs nightly:

- For each alert created in the last 48 hours, check whether the assigned rep has taken a corresponding action in Salesforce (Task closed, opportunity created, lead status changed, or explicit rejection).
- For alerts past SLA without action, escalate:
  - 1.5× SLA: notification to rep's manager
  - 2× SLA: notification to sales leadership
  - 3× SLA: notification to RevOps, reroute the alert

These thresholds and escalations need to be agreed in writing by sales leadership *before* enforcement goes live. SLA enforcement that surprises sales leaders produces backlash within a week.

---

## Documentation and sign-off

The routing matrix is documented in `templates/routing-rules-matrix.md`. Signed off by:

- VP Marketing
- VP Sales
- ABM Program Lead
- Marketing Ops Lead
- Sales Ops Lead

Quarterly review. Changes require re-sign-off.

If the routing matrix is not signed off by both sides, the routing system has no agreed source of truth. Whatever Marketo and Salesforce are doing today is the de-facto matrix, and it is probably wrong somewhere.

---

## Edge cases

A few patterns that don't fit cleanly in the matrix:

- **A person at a Tier 1 account moves to a Tier 3 account.** Job-change detected. The person inherits the new account's tier from their next signal forward. Historical activity stays attributed to the old account.
- **A Tier 3 account becomes Tier 1 mid-quarter.** Tier promotion goes through quarterly review only — except in clear strategic events (signed deal, executive endorsement, acquisition target). Document the override.
- **The account has multiple opportunities (parent-child, divisions).** Route to the AE owning the opportunity *most* aligned with the buying stage. If no opportunity is yet open, route to the AE owning the parent account.
- **The intent surge is on a competitive topic but the account is a current customer.** Treat as a *churn risk* signal, not a new-business signal. Route to the CSM, not to the AE.

Continue to [`04-orchestration-pitfalls.md`](./04-orchestration-pitfalls.md) for the patterns that kill orchestrations after a strong launch.
