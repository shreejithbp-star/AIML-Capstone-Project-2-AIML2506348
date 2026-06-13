# Manual Review Cases
## D2C Customer Churn Capstone — Part 2

**Snapshot Date:** 2025-09-30  
**Purpose:** 10 customers where the retention decision is not straightforward — they present contradictory or ambiguous signals requiring human judgement beyond the segment label alone.

---

## How to Read This Document

Each case shows:
- Raw data values from the dataset
- Why the decision is ambiguous
- Recommended action and reasoning
- Confidence level (Low / Medium / High)

---

## Case 1 — CUST00091
**Segment:** At-Risk | **Churn Label:** 0 (did NOT churn)

| Metric | Value |
|---|---|
| Recency | 90 days |
| Frequency | 4 orders |
| Monetary | ₹3,727 |
| R/F/M Scores | 2 / 3 / 4 |
| RFM Total | 9 |
| Loyalty Tier | **Platinum** |
| Avg Discount | 16.5% (low — not discount-driven) |
| Return Rate | 0% |
| Ticket Count | 1 (late delivery, sentiment +0.12) |
| Sessions (30d) | 9 |
| Last Visit | 11 days ago |
| Last Campaign | free_shipping |

**Why This is Ambiguous:**  
CUST00091 is classified as At-Risk due to 90-day recency, but almost every other signal is healthy. They are **Platinum loyalty tier**, have zero returns, a low discount dependency, 9 sessions in the last 30 days, and visited just 11 days ago. Their RFM score of 9 is near-Champion territory — only the recency score (R=2) dragged them down. The single ticket (late delivery) had a mildly positive sentiment.

**What I Would Do:**  
Do **not** treat this customer like a standard At-Risk case. The Platinum tier and active web presence suggest the 90-day order gap may reflect natural purchase cadence for their preferred category (Skin Care products often last 2–3 months). I would send a **gentle replenishment nudge** — "Running low on your Skin Care favourites?" — with no discount, just a timely reminder. High confidence this customer will reorder without incentivisation. **Priority: Low-cost touch, no discount needed.**

**Confidence:** High

---

## Case 2 — CUST00116
**Segment:** At-Risk | **Churn Label:** 1 (churned)

| Metric | Value |
|---|---|
| Recency | 143 days |
| Frequency | 6 orders |
| Monetary | ₹5,636 |
| R/F/M Scores | 1 / 4 / 4 |
| RFM Total | 9 |
| Loyalty Tier | Not Enrolled |
| Avg Discount | 18.7% |
| Return Rate | 0% |
| Ticket Count | 0 |
| Sessions (30d) | 10 |
| Last Visit | 26 days ago |
| Campaign | new_launch |

**Why This is Ambiguous:**  
This is a high-value customer (₹5,636, 6 orders, F=4, M=4) who has been browsing actively (10 sessions, visited 26 days ago) but hasn't ordered in 143 days. They have **zero complaints, zero returns** and respond to new-launch campaigns. They are not enrolled in the loyalty programme despite being a significant buyer. They actually churned — but the signals don't explain why.

**What I Would Do:**  
This customer is a top priority. The 143-day recency despite active browsing suggests **comparison shopping or price hesitation**. I would: (1) Immediately enrol in the loyalty programme with a Gold welcome offer — this costs nothing but adds perceived value, and (2) send a personalised "Here's what's new in Hair Care" email leveraging their preferred category + campaign click history. The absence of loyalty enrolment for a ₹5,636 spender is a CRM failure. **Priority: High — high-value, fixable.**

**Confidence:** Medium

---

## Case 3 — CUST00001
**Segment:** High-Value Unhappy | **Churn Label:** 1 (churned)

| Metric | Value |
|---|---|
| Recency | 107 days |
| Frequency | 6 orders |
| Monetary | ₹2,956 |
| R/F/M Scores | 2 / 4 / 3 |
| RFM Total | 9 |
| Loyalty Tier | Silver |
| Avg Discount | 36.3% (HIGH) |
| Return Rate | 16.7% (1 of 6 returned) |
| Ticket Count | 2 (damaged_item + payment_issue) |
| Neg Ticket Rate | 50% |
| Sessions (30d) | 1 |
| Last Visit | 20 days ago |
| Campaign | welcome_offer |

