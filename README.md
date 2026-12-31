# 🎯 Customer Segmentation & Behavioral Profiling Pipeline
> *An End-to-End Machine Learning Architecture: Bridging Unsupervised Clustering with Predictive Supervised Classification.*

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg?logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?logo=scikit-learn&logoColor=white)
![Unsupervised Learning](https://img.shields.io/badge/ML-K--Means%20Clustering-success)
![Supervised Learning](https://img.shields.io/badge/Model-Random%20Forest%20(97.5%25)-brightgreen)
![Status](https://img.shields.io/badge/Deployment-Ready%20(.pkl)-blueviolet)

---

## 📌 Executive Summary

Modern growth strategies rely on precise customer understanding rather than one-size-fits-all marketing. This project develops an end-to-end analytical pipeline that uncovers latent demographic and behavioral archetypes from transactional and financial data.

By executing a robust **K-Means clustering** framework, we segmented the customer base into **6 distinct, actionable business personas**. To transition from static clustering to real-time decision intelligence, we trained a **Random Forest Classifier** that maps incoming customers directly to their target persona with **97.5% classification accuracy**.

---

## 🏗️ Architecture & Analytical Pipeline
```mermaid
flowchart LR
A[Raw Customer Data] --> B[Winsorizing & Scaling]
B --> C[K-Means Clustering K=6]
C --> D[Persona Profiling]
D --> E[Random Forest Classifier]
E --> F[Serialized Model .pkl]
```


## ⚙️ 1. Preprocessing & Feature Engineering

* **Winsorizing / Outlier Capping:** Annual income was capped at **$110k** to mitigate Euclidean distance distortion in K-Means without eliminating high-value customer samples.
* **Feature Selection:** Filtered core multidimensional attributes: `Age`, `Annual Income (k$)`, and `Spending Score (1-100)`.
* **Standardization:** Leveraged `StandardScaler` to ensure zero-mean and unit-variance across continuous features.

---

## 🔬 2. Unsupervised Clustering & Validation

To establish the optimal number of clusters ($K$), multiple heuristics and benchmarking strategies were evaluated:

| Cluster Evaluation Metric | Optimal Score / Decision | Analytical Meaning |
| :--- | :---: | :--- |
| **Elbow Method (WCSS)** | Knee inflection at $K = 5, 6$ | Minimized intra-cluster sum of squares |
| **Silhouette Score** | **0.442 (Peak at K=6)** | Maximum cluster cohesion and separation |
| **Benchmark vs. Hierarchical & DBSCAN** | K-Means Outperformed | Best balance across Davies-Bouldin & Calinski-Harabasz |

---

## 👥 3. Extracted Customer Personas

Through granular analysis of cluster centroids and multi-axis radar visualizations, six actionable behavioral profiles emerged:

| Persona ID | Segment Name | Demographics & Spending Attributes | Recommended Strategic Action |
| :---: | :--- | :--- | :--- |
| **Cluster 1** | **⭐ VIPs / Stars** | Young · High Income · High Spending | Primary target for premium loyalty programs and early feature rollouts. |
| **Cluster 4** | **💼 Conservative Wealthy** | Older/Middle · High Income · Low Spending | Untapped potential; requires value-driven, investment-focused campaigns. |
| **Cluster 2** | **🚀 Young Trendsetters** | Young · Low Income · High Spending | Brand ambassadors; highly responsive to social trends and viral marketing. |
| **Cluster 3** | **⚖️ Young Standard** | Young · Average Income · Average Spending | Core baseline group; nurture with cross-selling and bundle discounts. |
| **Cluster 5** | **🏷️ Budget Conscious** | Mixed · Low Income · Low Spending | Price-sensitive segment; responsive to clearance offers and seasonal coupons. |
| **Cluster 0** | **📦 Older Standard** | Older · Average Income · Average Spending | High retention, predictable cadence; focus on subscription and retention. |

---

## 🤖 4. Supervised Operationalization (Random Forest)

Clustering is inherently descriptive. To make it **operational**, a Random Forest Classifier was trained on the cluster labels to predict customer segments instantaneously upon entry.

* **Test Set Accuracy:** `97.5%`
* **Boundary Handling:** Excels at resolving complex, non-linear boundaries across the multi-dimensional feature space.

### Feature Importance Analysis
``` text
Annual Income (k$)     ████████████████████ 35.14%
Spending Score (1-100) ███████████████████▍ 34.25%
Age                    █████████████████▌   30.60%
```

> **Analytical Takeaway:** The evenly balanced weights demonstrate that customer behavior is fundamentally multi-dimensional. Relying strictly on financial capabilities (Income/Spending) ignores the transformative effect of generational cohort habits (`Age` ~ 30.6%).

---

## 🚀 5. Deployment & Future Enhancements
 
* **Serialized Artifacts:** The trained classifier is exported as `customer_segmentation_rf_model.pkl`.
* **CRM / Streamlit Integration:** Deploying a micro-dashboard where sales reps input customer metrics and receive real-time persona assignments.
* **Causal A/B Testing:** Designing persona-specific marketing copy to measure incremental lift in conversion rates.

---

## 🎮 Behavioral Gamification Framework (Retention & LTV Optimization)

To translate statistical segmentation into measurable behavioral uplift, we engineered persona-specific game mechanics grounded in behavioral economics and motivational psychology (Octalysis Core Drives).

| Persona | Core Psychological Driver | Primary Game Mechanic | Target Business Metric |
| :--- | :--- | :--- | :--- |
| **⭐ VIPs / Stars** | Status, Exclusivity & Scarcity | Tiered VIP Club & Early Access Unlocks | Net Revenue & Customer Lifetime Value (LTV) |
| **💼 Conservative Wealthy** | Trust, High ROI & Investment | Progress Bars & Point Growth Engine | Average Order Value (AOV) & Retention |
| **🚀 Young Trendsetters** | FOMO, Social Proof & Unpredictability | Flash Challenges & Viral Referral Loot Boxes | Viral Reach (K-Factor) & Frequency |
| **⚖️ Young Standard** | Habit Formation & Community | Streak Mechanisms & Interactive Quests | App DAU/MAU & Engagement Retention |
| **🏷️ Budget Conscious** | Ownership, Scarcity & Deal-Hunting | Daily Spin-to-Win & Dynamic Scavenger Hunts | Browse Depth & Conversion Rate |
| **📦 Older Standard** | Frictionless Routine & Simplicity | Digital Punch Cards & Auto-Applied Milestones | Churn Reduction & Repeat Purchases |

---

### 🕹️ Granular Persona Implementation Playbooks

#### 1. ⭐ VIPs / Stars (`Young · High Income · High Spending`)
* **Underlying Psychology:** Driven by *Status, Recognition, and Scarcity*.
* **Tactical Execution:**
  * **Tiered Status Architecture:** Platinum and Diamond tiers offering personal concierge channels and zero-friction priority support.
  * **Exclusivity Gating:** Time-locked early access to high-demand, limited-edition product drops.
  * **Subtle Status Boards:** Non-aggressive elite rankings reflecting customer tier seniority.

#### 2. 💼 Conservative Wealthy (`Older/Middle · High Income · Low Spending`)
* **Underlying Psychology:** Rational decision-makers motivated by *Calculated Value and Capital Utility*.
* **Tactical Execution:**
  * **Compounding Reward Points:** Unspent reward points appreciate slightly over quarters, incentivizing balance retention and delayed gratification.
  * **High-Value Threshold Progress:** Visual milestone bars tracking spend towards substantial perks (e.g., extended warranties, institutional consultations).
  * **Longevity Milestone Badges:** Non-gimmicky seniority recognition honoring multi-year customer loyalty.

#### 3. 🚀 Young Trendsetters (`Young · Low Income · High Spending`)
* **Underlying Psychology:** Highly responsive to *Urgency, Instant Gratification, and Social Currency*.
* **Tactical Execution:**
  * **Time-Decay Challenges:** Flash 24-hour micro-events offering exponential point multipliers.
  * **Social UGC Loops:** Point-rewarded TikTok and Instagram unboxing tags that fuel acquisition funnels.
  * **Surprise Loot Boxes:** Variable-ratio reinforcement through micro-point spins yielding dynamic coupon drops.

#### 4. ⚖️ Young Standard (`Young · Average Income · Average Spending`)
* **Underlying Psychology:** Sustained through *Predictable Progression and Peer Alignment*.
* **Tactical Execution:**
  * **Daily / Weekly Streaks:** Predictable cadence boosters unlocking tier discounts upon sustained check-in consistency.
  * **Symmetrical Referral Quests:** Mutual-benefit invitation mechanisms rewarding both referrer and referee.
  * **Micro-Knowledge Trivia:** Interactive, product-related micro-quizzes rewarding small engagement incentives.

#### 5. 🏷️ Budget Conscious (`Mixed · Low Income · Low Spending`)
* **Underlying Psychology:** Optimized for *Loss Aversion and Deal Discovery*.
* **Tactical Execution:**
  * **Daily Gamified Drop:** Daily spin-the-wheel mechanisms granting stochastic shipping reductions or percentage discounts.
  * **Catalog Scavenger Hunts:** Hidden badge discovery on lower-traffic SKU pages to elevate catalog exposure and browse time.
  * **Wishlist Deprecation Alerts:** Micro-incentives unlocked when tracked wishlist items remain unpurchased after evaluation cycles.

#### 6. 📦 Older Standard (`Older · Average Income · Average Spending`)
* **Underlying Psychology:** Prioritizes *Familiarity, Reliability, and Zero Cognitive Load*.
* **Tactical Execution:**
  * **Classic Digital Punch Cards:** Clean mental model: *"Complete 5 standard orders, receive the 6th at 50% off."*
  * **Automated Life Milestones:** Zero-friction, unprompted gifts on birthdays and account registration anniversaries.
  * **Frictionless Auto-Redemption:** Direct point deductions applied at checkout without voucher code requirements.

---

*Developed by [Mohamad Kaboli](https://github.com/Mohamad-Kaboli) — Data Analyst & Industrial Engineer.*



