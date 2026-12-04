# Weltrade West Africa – Festive Season Tournament — Leaderboard

Public leaderboard: https://isaacwithweltrade.github.io/Weltrade-West-Africa-Festive-Season-Tournament-Leaderboard/

| File | Who uses it | What it does |
|---|---|---|
| `index.html` | Partners | The public leaderboard page |
| `data.js` | Data | Holds all the figures. **The only file you edit each day** |
| `admin.html` | Admin | CSV preview and the daily data generator |
| `README.md` | Everyone | These instructions |

---

## Daily update (every day at 12:00 PM WAT, from 10 Dec 2026)

1. Export the day's figures as a CSV, one row per Affiliate ID, with these columns:

   ```csv
   affiliate_id,net_deposits,ftds,active_clients,spreadpay
   WT100231,12500.00,14,22,640.50
   WT100877,-350.00,3,6,85.10
   ```

   Figures are the totals for the competition window so far, **after** the guardrails have been applied (see Scoring Model below). Header names are flexible: `Affiliate ID`, `Net Deposits`, `FTDs`, `Active Clients` and `SpreadPay` all work. `$` signs and thousand separators are fine.

2. Open `admin.html` (locally or at `…/admin.html` on the live site) and drop the CSV in. The file is read in your browser only. Nothing is uploaded.
3. Check the preview: the messages, the best result per KPI, any tie warnings and the ranking.
4. Confirm the update date and time (defaults to today, 12:00 WAT).
5. Click **Download data.js** (or **Copy to clipboard**).
6. In the GitHub repository, replace `data.js` with the new file and commit (e.g. `Leaderboard update 10 Dec 2026`).
7. GitHub Pages republishes in a minute or two. The page loads `data.js` with a cache-buster, so partners see the new table on refresh.

### Notes

- `data.js` is public. It contains **only** rank, Affiliate ID, the four KPI points and the Total Score. Never put names, emails, client details or raw dollar amounts in it. The admin page warns if an ID contains a space or `@`.
- The admin page blocks duplicate Affiliate IDs (each IB appears once) and flags non-numeric values.
- Negative net deposits are scored as 0. Negative FTDs, active clients or SpreadPay are treated as 0 with a warning.
- Points are rounded to 2 decimals, and the Total Score is the sum of the rounded points, so the public numbers always add up.
- Ties are broken automatically (SpreadPay → FTDs → Net Deposits). Affiliates still tied after all three share a rank and are flagged in red in the admin preview.
- Preview the page with sample rows at `index.html?demo=1`. Until the first update, `data.js` is empty and the page shows "The table opens soon".

### Page features

- Countdown: to kick-off (9 Dec 2026, 00:00 WAT), then to the final whistle (15 Jan 2027, 23:59 WAT), then a "closed / champions crowned" message. Competition progress bar shows the day number.
- Prize cards, plus five dropdown sections: About the competition, How your score is calculated, Competition rules, Key dates (past dates are ticked off automatically), Terms & Conditions.
- Leaderboard last: top-3 podium, search by Affiliate ID, 50 rows at a time with **Show more**, and a podium line separating the top 3 from everyone else. Mobile keeps Rank and Affiliate ID pinned while scrolling sideways.

### Deploying

Settings → Pages → Deploy from branch → `main` / root. All four files sit in the repository root. No build step is needed.

---

# Terms & Conditions

Shown on the public page in the "Terms & Conditions" dropdown. If you edit them, change both places.

_These Terms & Conditions explain how the Weltrade West Africa – Festive Season Tournament works and how winners are selected. They describe Weltrade's internal evaluation process. They are not a contractual offer, and appearing on the leaderboard does not by itself create a right to a prize or any other compensation. Prizes are awarded only on final validated results, as set out in Section 7._

### 1. What this tournament is

