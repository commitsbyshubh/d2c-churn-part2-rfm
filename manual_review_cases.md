# Manual Review Cases
## D2C Customer Churn Capstone — Part 2
**Snapshot date:** 2025-09-30

These 12 customer cases were selected because the retention decision is not clear-cut. Each customer shows conflicting signals that make a simple rule-based action insufficient.

---

## Case 1 — CUST00025 | Segment: At-Risk | Churn: YES

| Signal | Value |
|--------|-------|
| Recency | 165 days |
| Frequency | 7 orders |
| Monetary | ₹4,869 |
| R / F / M score | 1 / 4 / 4 |
| Sessions (30d) | 11 |
| Tickets (90d) | 0 |
| Avg discount | 31% |
| Churn outcome | **1 (churned)** |

**Why this is hard:** CUST00025 is one of the most confusing cases in the dataset. They have an exceptional purchase history (7 orders, top monetary quartile) — clearly a high-value customer at some point. Yet they haven't ordered in 165 days and they churned. Despite this, they had **11 web sessions in the last 30 days**. They were still browsing but not converting.

**Decision and reasoning:** This customer needed a personalised outreach, not a batch email. The combination of high historical value + active browsing + no complaints suggests a **product availability or preference drift** rather than brand dissatisfaction. The right action was a personal "we noticed you've been browsing — can we help?" message with a targeted recommendation based on their past category purchases. A generic win-back discount would have been wasted here.

---

## Case 2 — CUST00035 | Segment: At-Risk | Churn: YES

| Signal | Value |
|--------|-------|
| Recency | 127 days |
| Frequency | 3 orders |
| Monetary | ₹1,370 |
| R / F / M score | 2 / 2 / 2 |
| Sessions (30d) | 6 |
| Tickets (90d) | 0 |
| Loyalty tier | Silver |
| Churn outcome | **1 (churned)** |

**Why this is hard:** CUST00035 is Silver tier, still moderately active online (6 sessions), no complaints — but has gone 4+ months without a purchase and then churned. They look like a reachable customer but still left.

**Decision and reasoning:** The 127-day recency gap with Silver tier membership suggests the loyalty programme alone is not sufficient to retain this customer. They should have received a **loyalty points reminder** ("You have X points expiring soon") and a **category re-engagement nudge** based on their last purchase. Absence of tickets is not a good sign here — it means they didn't bother to complain, they just stopped.

---

## Case 3 — CUST00044 | Segment: At-Risk | Churn: NO

| Signal | Value |
|--------|-------|
| Recency | 72 days |
| Frequency | 3 orders |
| Monetary | ₹2,724 |
| R / F / M score | 2 / 2 / 3 |
| Sessions (30d) | 6 |
| Avg discount | 39% |
| Churn outcome | **0 (retained)** |

**Why this is hard:** CUST00044 sits squarely in At-Risk by RFM logic (R-score of 2) and uses significant discounts (39% average). They didn't churn — but only narrowly. The question is whether this was a natural conversion or whether they only came back for a promotion.

**Decision and reasoning:** Treat cautiously. They are discount-dependent (39% avg), and their recency is borderline. Sending another deep discount would retain them in the short term but deepen the dependency. Recommended approach: **gradual discount tapering** — offer 20% this time with a loyalty programme upgrade offer, aiming to shift their price anchor over 2–3 campaigns.

---

## Case 4 — CUST00002 | Segment: New / Promising | Churn: NO

| Signal | Value |
|--------|-------|
| Recency | 40 days |
| Frequency | 1 order |
| Monetary | ₹581 |
| Sessions (30d) | 8 |
| Abandoned carts (30d) | 3 |
| Loyalty tier | Silver |
| Churn outcome | **0 (retained)** |

**Why this is hard:** CUST00002 is a single-order customer who abandoned their cart 3 times in the last month. They're Silver tier (enrolled at signup), actively browsing (8 sessions), but haven't converted a second time. They didn't churn — but they are very close to crossing that line.

**Decision and reasoning:** The 3 abandoned carts are the key signal. This customer has **demonstrated intent** but failed to complete. Possible reasons: price sensitivity, delivery cost, or uncertainty about the product. The action is targeted: send a **cart recovery email within 24 hours** of the next abandonment with a first-time bundle offer (e.g., include a free travel-size sample). Do not wait for recency to decay further.

