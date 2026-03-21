# **Ferrari 2025: Expected vs Actual Points**

Season points get the most attention, but they actually combine several factors like pace, starting position, execution, reliability or penalties, and how well the car suits each track.
In this project, I built a re-runnable audit pipeline that turns Ferrari’s 398 points in 2025 into a structured, inspectable explanation. This way, instead of just blaming 'bad luck' or 'poor weekends,' we can measure the size of the gap and see what explains it best.  

## **The 2025 Ferrari audit: the results that matter**

Ferrari finished the 2025 season with **398 points**. Most people remember that number, but it doesn’t show how the team got there. In this project, I break down the season step by step and ask a more focused question:

> **Given Ferrari’s pre-session context (pace, grid, form, track), what would we have expected, and what kind of shortfall did we actually see?**

When we compare the season to a leakage-safe expected-points baseline, the story becomes clear and measurable instead of just opinion.  

### **Season totals (Ferrari 2025)**

| Metric | Value |
|---|---:|
| Actual points | **398.0** |
| Expected (one-stage) `exp_one_stage` | **≈ 451.24** |
| Expected (normal execution) `exp_normal` | **≈ 489.92** |
| Expected (two-stage risk-adjusted) `exp_risk_adj` | **≈ 465.69** |
| **Net gap** `Σ(exp_normal − actual)` | **≈ 91.92** |


#### **Interpretation:**   

Under a **normal-execution** view of what Ferrari’s season “should” have looked like based on pre-session signals, the benchmark sits around **~490 points**. The difference between that and reality is a **~92-point** season deficit.

That’s the main gap to focus on.

### **Diagnostic “points lost” buckets (clipped audit totals) + bootstrap 95% CIs:**  

These buckets are **diagnostic**, **not causal**. They’re designed to answer: *what is the shortfall most consistent with?*  
They only include losses, so they don’t add up to a total with both gains and losses. This is intentional.

| Bucket | Point estimate | 95% CI |
|---|---:|---:|
| Total clipped loss `lost_total` | **≈ 158.53** | **93.84–228.05** |
| A — Reliability `lost_reliability` | **≈ 68.51** | **15.76–135.25** |
| B — Qualifying conversion `lost_conversion` | **≈ 68.83** | **31.49–116.04** |
| C — Residual / track / other `lost_track` | **≈ 21.19** | **2.84–53.25** |

#### **Interpretation:**  

Two main factors explain most of the season’s shortfall:  
* **Reliability/penalty-like wipeouts (A)** and **conversion misses (B)** are roughly tied at **~69 points** each in the point estimate.
* **Residual / track / other (C)** is smaller (**~21 points**), but non-trivial.
* The **intervals are wide** because the bootstrap resamples **only 24 weekends**, so a few extreme weekends can move totals a lot. That’s not a flaw; it’s the honest uncertainty to report.  

### **Reconciling “bucketed loss” vs the single net gap (weekend-total clipping)**  

A common confusion is: *“Why does it look like we lost 158 points, but the gap is only 92?”*  
This audit explains how those numbers relate.  

* Underperformance mass (weekends below baseline): **≈ 129.59**
* Overperformance offsets (weekends above baseline): **≈ 37.67**
* **Net gap: 129.59 − 37.67 ≈ 91.92**

#### **Interpretation:**  

Ferrari’s shortfall wasn’t just **92 points**. Over the season:

* they had about **130 points** of weekends where results were below expectations,
* partly balanced by about **38 points** from weekends where Ferrari did better than expected,
* which leaves the net deficit of about **92 points**, the main number to remember.

This connects the detailed audit numbers to the overall story of the season.

### **Why the baseline is trustworthy (model + uncertainty + explainability)**

Behind the scenes, the expected-points model uses **time-aware cross validation** without looking ahead. It also includes **conformal intervals**, so the uncertainty is clear rather than assumed.  

