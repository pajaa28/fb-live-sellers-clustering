# Engagement Segmentation: Facebook Live Sellers (Thailand)

Unsupervised segmentation of 7,050 posts from Thai live-selling Facebook pages, using K-Means clustering to find distinct engagement behaviors beyond simple post type.

[**Data Mining Case Study →**](https://pajaa28.github.io/fb-live-sellers-clustering/)

## Problem

Live-selling pages post a mix of statuses, photos, videos, and links. Raw post type doesn't tell you *how people actually engage* with a post — a video can flop and a photo can take off. This project groups posts by their engagement footprint (reactions, comments, shares, and reaction mix) rather than their label, to see what engagement patterns actually exist in the data.

## Dataset

[Facebook Live Sellers in Thailand](https://archive.ics.uci.edu/dataset/488/facebook+live+sellers+in+thailand) — UCI Machine Learning Repository. 7,050 posts with reaction counts, comments, shares, post type, and timestamp.

## Approach

1. **Cleaning** — dropped 54 exact duplicates and unused placeholder columns, leaving 6,996 posts.
2. **Feature engineering** — extracted `post\_hour`, `post\_dayofweek`, and `post\_month` from the timestamp; one-hot encoded `status\_type`.
3. **Correlation check** — `num\_reactions` and `num\_likes` correlated at 0.99, so `num\_likes` was dropped to avoid redundant signal.
4. **Scaling** — standardized all 14 features with `StandardScaler`.
5. **Choosing K** — Elbow Method (Yellowbrick) pointed to K=5; confirmed with a Silhouette Score of 0.34 (moderate but real structure).
6. **Clustering** — K-Means (K=5, `n\_init=10`, `random\_state=42`).
7. **Visualization** — PCA to 2 components for a 2D view of the clusters (35% of variance explained).
8. **Profiling** — compared feature means and post-type composition per cluster to name and interpret each one.

## Findings

|Cluster|Size|Profile|
|-|-|-|
|Status Post|359 (5.1%)|Text updates, mid reactions, almost never shared|
|Standard Photo|4,233 (60.5%)|Baseline — lowest engagement on every metric, but the majority of content|
|Interactive Video|2,148 (30.7%)|Moderate reactions, noticeably higher comments \& shares than photos|
|Viral Video|193 (2.8%)|Reactions, comments, and shares far above every other cluster|
|Passive Link|63 (0.9%)|Decent reactions, but the lowest comments \& shares overall|

The "Viral Video" cluster — under 3% of posts — drives engagement at a scale the other four clusters don't come close to, which is the clearest actionable signal in the data: understanding what those posts have in common matters more than optimizing the other 97%.

## Tools

Python, pandas, scikit-learn, Yellowbrick, Seaborn/Matplotlib, PCA.

## Files

* `Tugas3A\_KMeans\_Facebook\_Live\_Sellers.ipynb` — full analysis notebook
* `facebook\_live\_sellers\_thailand.csv` — source dataset


Faza Karima · Information Systems student, Universitas Dian Nuswantoro