**Why This is Ambiguous:**  
This customer is in High-Value Unhappy — and they did churn. But the picture is complex: they had 6 orders and spent ₹2,956, showing genuine engagement. However, they have a damaged_item AND payment_issue ticket, 50% negative sentiment, a 36% avg discount dependency, and only 1 session in the last 30 days. The combination of service failure + discount dependency makes this harder than a pure "service recovery" case.

**What I Would Do:**  
Service recovery must come first. A proactive outreach acknowledging the damaged item and payment issue with a concrete resolution (refund confirmation / product replacement) should happen before any discount or reactivation offer. However, given the high discount dependency, I would **not** offer a blanket 30% discount — this rewards the wrong behaviour. Instead: resolve the complaint, then offer loyalty tier upgrade (Silver → Gold) as the value exchange. **Priority: High — service recovery first, discount second.**

**Confidence:** Medium

---

## Case 4 — CUST00012
**Segment:** High-Value Unhappy | **Churn Label:** 1 (churned)

| Metric | Value |
|---|---|
| Recency | 50 days |
| Frequency | 2 orders |
| Monetary | ₹2,052 |
| R/F/M Scores | 3 / 2 / 3 |
| RFM Total | 8 |
| Loyalty Tier | Not Enrolled |
| Avg Discount | 29.5% |
| Return Rate | 0% |
| Ticket Count | 1 (damaged_item) |
| Neg Ticket Rate | 100% |
| Avg Sentiment | -0.12 |
| Sessions (30d) | 3 |

**Why This is Ambiguous:**  
Only 2 orders but ₹2,052 in spend — potentially a high LTV customer early in their journey. Zero returns but 1 damaged item ticket with 100% negative ticket rate and -0.12 sentiment. The frustrating part: this customer was not enrolled in loyalty despite spending ₹2,000+, never received a proper service recovery, and still visited 3 times in 30 days. They churned despite remaining digitally present.

**What I Would Do:**  
The **single point of failure** here is the damaged_item experience without resolution. This customer may have written off the brand after just 2 orders based on one bad experience. I would: issue a proactive apology email with a replacement product or store credit (₹200–300), and simultaneously enrol in the loyalty programme. The investment (≈₹300) vs. potential LTV if retained (could be a high-frequency buyer) is strongly positive. **Priority: Medium-High — low cost to fix, high upside.**

**Confidence:** Medium

---

## Case 5 — CUST01180
**Segment:** New Customers | **Churn Label:** 0 (did NOT churn)

| Metric | Value |
|---|---|
| Recency | 23 days |
| Frequency | 2 orders |
| Monetary | ₹2,329 |
| Days Since Signup | 55 days |
| Loyalty Tier | Gold |
| Return Rate | **100%** (both orders returned) |
| Ticket Count | 2 (late_delivery) |
| Neg Ticket Rate | 100% |
| Avg Sentiment | -0.37 |
| Sessions (30d) | 2 |
| Campaign | welcome_offer |

**Why This is Ambiguous:**  
This customer returned **100% of their orders** and raised 2 tickets — yet they did **not** churn in the target window. This is a significant contradiction. They're Gold loyalty tier (enrolled despite being new — 55 days old), suggesting they may have enrolled via a referral or promotional sign-up. They're still buying despite 100% returns — unusual. Either they are testing products (common in Skin Care) or have a fulfilment issue that keeps getting resolved.

**What I Would Do:**  
Do NOT treat this as a win. A 100% return rate is unsustainable and unprofitable even if they're technically "retained." I would: (1) investigate the return reason — if product mismatch, offer a personalised product consultation, (2) if fulfilment issue, flag to operations, (3) monitor their next order closely before spending further campaign budget. **Do not escalate to a high-cost campaign** — their "non-churn" may be transient. **Priority: Medium — monitor and investigate before committing resources.**

**Confidence:** Low

---

## Case 6 — CUST01474
**Segment:** New Customers | **Churn Label:** 1 (churned)