* Best model (time-aware CV, 2018–2024): **ElasticNet**  
MAE **≈ 2.695**, RMSE **≈ 4.226**  
* Split conformal (90% intervals):  
session coverage **≈ 0.897**, team-weekend coverage **≈ 0.946**  
Coverage drops in the **high-points tail**, where outcomes are rarer and more volatile.
* To check the model’s explainability: **qualifying position** is the main factor, followed by **qualifying depth**, **grid spot**, and **form** signals. This matches the usual link between qualifying and points, with no signs of data leaks in the top features.


#### **Interpretation:**  

The model works as a racing model should. It bases expectations on pace and starting position, adjusts for context, and is honest about uncertainty, especially for wins and podiums, which are always harder to predict.


## **What’s in this repo**  

(This repo commits `outputs/` so readers can view the full audit results without re-running the notebook.)
- `ferrari_2025_expected_vs_actual.ipynb`: the full end-to-end audit notebook (source of truth).
- `outputs/figures/`: generated figures used in analysis + writeups.
- `outputs/attribution_2025.csv` and `outputs/attribution_2025.parquet`: Ferrari 2025 attribution ledger exports.
- `outputs/manifest.json`: reproducibility manifest (versions, cache report, key totals, artifact paths).

**Repository layout**  

```
.
├── README.md
├── .gitignore
├── ferrari_2025_expected_vs_actual.ipynb
├── requirements.txt
└── outputs/
    ├── attribution_2025.csv
    ├── attribution_2025.parquet
    ├── manifest.json
    └── figures/
        ├── expected_vs_actual_ferrari_2025.png
        ├── waterfall_ferrari_2025_totals_signed.png
        ├── worst_weekends_bucket_stack.png
        ├── bootstrap_total_lost.png
        ├── bridge_under_over_net_gap.png
        ├── shap_global_bar.png
        ├── ...
        ├── resid_by_circuit_type_filtered.png
        ├── resid_by_downforce_proxy.png
        └── drift_mae_by_season_two_baselines.png
```


## **How the notebook works (pipeline overview)**  

This notebook works like an audit pipeline. Each stage creates a table you can review, along with a few saved files such as figures, CSVs, and a manifest. These help make the final results easy to reproduce.

### **1) Data foundation (cached + integrity-gated)**

* It pulls the schedule, race results, sprint results, and qualifying data from an Ergast-compatible API using the Jolpica endpoint. Local caching makes reruns fast and consistent.
* It also collects driver and constructor standings for each round. Round 0, which is the previous season's final standings, serves as a simple way to measure pre-season strength.
* All data is standardized to one modeling level: driver by points-paying session (race or sprint). This creates a consistent session ledger with join keys: (`season`, `round`, `driverId`, `constructorId`, `session_type`).   


At this stage, you should check row counts, unique keys, grid edge cases like pitlane starts, that there is one qualifying row per round, and that standings match up.

### **2) Strictly pre-session features (anti-leakage by design)**  

All features are built only from information that is available **before the session begins**.
* **Qualifying pace context** (race qualifying) where legally usable.
* **Session grid** (real starting position; penalties/pitlane starts captured implicitly; pitlane flagged).
* **Standings-as-of previous round** + **rolling form** (driver + constructor, lagged).
* **Teammate context** (teammate grid and qualifying gap when available).
* **Circuit metadata** (street/permanent/hybrid, downforce proxy, region; altitude is intentionally sparse unless mapped).
* **Leakage-safe weather climatology** (Open-Meteo archive averages from *prior years only*; not race-day realized weather).
* Missingness flags are included so the model can tell the difference between data that is missing on purpose and random gaps.

> Sprint qualifying data for 2024 and later is left blank on purpose. In the current format, race qualifying can happen after the sprint, and Ergast-style sources do not always provide sprint qualifying data. Including these features would risk leaking future information.  

At this step, check that sprint qualifying features for 2024 and later are almost all NA, as expected.  

### **3) Time-aware model selection (2018–2024 only)**  