Weltrade is running the Weltrade West Africa – Festive Season Tournament (the "Tournament"), a performance competition for Introducing Brokers ("IB" or "partner") in Nigeria and Ghana. Partners are ranked on four KPIs. In each KPI, your result is measured against the best result among all participating partners, so partners of different sizes compete on a fair basis. The four partners with the highest Total Scores, on final validated results, are eligible for the cash prizes in Section 7.

### 2. Who can take part

The Tournament is open to all active Weltrade IBs registered and operating in Nigeria and Ghana. Partners on a sponsorship deal or an exclusive contract with Weltrade are not eligible. Eligible partners take part automatically; no registration is needed. Where eligibility is unclear, Weltrade's decision applies.

### 3. Tournament window

The Tournament starts on 9 December 2026 at 00:00 WAT and closes on 15 January 2027 at 23:59 WAT. Any activity outside this window does not count.

### 4. Your KPIs and what counts

Each partner is measured on four KPIs, counting only clients directly referred by that partner. Each client counts once, towards their direct referring IB only.

- **Net Deposits (45%)**: total client deposits minus total client withdrawals within the window, in USD. A negative result scores 0 points. Deposits must remain in trading accounts for at least 7 days to count.
- **First-Time Deposits, FTDs (25%)**: new clients making their first-ever deposit inside the window. The minimum qualifying first deposit is $20 USD or the local currency equivalent.
- **Active Clients (15%)**: unique referred clients who open and close at least one trade within the window, with a minimum trade volume of 0.10 standard lots per client.
- **SpreadPay Generated (15%)**: total spread-based IB commission earned from client trading in the window, in USD. Trades held for less than 2 minutes are excluded.

### 5. How your score is calculated

For each KPI: KPI points = (your result ÷ best result among all partners) × the KPI's weight. Your Total Score is the sum of your four KPI points, up to a maximum of 100. If two or more partners have exactly the same Total Score, the ranking is decided by (1) higher SpreadPay generated, then (2) a higher number of FTDs, then (3) higher Net Deposits.

### 6. Leaderboard

The leaderboard is published on this page and updated daily at 12:00 PM WAT, starting 10 December 2026. It shows only Rank, Affiliate ID, the four KPI scores and the Total Score. Daily positions are provisional and may change when results are validated. The official data source is Weltrade's reporting system. In the event of any discrepancy, Weltrade's records prevail.

### 7. Prizes

Based on final validated results, Weltrade intends to award the following cash prizes: 1st place $2,000; 2nd place $1,000; 3rd place $500; 4th place $300 (total $3,800 USD). Results are validated and winners announced on 18 January 2027, and prizes are scheduled to be sent on 20 January 2027. Ranking in the Top 4 on the daily leaderboard does not on its own create an entitlement to a prize; prizes are awarded only after validation under Section 8. Prizes are personal to the winning partner, cannot be transferred or exchanged for another benefit, and are paid by a method Weltrade confirms with each winner. Winners are responsible for any taxes or charges that apply to them.

### 8. Conduct and grounds for exclusion

When validating results, Weltrade reserves the right to exclude or disqualify any participant, or any specific clients, FTDs, deposits, withdrawals or trading activity, where there are signs of suspicious, abusive, artificial, fraudulent or manipulative behaviour, or activity inconsistent with normal client behaviour. This includes, for example, self-referral, recycling funds between accounts, or trading designed only to inflate KPIs. Where activity is excluded, scores are recalculated and the ranking adjusted.

### 9. Privacy

No personal details, client names or raw dollar volumes are published. The public leaderboard identifies partners only by their Affiliate ID.

### 10. General provisions

These Terms & Conditions describe Weltrade's internal process for running the Tournament and selecting winners. Weltrade may modify, postpone, suspend or cancel the Tournament, in whole or in part, at its discretion, for business, operational, compliance, regulatory or other reasons, notifying participants through the usual channels. Cancellation, postponement or any change to the Tournament before winners are announced does not create any obligation for Weltrade to provide cash compensation, reimbursement or any alternative benefit. Weltrade's decisions on eligibility, validation and results are final. For questions, contact your Weltrade IB Manager.