| Metric | Value |
|---|---|
| Recency | 61 days |
| Frequency | 2 orders |
| Monetary | ₹959 |
| Days Since Signup | 67 days |
| Loyalty Tier | Not Enrolled |
| Return Rate | 50% (1 of 2 returned) |
| Ticket Count | 2 (wrong_item, refund_delay) |
| Neg Ticket Rate | 100% |
| Avg Sentiment | -0.74 (very negative) |
| Sessions (30d) | 8 |
| Last Visit | 0 days ago (visited on snapshot date) |
| Reopen Rate | 50% |

**Why This is Ambiguous:**  
8 sessions and visited on the snapshot date itself — highly engaged digitally — but their two orders resulted in a wrong_item, a refund_delay, 50% returns, and -0.74 sentiment (very negative). They churned. The digital engagement suggests **intent to buy** but failed fulfilment experiences drove them away. This is a systemic failure, not a discount problem.

**What I Would Do:**  
This customer's issue is entirely operational, not motivational. Any campaign spend is wasted until the wrong_item and refund_delay are resolved. I would: (1) flag this case to operations for refund completion, (2) send a human-written apology (not template), (3) once resolved, offer a re-engagement incentive. Given their active browsing, they may return if trust is restored. **Priority: Medium — fix operations first, then re-engage.**

**Confidence:** Medium

---

## Case 7 — CUST00047
**Segment:** Dormant | **Churn Label:** 1 (churned)

| Metric | Value |
|---|---|
| Recency | 204 days |
| Frequency | 1 order |
| Monetary | ₹764 |
| Loyalty Tier | **Gold** |
| Return Rate | 0% |
| Ticket Count | 0 |
| Sessions (30d) | 2 |
| Last Visit | 36 days ago |
| Days Since Signup | 278 days |
| Campaign | free_shipping |

**Why This is Ambiguous:**  
Dormant — but Gold loyalty tier with no complaints and no returns. They signed up 278 days ago, placed exactly 1 order (₹764), and haven't been back in 204 days. Gold tier suggests they either enrolled at signup or have activity on another channel. With 2 sessions last month and a visit 36 days ago, they're not completely gone — they're browsing, just not buying.

**What I Would Do:**  
The Gold tier is the key signal here. Enrolling someone as Gold implies a relationship that hasn't been activated. I would send one targeted re-engagement: highlight what Gold members get (exclusive offers, early access) and tie it to their Baby Care preferred category with a new product spotlight. Budget: ≤₹25/customer. If no response after one email, move to suppression. **Priority: Low — one-shot attempt only.**

**Confidence:** Low

---

## Case 8 — CUST00159
**Segment:** Dormant | **Churn Label:** 1 (churned)

| Metric | Value |
|---|---|
| Recency | **474 days** |
| Frequency | 2 orders |
| Monetary | ₹3,714 |
| Loyalty Tier | Silver |
| Return Rate | 0% |
| Ticket Count | 0 |
| Sessions (30d) | 0 |
| Last Visit | 60 days ago |
| Days Since Signup | 630 days |

**Why This is Ambiguous:**  
474 days since last order — nearly 16 months. Yet ₹3,714 in spend across just 2 orders (avg ₹1,857/order), Silver loyalty, no complaints, no returns, and they still visited the site 60 days ago. This suggests they're a high-ticket, low-frequency buyer who may purchase 1–2 times per year.

**What I Would Do:**  
This customer should **not** be written off based on recency alone. Their purchase pattern suggests long-cycle buying (possibly Fragrance or Baby Care — big, infrequent purchases). I would check their preferred category (Makeup) and send a seasonal "New Makeup Collection" email. The 60-day-ago site visit suggests they're still in the consideration phase. Budget: ≤₹20 for a single email. **Do not discount** — they pay full price. **Priority: Low-Medium — worth one email, no more.**

**Confidence:** Low

---

## Case 9 — CUST00132
**Segment:** Discount Sensitive | **Churn Label:** 1 (churned)