* Uses **expanding-window (forward) CV splits by weekend** to mirror live usage: train on past → predict future.
* Benchmarks multiple model families under the *same* protocol (baseline mean, ElasticNet, tree ensembles, kNN, CatBoost when available, NegBinom when available).
* Selects the best model by **CV MAE** (ElasticNet in this run), then runs an **ablation ladder** to quantify what each information source buys you:
  baseline → +circuit → +form/standings → +qual pace → +weather → full.  

At this point, check that the best model is consistent and that the ablation results make sense. Qualifying pace gives a big improvement, while weather has little effect in this run.


### **4) Uncertainty layer #1: split conformal prediction intervals**  

* Fits the selected model on a time-respecting training window and calibrates residual quantiles on the most recent slice.
* Produces **90% prediction intervals** and audits coverage/width at:

  * session level (overall + by race/sprint)
  * predicted points bins (coverage is hardest in the high-points tail)
  * constructor-weekend totals (summing session intervals)

Here, check that the actual coverage is close to the target overall, with some expected drop-off for high-point predictions.


### **5) 2025 audit staging (true out-of-sample baselines)**

The notebook creates the 2025 expected points ledger in two different ways:  

* **Walk-forward**: for each 2025 round, the model trains only on data available before that round and then predicts that round.
* **Frozen**: train once on 2018–2024, score all 2025 sessions in one pass.

Each session gets three baselines:

1. `pred_points`: one-stage expected points
2. `pred_points_normal`: “normal execution” expected points (trained on non-reliability cases)
3. `pred_points_risk_adj`: risk-adjusted expectation using a reliability classifier (`p_reliability`) 

At this step, check that the prediction rows match the session ledger, all joins to actual results are complete, and the risk-adjusted values never exceed the normal baseline.


### **6) Ferrari audit + attribution diagnostics**

* Aggregates session predictions to **driver-weekend** and **team-weekend** totals (Ferrari focus).
* Shortfalls are broken down into a diagnostic bucket ledger with limited values:  

  * **A — Reliability:** losses in reliability-flagged sessions
  * **B — Conversion:** missed points from starting context / qualifying-to-points conversion
  * **C — Residual / track / other:** remainder after A+B (track mismatch signal lives here)  

* Multi-year context is added at this stage:

  * Ferrari-only circuit residual priors (2019–2024) with shrinkage
  * circuit meta comparisons (2025 vs history)
* Adds explainability:

  * global SHAP (or permutation-style SHAP path for sklearn)
  * alignment checks ensuring the explainability baseline matches the scoring baseline used downstream.  

At this point, check that attribution is complete, the worst weekends can be explained, and the SHAP drivers make sense. There should be a clear link from qualifying to points, with no obvious data leakage.

### **7) Uncertainty layer #2: bootstrap CIs for 2025 bucket totals**

Separately from prediction intervals, the notebook bootstraps **weekends** to quantify uncertainty in **season-level bucket totals** (A/B/C and lost_total). This answers: *how sensitive are the attribution totals to which weekends were sampled?*  

At this step, check that the bucket identities are correct, there are no NaNs in the summed inputs, and the confidence intervals get wider when the sample size is small.

## **Key figures (from `outputs/figures/`)**

### **Season narrative figures**
- `outputs/figures/waterfall_ferrari_2025_totals_signed.png`  
  *Season closure:* Expected (normal) + signed A/B/C components = Actual (must close).
- `outputs/figures/expected_vs_actual_ferrari_2025.png`  
  *Weekend trajectory:* actual vs expected across the calendar (+ prediction intervals).
- `outputs/figures/sprint_vs_race_contribution_ferrari_2025.png`  
  *Sprint vs race mix:* season sums by session type.
- `outputs/figures/worst_weekends_bucket_stack.png`  
  *Worst weekends:* stacked bucket losses for interpretability.
- `outputs/figures/bridge_under_over_net_gap.png`  
  *Bridge reconciliation (weekend-total clipping):* underperformance vs overperformance → net gap.
- `outputs/figures/bootstrap_total_lost.png`  
  *Uncertainty:* bootstrap distribution for total clipped loss.
- `outputs/figures/shap_global_bar.png`  
  *Explainability:* global feature importance.