Trading involves risk. These Terms & Conditions do not constitute financial advice.

---

# Campaign Summary: Weltrade West Africa – Festive Season Tournament

**Priority:** High
**Target Region:** West Africa (Nigeria, Ghana)
**Requested Budget:** $3,800 USD

## 1. Purpose

Requesting formal approval to launch the Weltrade West Africa – Festive Season Tournament, including its weighted scoring model, anti-fraud guardrails, and total prize budget of $3,800 USD.

**Approvers:** Ricardo Alves, Alena Kazarinova
**Target Approval Date:** 4 Dec 2026

## 2. Campaign Overview

- **Competition Window:** 9 Dec 2026 to 15 Jan 2027
- **Eligibility:** Open to all active Weltrade Introducing Brokers (IBs) registered and operating in Nigeria and Ghana. All partners on sponsorship deals and exclusive contracts are excluded.
- **Public Leaderboard:** Hosted on GitHub Pages (updated daily at 12:00 PM WAT).
- **Privacy & Visibility:** To protect partner privacy, the leaderboard displays only Rank, Affiliate ID, the 4 KPI Scores, and Total Score. No personal details, client names, or raw dollar volumes are exposed publicly.
- **Link:** https://isaacwithweltrade.github.io/Weltrade-West-Africa-Festive-Season-Tournament-Leaderboard/

## 3. Scoring Model (Out of 100 Points)

To ensure fairness across partners of varying sizes, performance is normalized against the top performer in each category rather than using rigid static targets.

| KPI | Weight | Operational Definition | Anti-Abuse / Quality Guardrail |
|---|---|---|---|
| Net Deposits | 45% | Total client deposits minus total client withdrawals within the window (USD). | Negative net deposits default to 0 points. Deposits must remain in trading accounts for at least 7 days. |
| First-Time Deposits (FTDs) | 25% | New clients making their first-ever deposit inside the competition window. | Minimum FTD of $20 USD (or local currency equivalent) to qualify. |
| Active Clients | 15% | Unique referred clients who open and close at least 1 trade within the window. | Minimum trade volume of 0.10 standard lots per client to filter out micro-lot gaming. |
| SpreadPay Generated | 15% | Total spread-based IB commission earned from client trading in the window (USD). | Excludes trades held for less than 2 minutes (anti-scalping/churn filter). |

**Calculation Formula:**

- KPI points = (affiliate's result ÷ best result among all affiliates) × weight
- Total Score = sum of the 4 KPI points (maximum possible score = 100)

**Client Attribution:** Each client counts once toward the direct referring IB.

**Tie-Breaker Rules:** In the event of an exact score tie, ranking is decided by: (1) higher SpreadPay generated, (2) higher number of FTDs, and (3) higher Net Deposits.

## 4. Prize Structure & Budget ($3,800 USD)

| Tier / Place | Reward | Value (USD) |
|---|---|---|
| 1st Place (Grand Champion) | Cash reward | $2,000 |
| 2nd Place (Runner-Up) | Cash reward | $1,000 |
| 3rd Place (Second Runner-Up) | Cash reward | $500 |
| 4th Place (Third Runner-Up) | Cash reward | $300 |
| **Total budget** | | **$3,800** |

## 5. Proposed Timeline

| Date | Milestone |
|---|---|
| Before 4 Dec 2026 | Approval |
| 9 Dec 2026 | Competition opens |
| 10 Dec 2026 | First leaderboard update, then daily |
| 15 Jan 2027 | Competition closes |
| 18 Jan 2027 | Results validated and winners announced |
| 20 Jan 2027 | Prizes sent |

**Approval requested for:** competition rules and scoring model; prize structure and total budget of $3,800; launch on 9 Dec 2026.
