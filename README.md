# Comparing Classifiers — Bank Marketing

> **Goal:** increase term‑deposit sign‑ups from outbound calls by scoring and **prioritizing whom to call first**. We use historical client + campaign data to guide agents toward people **more likely to say “yes”**, reducing unnecessary calls.

---

## 📌 Business Understanding (clear, non‑technical)

We want to increase term‑deposit sign‑ups from outbound calls. The goal is to use historical client and campaign data to **score and prioritize whom to call first**, so agents spend time on people more likely to say “yes” and we **reduce unnecessary calls**.

---

## 🧹 Data Cleaning & Preparation (what we did)

- **Target defined:** `y` mapped to `{no:0, yes:1}` with **class imbalance** (most outcomes are “no”).  
- **Leakage removed:** `duration` excluded (not known **before** the call).  
- **Special values:** `pdays == 999` treated as “never contacted”; added indicator and set `pdays` to `NaN` for proper imputation.  
- **Feature engineering:**
  - `contact_ratio = previous / (campaign + 1)` (captures persistence of earlier outreach)  
  - `age_group` (age bins)  
- **Encoding & scaling:** categorical → **One‑Hot**; numeric → **median imputation + standardization**.  
- **Train/test split:** **80/20** with **stratification** to preserve class balance.  
- **Baseline:** “always predict **no**” (majority class). Models must beat this baseline on **recall/F1 for the “yes” class**, not just accuracy.

---

## 📊 Descriptive Insights (concise interpretation)

- **Target distribution:** strong skew toward “no” → accuracy alone can be misleading.  
- **Age:** broadly distributed; trimming extremes improves readability (heavy tails).  
- **Campaign contacts:** right‑skewed; most clients receive few contacts, with a long tail of many contacts (diminishing returns likely).  
- **Categorical profiles:** jobs and marital statuses are imbalanced in frequency; channel (cellular vs telephone) and weekday usage differ in volume.  
> **Takeaway:** with imbalanced outcomes and skewed counts, prefer **F1** and **ROC‑AUC** over raw accuracy; watch the **cost of additional contacts**.

---

## 🧪 Model Results (RandomizedSearchCV)

| Model | Accuracy | F1 | ROC‑AUC | Reads as… |
|---|---:|---:|---:|---|
| **Decision Tree** | 0.8985 | **0.4020** | 0.7747 | Best **F1** (catches more “yes”), but lower ranking quality than LogReg. |
| **KNN** | 0.9003 | 0.3878 | 0.7727 | Similar to Tree; simple but harder to deploy at scale. |
| **SVM (RBF, fast)** | 0.8956 | 0.3848 | 0.7146 | Slower, no advantage here. |
| **Logistic Regression** | **0.9017** | 0.3436 | **0.8007** | Best **ROC‑AUC** → most reliable **ranking** for lead scoring. |

**Interpretation:** Accuracy ≈ 0.90 is close to a likely majority‑class baseline; the **real lift** is in **F1** and **ROC‑AUC**.  
- If the goal is **prioritizing who to call first**, choose **Logistic Regression** (highest ROC‑AUC).  
- If the goal is to **catch more “yes” at the same threshold**, **Decision Tree** gives the best F1 (monitor overfitting and threshold sensitivity).

---

## ✅ Actionable Findings (non‑technical)

1. **Use a lead score, not just yes/no.**  
   Deploy **Logistic Regression** to assign each client a **probability of “yes”** and call in descending order.
2. **Tune the calling threshold to your objective.**  
   - Need **more sign‑ups** and can make more calls → **lower the threshold** (higher recall).  
   - Need **higher hit‑rate per call** → **raise the threshold** (higher precision).
3. **Limit repeated contacts.**  
   Returns diminish as `campaign` count rises; set a **cap** on attempts per client.
4. **Channel strategy.**  
   Compare **conversion rate** by `contact` type (cellular vs telephone); shift calling time and channel toward higher‑converting pockets.
5. **Agent workflow.**  
   Provide agents a **daily top‑N** list ordered by score; monitor lift vs. current workflow.

---

## 🔭 Next Steps & Recommendations

- **Threshold & cost tuning:** choose a probability cutoff that optimizes your **business metric** (e.g., sign‑ups per 100 calls or profit per call). Plot **precision‑recall** and **cost curves**.  
- **Class imbalance handling:** try **class weights** (e.g., `class_weight='balanced'`) or **focal loss** (where available) to improve recall of “yes” without too many false positives.  
- **Model upgrades:** evaluate **Gradient Boosting / XGBoost / LightGBM** — they often improve both **F1** and **AUC** on tabular data.  
- **Calibration:** apply **Platt scaling** / **isotonic calibration** to improve probability quality for better prioritization.  
- **Richer features:** add recency of last contact, time‑of‑day/weekday effects, region, and any compliant behavioral signals.  
- **A/B test the score:** compare current process vs. **score‑sorted calling**; measure **conversion lift** and **calls saved**.  
- **Monitoring:** track **data drift** (e.g., macro variables like `euribor3m`) and **model drift**; retrain on a schedule.

---

## 🖼️ Visualizations (saved to `reports/figures/`)

- `01_target_distribution.png` — Target distribution  
- `02_job_distribution.png` — Job distribution  
- `03_marital_distribution.png` — Marital distribution  
- `04_age_hist.png` — Age histogram (trimmed)  
- `05_age_by_target_box.png` — Age by target (boxplot)  
- `06_campaign_hist.png` — Campaign histogram (trimmed)  
- `07_euribor3m_hist.png` — Euribor 3m histogram  
- `08_contact_vs_target_grouped.png` — Contact type × target (grouped bars)  
- `09_dayofweek_vs_target_grouped.png` — Day of week × target (grouped bars)

> Tip: ensure these plots are generated and saved before committing (`reports/figures/*`).

---

## 🧭 Repro Tips

- Use stratified splits and report **baseline** vs. **model** metrics (F1, ROC‑AUC).  
- Keep **data leakage** out (exclude `duration`).  
- Log **best params** + **metrics** for each model and keep the **threshold** configurable.

---

## 📜 License

MIT (or choose a license aligned with your organization).
