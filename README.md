# Part 2 — RFM Segmentation & Retention Strategy

**D2C Customer Churn Intelligence | Capstone Project**

---

## Overview

This repository builds a customer segmentation system using RFM (Recency, Frequency, Monetary) scoring combined with two additional behavioural signal groups: support/dissatisfaction signals and web/app engagement signals. Eight distinct customer segments are defined, each with a targeted retention action and budget allocation.

**Snapshot date:** 2025-09-30  
**Customers analysed:** 2,400  
**Segments created:** 8

---

## Repository Structure

```
part2_rfm/
├── rfm_segmentation.ipynb   # Main segmentation notebook
├── segments.csv             # Output: customer_id + segment + features
├── retention_strategy.md    # Segment profiles + recommended actions
├── manual_review_cases.md   # 12 edge-case customers with detailed reasoning
├── requirements.txt         # Python dependencies
└── README.md                # This file
```

---

## Setup & How to Run

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd part2_rfm
```

### 2. Download the dataset

1. Download all CSV files from the
   [Google Drive folder](https://drive.google.com/drive/folders/1PmLapJI1VSDgvl_AxARNKwM1MCd3WFX0)
2. Create a folder named `data` inside `part2_rfm/`
3. Place all downloaded CSV files inside `part2_rfm/data/`

The notebook will load all files automatically from the `data/` subfolder.

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

### 4. Run the notebook
```bash
jupyter notebook rfm_segmentation.ipynb
```
Run all cells. `segments.csv` will be regenerated in the same folder.

---

## Segmentation Summary

| Segment | N | Churn Rate | Avg Spend (INR) | Priority |
|---------|---|-----------|-----------------|----------|
| Champions | 334 | 12.3% | ₹4,888 | Protect |
| Loyal Customers | 256 | 18.4% | ₹3,300 | Nurture |
| At-Risk | 751 | 68.8% | ₹3,415 | **Top budget priority** |
| Discount-Sensitive | 152 | 58.6% | ₹1,188 | Value-shift |
| High-Value but Unhappy | 8 | 37.5% | ₹2,298 | Manual outreach |
| New / Promising | 479 | 25.5% | ₹922 | Second-purchase trigger |
| Dormant / Lapsed | 231 | 89.6% | ₹949 | Low-cost reactivation |
| Needs Attention | 189 | 53.4% | ₹1,117 | Browse-intent targeting |

## RFM Scoring Approach

- **Recency:** Days since last pre-snapshot order (lower = better → higher score)
- **Frequency:** Number of unique orders in the pre-snapshot period
- **Monetary:** Total gross spend in the pre-snapshot period
- **Scoring:** Quartile-based 1–4 per dimension; combined score 3–12
- **Customers with no orders** get a score of 1,1,1 and are placed in Dormant / Never Converted

## Additional Signals Used

1. **Support signals (90-day window):** `ticket_count_90d`, `negative_ticket_rate`, `reopened_tickets`
2. **Web engagement signals (30-day snapshot):** `sessions_30d`, `last_visit_days_ago`, `abandoned_carts_30d`

## Output: `segments.csv`

Contains one row per customer with:
- `customer_id`, `segment_name`
- RFM values: `recency`, `frequency`, `monetary`, `R`, `F`, `M`, `rfm_score`
- Behavioural signals: `return_rate`, `avg_discount`, `ticket_count_90d`, `negative_ticket_rate`, `sessions_30d`, `last_visit_days_ago`
- Context: `loyalty_tier`, `churn_next_60d`
