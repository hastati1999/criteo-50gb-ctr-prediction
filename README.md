# 50 GB Click-Through Rate (CTR) Prediction with PySpark & AWS S3

End-to-end distributed machine learning pipeline predicting display ad click probabilities at **50.17 GB scale (197.4M rows)** using the **Criteo 1TB Click Logs** dataset, **Apache Spark (PySpark 3.3.0)**, and **Amazon S3**.

## Business Problem

In Real-Time Bidding (RTB), ad-tech platforms such as **Criteo** serve billions of display ads daily and have milliseconds to price each bid. Because clicks are rare (**3.21% baseline CTR**), uncalibrated or poorly ranked predictions directly hurt unit economics:
* **Overbidding** on low-intent impressions wastes advertiser budget.
* **Underbidding** on high-intent impressions loses profitable conversions.

The objective is to build a scalable, leak-free pipeline that outputs **calibrated click probabilities** ($p_{\text{cal}}$) for expected-value bid pricing ($\text{Bid} = \text{Click Value} \times p_{\text{cal}}$).

---

## System Architecture & Pipeline

Built on **AWS SageMaker** (`8 cores`, `16 GB RAM`) connected to **Amazon S3** via `Hadoop-AWS S3A`:

```text
Hugging Face (252 Shards, 50.17 GB Raw TSV Equivalent)
   │
   ▼  [1. Stream & Standardize]
S3 Raw Parquet (9.35 GB ZSTD)
   │
   ▼  [2. Coalesce & Compact]
S3 Compacted Parquet (64 files, 8.50 GB — 5.37× compression)
   │
   ▼  [3. Disk-Safe Per-Day Deduplication & Leak-Free Prep]
S3 Curated Dataset (197,388,551 rows | 67 features | Medians fit on Days 1–11 only)
   │
   ├──► Train Split (Days 1–11: 155.29M rows) ──► Stratified Sample (5.51M rows) ──► LR & GBDT
   └──► Test Split  (Days 12–14: 42.10M rows) ──► Bayes Recalibration (p_cal)    ──► Evaluation & Lift
