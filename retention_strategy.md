# Retention Strategy by Segment
## D2C Customer Churn Capstone — Part 2
**Snapshot date:** 2025-09-30 | **Budget assumption:** ₹50,000

---

## Segmentation Overview

Eight segments were created using RFM quartile scoring (Recency, Frequency, Monetary) combined with two additional signal groups: **support / dissatisfaction signals** (ticket count, negative sentiment rate, reopened tickets in the last 90 days) and **web/app engagement signals** (sessions, last visit, abandoned carts in the last 30 days).

| Segment | N | Churn Rate | Avg Recency | Avg Orders | Avg Spend (INR) |
|---------|---|-----------|-------------|------------|-----------------|
| Dormant / Lapsed | 231 | 89.6% | 206 days | 1.3 | ₹949 |
| At-Risk | 751 | 68.8% | 137 days | 4.4 | ₹3,415 |
| Discount-Sensitive | 152 | 58.6% | 98 days | 2.2 | ₹1,188 |
| Needs Attention | 189 | 53.4% | 78 days | 1.5 | ₹1,117 |
| High-Value but Unhappy | 8 | 37.5% | 27 days | 2.0 | ₹2,298 |
| New / Promising | 479 | 25.5% | 27 days | 1.2 | ₹922 |
| Loyal Customers | 256 | 18.4% | 34 days | 4.7 | ₹3,300 |
| Champions | 334 | 12.3% | 24 days | 6.4 | ₹4,888 |

---

## Segment Profiles & Retention Actions

### 1. Champions (n=334, Churn: 12.3%)

**Who they are:** Recently active, high-frequency, high-spend customers with strong web engagement (avg 8.8 sessions/30d). They have historically purchased across multiple categories. These are the backbone of the brand.

**Behaviour:** RFM score ≥ 10. Last order ≈ 24 days ago on average. Very low churn risk but extremely valuable to protect.

**Retention Action:** Do NOT discount Champions — they don't need it and it cheapens the brand relationship.
- Launch an **exclusive early-access programme** (new product launches, limited editions)
- Send **personalised "thank you" notes** with loyalty upgrade prompts for those not yet at Platinum
- Invite them to a **referral programme** — their word-of-mouth is worth more than paid acquisition
- Threshold: ~₹0 marginal campaign cost; use relationship marketing only

**Expected Business Value:** Protecting Champions from any increase in churn risk is the highest-priority objective. Even a 2% reduction in their churn rate saves ≈ ₹32,000 in annualised revenue.

---

### 2. Loyal Customers (n=256, Churn: 18.4%)

**Who they are:** Frequent buyers with decent recency (avg 34 days). Spend averages ₹3,300 in 180 days. Not quite Champions but well-engaged. Some show high discount usage (avg 27%), which could be a dependency risk.

**Behaviour:** RFM score ≥ 8, F ≥ 3, R ≥ 3. Regular purchasers who are at moderate risk if not engaged.

**Retention Action:**
- Send a **loyalty tier upgrade offer** for those not yet at Gold/Platinum — this is low-cost and raises switching cost
- Launch a **"Next Purchase" bundle offer** featuring categories they haven't tried yet (use category_diversity signal)
- Monitor for discount dependency: if avg_discount > 35%, gradually reduce discount depth in favour of value-added perks (free samples, priority shipping)

**Expected Business Value:** 256 customers × ₹3,300 avg spend × 18.4% churn = ₹154,675 at risk in next cycle.

---

### 3. At-Risk (n=751, Churn: 68.8%)

**Who they are:** The largest single segment. These customers have a solid purchase history (avg 4.4 orders, avg spend ₹3,415) but have gone quiet — their average last order was 137 days ago. Most have low ticket counts, meaning they are silently drifting away rather than complaining.

**Behaviour:** Were in the top half of RFM scores historically, but Recency score has dropped to ≤ 2. Their web sessions (avg 4.4) are meaningfully lower than Champions.

**Retention Action:** This is the **#1 budget priority** — highest value at risk (₹1.76M across the segment).
- **Win-back email sequence:** Send a "We miss you" message in Week 1, followed by a time-limited bundle offer (not a flat discount — bundles protect margins)
- Target customers in the 90–150 day recency window first (most actionable)
- For customers with low email opens but active web sessions, trigger an **on-site personalised banner** when they next visit
- Suppression: exclude At-Risk customers who already received `bundle_discount` recently (check intervention_history)

**Expected Business Value:** Even a 10% churn reduction across this segment = ≈ ₹235,000 recovered revenue.

---

### 4. Discount-Sensitive (n=152, Churn: 58.6%)

**Who they are:** Customers who consistently apply high discounts (avg 37%) but have relatively low monetary value (avg ₹1,188) and infrequent orders. They purchase primarily when promotions are running.

**Behaviour:** Discount dependency is the defining trait. Their recency is acceptable (avg 98 days), but they are unlikely to repurchase without a trigger — and that trigger is usually a discount.

**Retention Action:** Avoid the temptation to send another discount — it reinforces the behaviour and erodes margins.
- **Value-based retention:** Send a "product education" email (skincare routine guide, ingredient stories) to shift from price to value perception
- Offer a **starter loyalty tier enrolment** with a small points reward for their next full-price purchase
- If budget allows, test a **free sample** with their next order instead of a discount — lower cost, same trigger effect
- Monitor: if they only convert on >30% discount, they may not be profitable to retain at all

