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
```
mermaid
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
``` 
text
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
*Developed by [Mohamad Kaboli](https://github.com/Mohamad-Kaboli) — Data Analyst & Industrial Engineer.*

D --> E[Random Forest Classifier]
E --> F[Serialized Model .pkl]
