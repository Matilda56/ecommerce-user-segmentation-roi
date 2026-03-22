# Improving Traditional RFM for E-commerce User Segmentation

## Project Background

In e-commerce marketing, budget is always limited.  
So the key question is:

**Who should receive coupons first, who is worth maintaining, and who has high potential but low conversion?**

Traditional **RFM** segmentation is useful, but it has some clear limits:

- it focuses too much on past purchase behavior
- it does not clearly identify **high-intent but still waiting users**
- it may ignore differences in **purchasing power**

To solve this, I built an **optimized RFM-I user segmentation model**.  
This project aims to make user segmentation more useful for real marketing decisions, not only for descriptive analysis.

---

## Dataset

This project is based on an e-commerce user behavior dataset from Kaggle:

[E-commerce Product Recommendation Dataset](https://www.kaggle.com/datasets/kartikeybartwal/ecommerce-product-recommendation-collaborative/data)

I used processed user-level features such as spending, purchase frequency, login recency, browsing behavior, and income-related information to build the segmentation model.

---

## Project Objective

This project tries to answer three business questions:

- With a limited marketing budget, **which users should be targeted first?**
- **Who should receive coupons** for better conversion?
- **Which users are worth maintaining** for long-term value?

---

## Method

### 1. Improved RFM-I Framework

I started with the traditional **RFM model**:

- **R (Recency)**: how recently the user logged in
- **F (Frequency)**: how often the user purchases
- **M (Monetary)**: how much the user spends

Then I added **I (Intent)** to improve the model.

**Intent** is built from user browsing depth, mainly:

- time spent on site
- pages viewed

This helps identify users who show strong interest even if they have not purchased much yet.

I also added supporting features such as:

- **Friction**: users browse a lot but purchase less
- **Loyalty**: based on subscription and login behavior
- **Income Level**: to reflect purchasing power differences

### 2. How I Segmented Users

The model first calculates normalized **R, F, M scores**, then combines them into an overall score.  
After that, I use **Intent, Friction, Loyalty, and Income Level** to refine the groups into more business-meaningful segments.

Main user segments include:

- `Top-Tier Customers`
- `High-Value Users`
- `Potential High-Value`
- `Loyal Users`
- `At-Risk High-Value Users`
- `Growing Users`
- `Maintained Users`
- `Low-Value Users`
- `Dormant High-Value Users`
- `High-Value but Low-Conversion Users`
- `High-Intent but Frictional Users`
- `Engaged but Low-Spending Users`
- `Price-Sensitive Low-Value Users`
- `General Users`

Compared with traditional RFM, this design is better at identifying:

- users with **high intent but low conversion**
- users with **high income but weak current spending**
- users with **high past value but churn risk**

### 3. Exploratory Analysis

Before segmentation, I used EDA to understand user behavior patterns, including:

- spending distribution
- intent score distribution
- income vs spending
- feature correlation

![EDA Distributions](output/eda_distributions.png)

![Correlation Matrix](output/correlation_matrix.png)

### 4. Segment Profiling

After classification, I analyzed:

- how many users belong to each segment
- how segment profiles differ across **R, F, M, and I**

This helps show that the model does not only rank users, but also separates them into groups with different business meanings.

![Segment Distribution](output/segment_distribution.png)

![Segment Radar](output/segment_radar.png)

### 5. ROI Validation

To test whether the segmentation is useful in practice, I compared two targeting strategies:

**Strategy A: Traditional RFM**  
Target the top 20% users based on RFM score only.

**Strategy B: Optimized RFM-I**  
Target users from high-value and high-potential segments, such as:

- `Top-Tier Customers`
- `High-Value Users`
- `High-Value but Low-Conversion Users`
- `Dormant High-Value Users`
- `High-Intent but Frictional Users`
- `At-Risk High-Value Users`

Then I estimated marketing return under a fixed coupon budget.

The result shows that the **optimized RFM-I strategy produces much higher marginal ROI than traditional RFM**.

![ROI Comparison](output/roi_comparison.png)

This means the new segmentation is not only more detailed, but also more effective for real marketing allocation.

---

## Simple Marketing Strategy

Based on the segmentation results, different groups should receive different actions:

- `Top-Tier Customers` / `High-Value Users`  
  Focus on retention, loyalty rewards, and exclusive benefits.

- `High-Value but Low-Conversion Users` / `High-Intent but Frictional Users`  
  Focus on conversion, reduce friction, and send targeted coupons.

- `Dormant High-Value Users` / `At-Risk High-Value Users`  
  Focus on reactivation and win-back campaigns.

- `Growing Users` / `Potential High-Value`  
  Focus on nurturing and personalized recommendation.

- `Low-Value Users` / `Price-Sensitive Low-Value Users`  
  Use low-cost automated communication instead of expensive campaigns.

This makes the segmentation model directly useful for marketing decisions.

---

## Key Results

This project shows that:

- traditional RFM is useful, but not enough
- adding **Intent** helps identify high-potential users earlier
- adding **Income Level** helps reduce the problem of ignoring purchasing power
- ROI comparison supports that the improved model is more practical for limited-budget marketing

---

## Limitations

This project still has some real-world limitations:

- some businesses may not have direct **income-level data**
- ROI analysis is based on assumed conversion lift, not real campaign experiment results

If income-related data is not directly available, similar features could be estimated using other relevant data and used to build proxy models.

---

## Future Work

There are several ways to improve this project in the future:

- build a **churn prediction model** for early warning
- introduce **machine learning algorithms** for smarter segmentation
- use more behavioral data for dynamic user profiling
- validate marketing lift with real A/B testing

Possible models include:

- Decision Tree
- Random Forest
- XGBoost
- classification models for conversion or churn prediction

---

## Conclusion

This project extends traditional RFM into an **RFM-I segmentation framework** for e-commerce marketing.

It helps answer a practical business problem:

**When budget is limited, who should be targeted first?**

By combining purchase history with intent and purchasing power, the model can better identify:

- valuable users
- high-potential users
- at-risk users
- low-efficiency targets

The ROI comparison also shows that this approach is more effective than using traditional RFM alone.