---

## Case 5 — CUST00007 | Segment: New / Promising | Churn: NO

| Signal | Value |
|--------|-------|
| Recency | 3 days |
| Frequency | 1 order |
| Monetary | ₹719 |
| Sessions (30d) | 11 |
| Abandoned carts (30d) | 2 |
| Loyalty tier | Not enrolled |
| Churn outcome | **0 (retained)** |

**Why this is hard:** CUST00007 is extremely recent (last order 3 days before snapshot), very active (11 sessions), with 2 cart abandonments — but only 1 completed order and not enrolled in the loyalty programme.

**Decision and reasoning:** This customer is in the honeymoon phase. The priority is **converting the cart abandonments and enrolling them in the loyalty programme within the next 7 days**. The window is short — customers in this state either convert quickly or drift. Send a welcome series email with loyalty programme signup and a gentle cart reminder. Do NOT offer a discount on the first follow-up; they're new and engaged enough to convert without one.

---

## Case 6 — CUST00009 | Segment: New / Promising | Churn: NO

| Signal | Value |
|--------|-------|
| Recency | 31 days |
| Frequency | 1 order |
| Monetary | ₹377 |
| Sessions (30d) | 11 |
| Abandoned carts (30d) | 2 |
| Avg discount used | 49% |
| Loyalty tier | Not enrolled |
| Churn outcome | **0 (retained)** |

**Why this is hard:** CUST00009 used a 49% discount on their first (and only) order — one of the highest discount rates in the New segment. They're highly active online but haven't repurchased despite 31 days having passed.

**Decision and reasoning:** The 49% discount on the first order is a red flag. This customer was likely acquired through a deep promotional channel and has no demonstrated willingness to pay full price. **Do not re-engage with another high discount.** Instead, send a **product education campaign** (why the product is worth its price) and a moderate offer (10% off). If they only convert at >40% discount, consider suppressing them to avoid building a dependency that destroys margin.

---

## Case 7 — CUST00032 | Segment: Discount-Sensitive | Churn: NO

| Signal | Value |
|--------|-------|
| Recency | 33 days |
| Frequency | 3 orders |
| Monetary | ₹1,949 |
| Avg discount | 37% |
| Sessions (30d) | 12 |
| Loyalty tier | Silver |
| Churn outcome | **0 (retained)** |

**Why this is hard:** CUST00032 is discount-sensitive but actually retained — and has reasonable frequency (3 orders) with decent monetary value. They're highly active (12 sessions). The question is whether their behaviour reflects deal-seeking or genuine brand affinity expressed through the deals available.

**Decision and reasoning:** This is the best-case Discount-Sensitive customer: they do purchase and at a moderate volume. The goal is **gradual margin recovery**. Offer them an alternative value proposition: loyalty points bonus on their next purchase (instead of a % discount). Silver tier members like CUST00032 may respond well to **tier upgrade challenges** ("spend ₹500 more to reach Gold and unlock free shipping forever").

---

## Case 8 — CUST00889 | Segment: Loyal Customers | Churn: YES

| Signal | Value |
|--------|-------|
| Recency | 44 days |
| Frequency | 3 orders |
| Monetary | ₹2,013 |
| R / F / M | 3 / 3 / 3 |
| Return rate | 33% |
| Sessions (30d) | 2 |
| Loyalty tier | Not enrolled |
| Churn outcome | **1 (churned)** |

**Why this is hard:** CUST00889 qualifies as a Loyal Customer by RFM score — consistent frequency and monetary, recent enough recency. Yet they churned. Two signals stand out: a 33% return rate (1 in 3 orders returned) and only 2 web sessions in the last 30 days (very low for someone in the Loyal tier).

**Decision and reasoning:** The return rate is the silent killer here. This customer is buying, finding the product unsatisfactory, returning it, and gradually disengaging. The web signal (2 sessions) confirms declining interest. The correct action was **product recommendation outreach before the churn window** — specifically, contact from a support agent asking about their return experience and suggesting better-matched alternatives. A discount would have been wasted without addressing the product-fit issue first.

