# Routing Rules Matrix

The signed-off source of truth for how 6sense + Marketo + Salesforce route accounts and people in your motion. Copy this file, rename it `routing-matrix-<YYYY-Q>.md`, fill it in with marketing, sales, and ABM leadership in one working session, and version it in your wiki.

If the Marketo or Salesforce configuration disagrees with this document, this document is authoritative. The configuration gets reconciled to the document, not the other way around.

---

## Metadata

- **Version:** ___ (e.g., 2026-Q2-v1)
- **Effective date:** ___
- **Next scheduled review:** ___
- **Document owner:** ____________________

## Account tiers

| Tier | Definition | Account count (current) | Coverage model |
|---|---|---|---|
| Tier 1 | Named strategic | ___ | Named AE + named SDR, 1:1 |
| Tier 2 | Named expansion | ___ | Pooled AE/SDR by region or segment, 1:few |
| Tier 3 | Target (in-ICP, not named) | ___ | Pooled SDR, 1:many |
| Tier 4 | In-ICP, not target | ___ | Inbound only |
| Tier 5 | Out-of-ICP | (excluded from model) | — |

**Tier review cadence:** ___ (quarterly recommended)

**Who can change tier:** ____________________

## ICP definition (snapshot, current version)

- **Industries (in-ICP):** ___
- **Company size (in-ICP):** ___ employees / ___ revenue
- **Geography (in-territory):** ___
- **Buyer role / function (target persona):** ___
- **Buyer seniority (target):** ___

ICP version: ___ Signed off by: ___ Date: ___

## Routing matrix — Tier 1 (Named Strategic)

| Buying stage | Person signal | Recipient | SLA | Channel |
|---|---|---|---|---|
| Target | Any | Owner AE | Weekly digest | Email digest |
| Awareness | Person MQL | Owner AE | 24 hr | Email + Slack |
| Awareness | Buying committee | Owner AE | 48 hr | Email + Slack |
| Consideration | Any engagement | Owner AE | 24 hr | Email + Slack |
| Decision | Any | Owner AE + Sales VP | Same-day | Email + Slack + SFDC alert |
| Purchase | Any | Owner AE + Sales leadership | Immediate | All channels |

## Routing matrix — Tier 2 (Named Expansion)

| Buying stage | Person signal | Recipient | SLA | Channel |
|---|---|---|---|---|
| Target | Any | Pooled visibility | Weekly digest | Digest only |
| Awareness | Person MQL | Pooled SDR queue | 48 hr | Email + SFDC |
| Awareness | Buying committee | Pooled AE queue | 72 hr | Email + SFDC |
| Consideration | Person MQL or primary signal | Pooled SDR + AE | 24 hr | Email + Slack + SFDC |
| Consideration | Account surge only | Pooled SDR (research only) | n/a | Digest |
| Decision | Any | Pooled SDR + AE | 24 hr | Email + Slack + SFDC |

## Routing matrix — Tier 3 (Target, not named)

| Buying stage | Person signal | Recipient | SLA | Channel |
|---|---|---|---|---|
| Target | Any | (nurture only) | n/a | n/a |
| Awareness | Person MQL | SDR queue | 48 hr | Email + SFDC |
| Consideration | Person MQL | SDR queue (priority) | 24 hr | Email + SFDC |
| Decision | Person MQL | SDR queue (high priority) + AE notified | 24 hr | Email + Slack + SFDC |

## Routing matrix — Tier 4 (Inbound, not target)

| Person signal | Recipient | SLA | Channel |
|---|---|---|---|
| Person MQL (standard) | Inbound SDR queue | 48 hr | Email + SFDC |
| Primary signal (demo / contact-sales) | Inbound SDR queue (priority) | 24 hr | Email + Slack + SFDC |

## Suppression overrides

Suppress all alerts when:

- [ ] Open opportunity exists on the account → enrich AE record, no new alerts
- [ ] Account in no-contact period (legal, customer request)
- [ ] Account is a current customer in non-expansion motion
- [ ] Person was MQL-rejected within last ___ days
- [ ] Person hard-bounced or marked competitor
- [ ] Person unsubscribed
- [ ] ___ (other team-specific rule)

## Alert content requirements

Every alert must include:

- [ ] Person name + title + company
- [ ] BehaviorScore + FitScore
- [ ] Account tier + 6sense buying stage
- [ ] Top 3 surging intent topics (account-level)
- [ ] Last 5 first-party signals from this person
- [ ] Direct links to person record, account record, recent program memberships
- [ ] Recommended next step (when known)

Alerts that do not include all of the above are not ready for production. The cost of a missing field is one outreach that goes badly because the rep didn't have context.

## SLA enforcement

| Multiplier | Action |
|---|---|
| 1.5× SLA | Notification to rep's manager |
| 2× SLA | Notification to sales leadership |
| 3× SLA | Notification to RevOps; reroute alert |

**SLA enforcement starts:** ___ (date)

**Sign-off for enforcement:** ____________________ (VP Sales)

## Topic list (current)

| Topic | Category (solution / problem / competitive) | Date added | Last reviewed |
|---|---|---|---|
| ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ |

(15 max.)

**Topic surge threshold:** ___ (calibrated to motion: high-volume = lower; low-volume = higher)

**Topic review cadence:** quarterly

## Buying-committee detection

- **Window:** ___ days
- **Threshold:** ___ unique persons with at least ___ secondary signal(s) in window
- **Action:** Account-level alert (no per-person duplication)

## Win/loss feedback loop

- [ ] Closed-won deals tagged with 6sense buying-stage history? Y/N
- [ ] Closed-lost deals tagged similarly? Y/N
- [ ] Quarterly win/loss review includes 6sense data? Y/N
- [ ] Topic and stage-effectiveness review run quarterly? Y/N

## Pitfalls audit (from `04-orchestration-pitfalls.md`)

| Pitfall | Current status | Owner | Action |
|---|---|---|---|
| 1. Account list refresh | Y / N | ___ | ___ |
| 2. Territory-routing sync | Y / N | ___ | ___ |
| 3. Capacity vs. volume | Y / N | ___ | ___ |
| 4. Lifecycle reads account stage | Y / N | ___ | ___ |
| 5. Topic list audit | Y / N | ___ | ___ |
| 6. Buying-committee rule tested | Y / N | ___ | ___ |
| 7. AE digest engagement | Y / N | ___ | ___ |
| 8. Single ABM operational program | Y / N | ___ | ___ |
| 9. Win/loss feedback | Y / N | ___ | ___ |
| 10. Two-person 6sense knowledge | Y / N | ___ | ___ |

Score: ___ / 10. Anything below 8 → action list for this quarter.

---

## Sign-off

This routing matrix is the agreed system of record for the period stated above.

- [ ] VP Marketing: ______________________________ Date: ___________
- [ ] VP Sales: ______________________________ Date: ___________
- [ ] ABM Program Lead: ______________________________ Date: ___________
- [ ] Marketing Ops Lead: ______________________________ Date: ___________
- [ ] Sales Ops / RevOps Lead: ______________________________ Date: ___________

## Version history

| Version | Date | Changes | Approved by |
|---|---|---|---|
| ___ | ___ | ___ | ___ |
| ___ | ___ | ___ | ___ |
