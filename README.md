# MMGMT 722 – Assignment 4: J&J Market Express

Code and data for the J&J Market Express case (online grocery orders at five stores, 7 Sep – 1 Nov 2026).
The written answers, charts and memos are in the separate report (PDF) submitted on A2L.

## Contents

| File | What it does |
|---|---|
| `jj_market_express.duckdb` | The database, including the tables and views created in this assignment (see below) |
| `Part1_Explore_Data.ipynb` | Part 1 – performance measure, tables and links, inner-join diagnosis, cleaning, order outcomes, `orders_context` (all data work in SQL) |
| `Part2_Store_Dashboard.ipynb` | Part 2 – Elmsford dashboard at 7:00 PM on Sat 10 Oct 2026 (Plotly Express) and the memo to the shift lead |
| `Part3_Failure_Prediction.ipynb` | Part 3 – prediction-moment dataset, failure models, alert threshold, time-to-pickup models |
| `Part4_0_Prepare_Reviews.ipynb` | Part 4 preparation – review split (group-aware, stratified) and store links, written to `outputs/` |
| `Part4_Reviews.ipynb` | Part 4 – DistilBERT fine-tuning, sentiment-model comparison, store comparison, 4(d) (needs a Colab GPU) |
| `outputs/` | Tables (CSV) and charts (HTML) produced by the notebooks; also the CSV inputs for `Part4_Reviews.ipynb` |
| `outputs/part4_results/` | Results of `Part4_Reviews.ipynb` from Colab (tables and charts; the fine-tuned model is not included because of its size) |
| `AI_Appendix.md` | How AI tools were used in this assignment (also at the end of the report) |

### Objects created in `jj_market_express.duckdb`

The original tables (`orders`, `stores`, `customers`, `reviews`, `staffing`, `weather`) are unchanged.

| Object | Type | Description |
|---|---|---|
| `orders_clean` | view | Store IDs normalised with `UPPER(TRIM())`, exact duplicate rows removed, 40 `TST` test copies removed, inner join to `stores`, plus `status` and `ts_issue` columns (40,212 orders) |
| `orders_dropped` | view | Audit log of every removed record and the reason (120 duplicates, 40 TST copies) |
| `orders_context` | view | `orders_clean` + staffing (store, date, hour of placement) + weather (date, hour of placement), LEFT JOINs |
| `p3_failure_rows` | table | Part 3 training data: one row per order per 5-minute prediction moment, point-in-time features and the failure label (183,638 rows) |

## How to run

Run the notebooks in order: Part 1 → Part 2 → Part 3 → Part 4 preparation → Part 4.

**In Google Colab**
1. Open a notebook in Colab and run the first code cell. It upgrades `duckdb`, because Colab's preinstalled version
   may be too old to open the file. Then choose **Runtime → Restart session** and continue from the next cell.
2. Upload `jj_market_express.duckdb` when asked. Work on your own copy; MotherDuck is not used.
3. `Part4_Reviews.ipynb` needs a GPU (**Runtime → Change runtime type → T4 GPU**). Upload the four `outputs/part4_*.csv`
   input files when asked.

**Locally**: open the notebooks with Jupyter from this folder, with `duckdb`, `pandas`, `scikit-learn` and `plotly`
installed.

All notebooks are saved with their outputs (`Part4_Reviews.ipynb` was run in Colab on a T4 GPU). Re-running Part 1 and Part 3
re-creates the same views and table (`CREATE OR REPLACE`).

## Methods summary

- **Point-in-time rule:** Part 2 snapshots and every Part 3 feature use only events at or before the moment in question.
  This is checked by a "future-erasing" test that rebuilds features after deleting all later events.
- **Splits:** Part 3 uses a chronological split by order date. Train is 7 Sep – 18 Oct (tuning: fit 7 Sep – 4 Oct,
  validate 5–18 Oct) and test is 19 Oct – 1 Nov, so no order and no date is on both sides. Part 4 uses a 70/15/15
  split stratified by label, with identical review texts kept together.
- **Preprocessing:** imputation, scaling and encoding sit inside scikit-learn pipelines, fitted on training data only.
  Thresholds and hyperparameters are chosen on validation data only.