---

## Case 9 — CUST00953 | Segment: Loyal Customers | Churn: NO

| Signal | Value |
|--------|-------|
| Recency | 9 days |
| Frequency | 3 orders |
| Monetary | ₹1,926 |
| Return rate | 33% |
| Sessions (30d) | 5 |
| Loyalty tier | Silver |
| Avg discount | 39% |
| Churn outcome | **0 (retained)** |

**Why this is hard:** Nearly identical profile to CUST00889 — same frequency, similar spend, same return rate (33%). But CUST00953 did not churn. The key difference is recency (9 days vs 44 days) and being in the active-browsing zone.

**Decision and reasoning:** This customer is at the same structural risk as CUST00889 — the difference is timing. Their current recency buys time, but the 33% return rate and 39% discount usage mean they are **one bad experience away from churning**. Intervention should address the return pattern directly: send a **preference quiz** or skin-type questionnaire to improve product matching, reducing the chance of future returns.

---

## Case 10 — CUST00027 | Segment: High-Value but Unhappy | Churn: NO

| Signal | Value |
|--------|-------|
| Recency | 70 days |
| Frequency | 1 order |
| Monetary | ₹2,128 |
| Return rate | 100% |
| Tickets (90d) | 1 |
| Negative ticket rate | 100% |
| Loyalty tier | Not enrolled |
| Churn outcome | **0 (retained)** |

**Why this is hard:** CUST00027 returned their only order (100% return rate), has a completely negative ticket sentiment, and is not enrolled in the loyalty programme. Despite this, they did not churn. This is one of the most puzzling cases — why would they come back?

**Decision and reasoning:** The fact that they didn't churn suggests they may have placed another order just before or after the snapshot window even after returning the first one. Perhaps the return was resolved well, or they were waiting for a new product. The action is **personal proactive contact** — a direct message from a customer success agent: "We saw you had an issue with your order — we'd love to make it right." This is a high-risk, high-reward case. If done well, this customer could become a Loyal Customer given their high per-order spend.

---

## Case 11 — CUST00438 | Segment: High-Value but Unhappy | Churn: YES

| Signal | Value |
|--------|-------|
| Recency | 64 days |
| Frequency | 3 orders |
| Monetary | ₹2,466 |
| Return rate | 100% |
| Tickets (90d) | 2 |
| Negative ticket rate | 100% |
| Loyalty tier | Platinum |
| Churn outcome | **1 (churned)** |

**Why this is hard:** CUST00438 is a Platinum member — one of the highest-tier customers in the programme. Yet every ticket was negative, every order was returned, and they churned. This is a catastrophic failure of the brand experience for a high-value customer.

**Decision and reasoning:** This should have triggered a **VIP escalation** before the 60-day churn window closed. A 100% return rate combined with multiple negative tickets is a distress signal that no automated campaign can fix. A senior customer success team member should have reached out to understand the product issue (product reaction? allergy? quality complaint?), offered a personalised resolution, and potentially offered a curated box of replacement products. The Platinum tier makes this a high-priority case for post-mortems with the product team.

---

## Case 12 — CUST01180 | Segment: High-Value but Unhappy | Churn: NO

| Signal | Value |
|--------|-------|
| Recency | 23 days |
| Frequency | 2 orders |
| Monetary | ₹2,329 |
| Return rate | 100% |
| Tickets (90d) | 2 |
| Negative ticket rate | 100% |
| Loyalty tier | Gold |
| Sessions (30d) | 2 |
| Churn outcome | **0 (retained)** |

**Why this is hard:** CUST01180 mirrors CUST00438 in signal profile — 100% return rate, two negative tickets, high spend. But they did not churn. They are Gold tier, visited recently (23 days recency), but only have 2 web sessions — declining engagement.

**Decision and reasoning:** Like CUST00027, the non-churn is likely fragile. This customer is one negative experience away from following CUST00438's path. The intervention must happen now, not when recency decays further. **Personal product consultation**: reach out through their preferred channel (email for Gold tier) and offer a concierge-style product matching session. If possible, send a free sample of a different SKU with an apology note for the past experience. The goal is to interrupt the "buy → return → drift" cycle before they hit the churn window again.