| Metric | Value |
|---|---|
| Recency | 117 days |
| Frequency | 5 orders |
| Monetary | **₹4,877** |
| R/F/M Scores | 2 / 3 / 4 |
| RFM Total | 9 |
| Loyalty Tier | Not Enrolled |
| Avg Discount | 34.6% |
| Return Rate | 0% |
| Ticket Count | 0 |
| Sessions (30d) | 1 |
| Email Opens | 6 |
| Last Campaign | welcome_offer |

**Why This is Ambiguous:**  
₹4,877 in spend (M=4) across 5 orders — this is a very high-value customer flagged as Discount Sensitive. They have zero returns, zero tickets, and opened 6 emails — they're reachable. But 34.6% avg discount and 117-day recency with only 1 session says they've disconnected. The question is: can we convert this high-value discount buyer to a full-price loyal customer, or will they only return for deals?

**What I Would Do:**  
This is the most commercially important edge case in the Discount Sensitive segment. I would NOT apply a blanket discount. Instead: (1) enrol in loyalty programme immediately — the Gold tier benefits may substitute for discount-seeking behaviour, (2) send a curated product recommendation for Skin Care (their preferred category) framed as "member-exclusive", and (3) if no response in 14 days, a modest time-limited offer (15% max) as a final pull. Spending ₹70–80 here is justified by ₹4,877 historical value. **Priority: High within segment.**

**Confidence:** Medium

---

## Case 10 — CUST00176
**Segment:** Discount Sensitive | **Churn Label:** 0 (did NOT churn)

| Metric | Value |
|---|---|
| Recency | 37 days |
| Frequency | 3 orders |
| Monetary | ₹3,830 |
| R/F/M Scores | 3 / 2 / 4 |
| RFM Total | 9 |
| Loyalty Tier | Not Enrolled |
| Avg Discount | 34.3% |
| Return Rate | 0% |
| Ticket Count | 0 |
| Sessions (30d) | **12** |
| Last Campaign | bundle_discount |
| Churn Label | 0 (retained) |

**Why This is Ambiguous:**  
Labelled Discount Sensitive (34.3% avg discount), but 12 sessions in 30 days, ₹3,830 spend, 37-day recency, and they did **not** churn. This customer is actively engaged and valuable — the segment label ("Discount Sensitive") could lead to them receiving a heavy-discount campaign unnecessarily, which would train them to wait for deals. Their last campaign was bundle_discount — so the bundle framing may be the right lever, not straight price cuts.

**What I Would Do:**  
**Do not send a discount.** This customer is retained, engaged (12 sessions), and recently active. The right action is to: (1) enrol in loyalty programme now — they clearly have spend capacity and engagement, (2) continue bundle-framed offers (aligns with their campaign history) but keep discounts ≤20%, and (3) push them toward a higher category — if Skin Care is their preference, introduce a Skin Care + Wellness bundle. **Goal: shift from discount-dependent to value-loyal.** **Priority: Medium — protect, don't over-discount.**

**Confidence:** High

---

## Summary Table

| Customer | Segment | Churn | Decision Complexity | Recommended Action |
|---|---|---|---|---|
| CUST00091 | At-Risk | No | Platinum tier + active = not really at risk | Replenishment nudge, no discount |
| CUST00116 | At-Risk | Yes | High-value browsing but not buying = loyalty gap | Loyalty enrolment + category email |
| CUST00001 | High-Value Unhappy | Yes | Service failure + discount dependency | Resolve complaint first, then loyalty offer |
| CUST00012 | High-Value Unhappy | Yes | One bad experience early in lifecycle | Proactive apology + store credit |
| CUST01180 | New Customers | No | 100% return rate despite retention = unsustainable | Monitor, investigate returns, no campaign |
| CUST01474 | New Customers | Yes | Operationally failed, still digitally engaged | Fix operations, then re-engage |
| CUST00047 | Dormant | Yes | Gold tier, low frequency, still browsing | One targeted email, then suppress |
| CUST00159 | Dormant | Yes | High-ticket infrequent buyer, not truly dormant | Seasonal category email, no discount |
| CUST00132 | Discount Sensitive | Yes | Very high value, email-responsive = convertible | Loyalty enrolment + curated email first |
| CUST00176 | Discount Sensitive | No | Discount label but actually very engaged | Do not discount, push to loyalty |
