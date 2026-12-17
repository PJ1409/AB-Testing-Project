# Funnel Friction Report — Milestone 2

**Project:** A/B Testing & Product Experimentation Analysis  
**Analysis window:** 30-day clickstream sample · 10,000 unique Homepage visitors  
**Notebook:** `notebooks/02_funnel_analysis.ipynb`

## Executive Summary

The funnel analysis examined 10,000 unique users across five stages, from Homepage visits to Signup Completion. Of these users, 1,301 completed signup, resulting in an overall conversion rate of 13.01%.

The analysis identifies two important areas of friction: the transition from Product View to Add to Cart accounts for the largest absolute user loss, while the transition from Add to Cart to Checkout Start has the highest percentage drop-off. Device segmentation further reveals substantially weaker mobile conversion, particularly at the checkout entry stag

## After Cleaning the Raw Data 

By enforcing strict `(user_id, event_name)` deduplication:

| Metric | Telemetry Count | % of Raw Records |
| :--- | :---: | :---: |
| **Raw Ingested Records** | 26,061 | 100.00% |
| **Purged Duplicate Pings** | **3,000** | **11.51%** |
| **Deduplicated User-Stage Steps** | 23,061 | 88.49% |
| **Preserved Unique Visitors** | **10,000** | **100.00%** (5,004 Desktop, 4,996 Mobile) |

## Overall Funnel Conversion

Tracking distinct users across the 5 sequential stages reveals a company-wide baseline conversion rate of **13.01%** (1,301 total conversions):

| Funnel Stage | Stage Name | Distinct Users | Step-over-Step CR | Step Drop-off Rate | Cumulative CR | Volume Lost |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **1_Homepage** | Homepage | 10,000 | 100.00% | 0.00% | 100.00% | 0 |
| **2_Product_View** | Product View | 6,731 | 67.31% | 32.69% | 67.31% | 3,269 |
| **3_Add_to_Cart** | Add to Cart | 3,396 | 50.45% | 49.55% | 33.96% | 3,335 |
| **4_Checkout_Start** | Checkout Start | 1,633 | 48.09% | 51.91% | 16.33% | 1,763 |
| **5_Signup_Complete** | Signup Complete | 1,301 | 79.67% | 20.33% | 13.01% | 332 |

#### Key Observations:
- **Largest Absolute Volume Loss**: Occurs between **Homepage $\rightarrow$ Product View**, where **3,269 visitors drop out** (32.69% drop-off). This is typical of top-of-funnel discovery filtering.
- **Largest Percentage Drop-off**: Occurs between **Add to Cart $\rightarrow$ Checkout Start**, where **51.91% of high-intent cart holders abandon** (1,763 users lost).
- **Post-Checkout Efficiency**: Once users start checkout, **79.67% complete registration/payment**, demonstrating strong terminal purchase intent.

## Device Segmentation — Desktop vs Mobile

|Slicing the funnel by device reveals that conversion friction is **not platform-wide or algorithmic**—it is overwhelmingly concentrated on **Mobile Viewports at Checkout Initiation**:

| Funnel Stage | Desktop Users | Desktop Step CR | Desktop Cum CR | Mobile Users | Mobile Step CR | Mobile Cum CR | Step CR Gap (pp) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1_Homepage** | 5,004 | 100.00% | 100.00% | 4,996 | 100.00% | 100.00% | 0.00pp |
| **2_Product_View** | 3,487 | 69.68% | 69.68% | 3,244 | 64.93% | 64.93% | +4.75pp |
| **3_Add_to_Cart** | 1,966 | 56.38% | 39.29% | 1,430 | 44.08% | 28.62% | +12.30pp |
| **4_Checkout_Start** | **1,202** | **61.14%** | **24.02%** | **431** | **30.14%** | **8.63%** | **+31.00pp** |
| **5_Signup_Complete** | 964 | 80.20% | 19.26% | 337 | 78.19% | 6.75% | +2.01pp |
| **End-to-End Totals** | **964** | — | **19.26%** | **337** | — | **6.75%** | **+12.51pp (2.9× disparity)** |

#### Device Analysis Insights:
1. **Symmetric Top-of-Funnel Browsing**: Desktop and mobile display comparable discovery intent ($69.68\%$ vs. $64.93\%$ product view rates).
2. **The Checkout Initiation Collapse**: At **Add to Cart $\rightarrow$ Checkout Start**, mobile conversion plummets to **30.14%**, compared to **61.14% on Desktop**—a massive **31.00pp deficit** and a **69.86% mobile drop-off rate**.
3. **Terminal Parity**: Once checkout is initiated, mobile users convert at **78.19%**, nearly matching desktop (**80.20%**). The friction is strictly localized to the transition from the cart into the checkout screen.

## 4. Business Implications and Recommendations

The findings suggest two investigation priorities:

1. **Product-to-cart engagement:** Investigate why a substantial number of users viewing products do not add them to their carts.
2. **Mobile checkout entry:** Prioritize a review of the mobile cart and checkout-entry experience. Navigation, layout, interaction difficulty, and unexpected checkout requirements are possible hypotheses to investigate, not causes established by this dataset.

Further analysis using device-specific session recordings, usability testing, and checkout interaction events could help identify the underlying reasons.

## 5. Conclusion

The analysis identifies mobile checkout entry as the most pronounced device-specific friction point. Improving this transition may provide an opportunity to increase mobile conversion. The results also highlight the importance of addressing product-to-cart engagement, which accounts for the largest absolute loss of users.