**Expected Business Value:** Marginal — but protecting even 30 of these customers and shifting them to full-price purchasing generates ₹18,000+ in recovered margin.

---

### 5. High-Value but Unhappy (n=8, Churn: 37.5%)

**Who they are:** A small but critical group. High spenders (avg ₹2,298, M-score ≥ 3) who have experienced multiple negative interactions — high return rates (avg 69%), multiple support tickets with negative sentiment. Despite this, 5 of 8 did not churn in the label window.

**Behaviour:** These customers appear to still be engaged (recent visits, some sessions) but are signalling serious dissatisfaction through their actions. The non-churn is fragile.

**Retention Action:** This segment requires **manual, personalised outreach** — not an automated campaign.
- Assign a **customer success contact** to each of these 8 customers
- Reach out directly via phone/chat to understand why returns happened (product reaction? wrong variant? sizing?)
- Offer a **personalised product recommendation** from a trained agent, not an algorithm
- Issue a **goodwill gesture** (complimentary product, premium packaging) tied to their next order

**Expected Business Value:** Retaining all 8 and resolving their product issues could also reduce future return-rate costs, making this the highest-ROI per-customer intervention.

---

### 6. New / Promising (n=479, Churn: 25.5%)

**Who they are:** Recently acquired customers with only 1–2 orders. They have good recency (avg 27 days) and solid web engagement (avg 6.4 sessions). Many have abandoned carts, suggesting intent without conversion. Over half have not enrolled in the loyalty programme.

**Behaviour:** R ≥ 3, frequency ≤ 2. They are in the "evaluation window" — still deciding whether this brand earns a second or third purchase.

**Retention Action:** The goal is to trigger the second purchase and drive loyalty enrolment before they go cold.
- Send a **second-purchase incentive** (free shipping or 10% off) within 30 days of first order
- Target abandoned-cart customers with a **cart recovery email** — these customers have signalled intent
- Enrol them in the **loyalty programme** with a welcome bonus (e.g. 50 points on signup)
- Personalise by preferred category from their signup profile

**Expected Business Value:** Moving New/Promising customers to a second purchase reduces their churn probability by ~30 percentage points (based on Loyal Customers' churn rate). For 479 customers, this is the highest-volume opportunity.

---

### 7. Dormant / Lapsed (n=231, Churn: 89.6%)

**Who they are:** Customers who have not ordered in over 180 days (avg 206 days). Low spend (avg ₹949), minimal web activity (avg 3.1 sessions). Nearly 90% will churn.

**Behaviour:** R-score = 1. Very difficult to reactivate. Most have not opened emails or engaged with campaigns.

**Retention Action:** Low budget allocation — most are not worth the same investment as At-Risk.
- Send a single **"Last chance" reactivation email** with a modest offer (free shipping)
- If no response within 14 days, move to a suppression list to stop burning budget
- Identify the subset who visited the website in the last 30 days (sessions_30d > 0) — those are worth a targeted follow-up

**Expected Business Value:** Even a 5% reactivation rate across 231 customers at ₹949 avg spend = ≈ ₹11,000 recovered. ROI is low but acceptable given the low cost of a single email.

---

### 8. Needs Attention (n=189, Churn: 53.4%)

**Who they are:** Residual customers who don't clearly fit a stronger pattern. Moderate recency (avg 78 days), low frequency (avg 1.5 orders), low spend (avg ₹1,117). Some have abandoned carts or low email engagement.

**Retention Action:**
- Apply the same win-back email as At-Risk but with lower spend threshold
- Prioritise the subset with sessions_30d > 3 (still browsing — intent is present)
- Test a **"what would you like to see?" preference survey** — low cost, provides product feedback and a re-engagement touchpoint

---

## Campaign Budget Prioritization

**Total assumed budget: ₹50,000 | Cost per customer: ₹18**

Allocation is based on priority score = churn_rate × avg_monetary (value at risk per customer):

| Priority | Segment | Customers to Target | Est. Cost | Rationale |
|----------|---------|---------------------|-----------|-----------|
| 1 | At-Risk | 500 (highest-value sub-set) | ₹9,000 | Largest revenue at risk; strong signal, still reachable |
| 2 | New / Promising | 400 | ₹7,200 | High volume, low recency, high conversion potential |
| 3 | Loyal Customers | 200 | ₹3,600 | Protect near-Champions; high LTV |
| 4 | Discount-Sensitive | 120 | ₹2,160 | Value-shift campaign; non-discount treatment |
| 5 | Dormant / Lapsed | 150 | ₹2,700 | Single reactivation email; high suppression after |
| 6 | Needs Attention | 150 | ₹2,700 | Browsing intent; moderate ROI |
| 7 | High-Value but Unhappy | 8 | ₹144 | Manual outreach; highest per-customer ROI |
| **Reserve** | Champions (relationship) | — | ₹500 | Loyalty programme top-ups, no paid discounts |

**Total estimated spend: ~₹28,004** (well within budget; reserve for testing and A/B holdouts)

**Key principle:** Do not target all 751 At-Risk customers at once. Start with the 500 whose recency is between 60–150 days — these are the most likely to respond. Customers beyond 200 days recency behave more like Dormant/Lapsed.
