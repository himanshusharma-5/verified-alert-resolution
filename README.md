# Verified Alert Resolution

Alert triage workflow. Product Management Trainee case study by Himanshu Sharma.

**Figma prototype, 3 screens, clickable:** https://www.figma.com/design/KeVpeQ1pZhZDHtR4ZCW04A

Click path: any alert row or "Open investigation" goes to Screen 2. "Recommend action" goes to Screen 3. Back buttons and the top steps work too.

## The idea in one line
An alert cannot close until the fix is verified.

## Problem
Security engineers get more alerts than they can investigate properly. Every alert asks three questions: which one first, is it real, and what fix is safe in production? Today the evidence, the owner and the fix live in different tools. Worse, an alert can be closed because someone marked a task done, not because the risk is gone.

## User
A cloud security engineer who watches clusters, cloud accounts and workloads, works with DevOps, and answers for response times and audit records.

In one line: when an alert fires, help me understand the risk, see the evidence, and fix it safely.

The pain points here are assumptions from a one day case study, not customer research. I would validate them in week one with five to eight engineer interviews and a baseline of resolution time and reopened findings.

## The three screens
One scenario runs through all three: an unexpected process inside a production container.

### 1. Queue
![Queue](screens/1-queue.png)

Alerts sorted by risk, where risk means severity, exposure, asset criticality and exploitability together. The reason for the order is shown on screen. Owner, age and SLA sit on every row, so an unassigned critical alert cannot hide.

### 2. Investigate
![Investigate](screens/2-investigate.png)

Evidence first, action later. A short timeline, a check for approved changes, blast radius and confidence. The screen answers one question: is this real, or expected behaviour?

### 3. Resolve
View Screen 3 in the [Figma prototype](https://www.figma.com/design/KeVpeQ1pZhZDHtR4ZCW04A) (third frame, Resolve).

The recommended fix, its effect on production, and who must approve it. Then the core idea: the alert cannot close until the system checks again and the fix is verified. Requested, approved, executed and verified are four different states.

## Decisions and prioritisation
Approval is the hard trade off. No approval risks production. Mandatory approval slows a real incident. So approval scales with impact: a reversible fix needs no approval, a disruptive fix needs a senior, and an active compromise has a break glass path where the engineer acts at once, the senior is notified immediately, and a review afterwards is mandatory.

- **Must have:** risk ranked queue with reasons, evidence timeline, asset context, recommended action with impact, owner and status, approval states, verification before closure, audit trail.
- **Should have:** related alerts, notes, ticket integration, false positive feedback.
- **Could have:** AI summaries, suggested queries.
- **Not now:** fully automatic remediation, a new detection engine, replacing the SIEM.

The order is deliberate. Finish the loop from alert to verified fix first. Add intelligence after the loop works.

## Success metrics
Measure outcomes, not clicks. Baseline first, then compare like with like.

- Time to triage: alert available to first assessment. Should fall.
- Time to resolve: alert created to verified resolution. Should fall.
- Reopened findings: closed alerts that come back. Should fall. This stops the team gaming faster closure.
- Remediation success and SLA compliance. Should rise, with failed fixes counted openly.

## Development action items
- **Backend:** alert and asset APIs, a clear state machine for requested, approved, executed, verified and closed, assignment, remediation calls that cannot run twice by accident, approval and break glass records, protected audit history.
- **Frontend:** filterable queue, risk factors, timeline, impact confirmation, verification states, and honest loading, empty, error and no permission states.
- **Safety:** role based access, permission checks for disruptive actions, timestamps on stale evidence, and a retry or escalation path when a fix fails.

## Files
- `verified-alert-resolution-one-page.pdf` is the one page write-up.
- `verified-alert-resolution-one-page.tex` is its LaTeX source.
- `screens/` holds the three screen images.

## Background
This builds on my earlier work: Fieldnote, a cybersecurity investigation workspace; ShieldPay, an escrow system where nothing is released until conditions are verified, which is the same logic as the verification step here; and Samvaad, where I ran over 100 survey responses and designed over 30 Figma screens.

All data in the prototype is illustrative.