- `outputs/figures/resid_by_circuit_type_filtered.png` and `outputs/figures/resid_by_downforce_proxy.png`  
  *Residual diagnostics:* compare 2019–2024 vs 2025 by circuit descriptors.
- `outputs/figures/drift_mae_by_season_two_baselines.png`  
  *Drift check:* MAE by season under one-stage vs normal-exec baselines.

> Note: per-event SHAP waterfalls are also saved (e.g., `outputs/figures/shap_waterfall_*.png`) for the two “worst buckets” exemplars.


## **Reproducibility**

I designed this repo so you can rerun the full audit **end-to-end** and get the same tables, figures, and headline numbers (modulo upstream API availability).

### **Data sources**

* **Race / Sprint / Qualifying / Standings:** Ergast-compatible API (Jolpica endpoint).
* **Weather context (optional):** Open-Meteo **Archive** API, used strictly as **climatology** (multi-year averages around the event date; never race-day realized weather).

### **Caching + deterministic reruns**

* All API responses are cached locally, so reruns don’t re-download data (see `outputs/manifest.json` for cache hit rate + request counts).
* The **first run** can be slower because weather climatology is computed per event date; subsequent runs are fast because the climatology table is cached.
* Randomness is controlled via a fixed `RANDOM_SEED` to keep sampling steps (e.g., explainability subsets, bootstraps) reproducible. 

> `outputs/` is committed so you can browse results immediately; re-running the notebook will regenerate these files.

### **How to run**  

**1) Create an environment (recommended)**

```bash
python -m venv .venv
source .venv/bin/activate   # macOS/Linux
# .venv\Scripts\activate    # Windows
```

**2) Install dependencies**

```bash
pip install -r requirements.txt
```

**3) Launch Jupyter**

```bash
jupyter notebook
```

Then open and run: `ferrari_2025_expected_vs_actual.ipynb`  


### **About `outputs/` in this repo**

This repo **commits `outputs/`** so you can review figures, attribution exports, and the `manifest.json` without rerunning anything.
If you rerun the notebook end-to-end, it will **regenerate** the contents of `outputs/` deterministically (same seeds, same pipeline), assuming upstream APIs are reachable.

### **Git LFS for large artifacts**

If `outputs/figures/` grows (many PNGs) or you start adding larger files (e.g., parquet histories), consider enabling **Git LFS** so the repo stays fast to clone:

```bash
git lfs install
git lfs track "outputs/figures/*.png"
git lfs track "outputs/*.parquet"
git add .gitattributes
```

### **Provenance + audit trail (manifest)**

`outputs/manifest.json` is the “receipt” for this run. It records:

* package versions (Python / numpy / pandas / sklearn / etc.)
* cache report (hit rate, network calls)
* chosen model + feature count
* key season totals and the paths to generated artifacts (figures + attribution exports)


## **Interpretation notes (so you don’t over-claim)**

* **Buckets are diagnostic, not causal.** They explain what the gap is *consistent with* under this baseline/model, not definitive “causes.”
* **Clipped loss totals ≠ net championship gap.** “Points lost” counts all underperformance mass; the net gap subtracts the weekends where Ferrari beat the baseline.
* **Circuit metadata is heuristic.** `circuit_type` and `downforce_proxy` are useful for pattern checks, but they’re not a physics-grade track model.
* **Uncertainty is explicit and measured.** Conformal intervals are calibrated on history and coverage is reported; it’s expected that coverage is harder in the high-points tail (wins/podium-level sessions).


## **Links**
- Project notebook (repo root): `ferrari_2025_expected_vs_actual.ipynb`   
- Figures: `outputs/figures/`  
- Manifest: `outputs/manifest.json`  
- Medium article (Part 1): https://medium.com/formula-one-forever/ferrari-2025-expected-vs-actual-points-part-1-c04e32c8ea81
- Medium article (Part 2): https://medium.com/@nahid.nm57/ferrari-2025-expected-vs-actual-points-part-2-9ab1a8974cef


⭐ Hope you find this project as instructive and insightful as I did while building it!