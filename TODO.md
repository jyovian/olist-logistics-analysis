# Project To-Do

## 1. Fix the analysis (correctness first)

- [X]  **Q4:** Collapse `fact_deliveries` to one row per order before joining reviews; confirm review total is ≤ 99,224
- [X]  **Q4:** Rewrite the "majority of bad reviews" claim; lead with "~47% of late-delivery reviews are 1-star vs ~8% for on-time" (using corrected numbers)
- [X]  **Q1:** Reframe Q1 as "overall on-time delivery performance" (on-time delivery rate 92.09%); drop the "fulfilment rate" framing, since the dataset has no failed-delivery outcome. Use "order items" wording, add a limits list, add a delivery date range by year, update business question 1 in `docs/data_model.md` (commit `5a826c7`)
- [X]  **Q1:** Add `is_delivery_complete` filter to the late-by-year query; numbers now 2,418 / 6,289 (commit `5a826c7`)
- [ ]  **Q1 (polish):** Typos ("there 6 late items", "goes up significantly than", "sucessfuly", "year's of data", "a more insightful information"); date-range paragraph ("starts on October", "october", "limit of acquiring the data from Kaggle"); limit 1 and limit 3 wording; drop "even with 2018's data not being a full-year data"; move the date-range table below the late-by-year text
- [X]  **Q3:** Add `is_delivery_complete` filter to the first "Reliability by Category Name" query and update the text below it (now 4 categories at 100%, incl. `fashion_childrens_clothes`; `flowers` / `costruction_tools_tools` dropped from the top-5 text; name fixed to `security_and_services`). Also fixed stale `furniture_decor` / `office_furniture` numbers and `bed_bath_table` rank (16th) in the 1000+ text
- [X]  **Q3:** Reword the size-vs-category conclusion: both gaps (4.36 / 2.86 pp) are small vs the 10.52 pp state gap (1,000+ only); size has no consistent pattern, only Bulky drops; destination may confound it
- [X]  **Q3:** Fix heading levels: renamed to `### Analysis (Category and Size)` so it reads as covering both parts
- [ ]  **Q3 (check):** A category named `Unknown` (22 items) passes `has_category`; check how it gets into `dim_products` in `02_cleaning_model.ipynb`
- [ ]  **Q5:** Add a baseline: how many sellers make up 80% of *total* deliveries? Compare to the 178
- [ ]  **Q5:** Choose and justify the state volume cutoff without reference to MA
- [ ]  **Q5:** Add a tie-breaker to the `seller_pareto` query (`ORDER BY late_deliveries DESC, late_rate_pct DESC, s.seller_id`). Ties currently change which 178 sellers make the top 80% on each run. Re-run and update the "11.03%" in the markdown, which matches none of the runs seen (10.99% / 11.01% / 11.04%)
- [X]  **Q3:** Add a tie-breaker to the 1000+ category query (`ORDER BY reliability_pct DESC, p.product_category_name_english`); `sports_leisure` now sorts before `toys`
- [X]  **Q2:** Remove or support the "weaker logistics infrastructure" claim (removed)
- [X]  **Q2:** Fix row counts read off the 0-based index: "26 states" → 27 (all rows), "13 states" → 14 (1,000+ table). Also fixed: AL 75.8% → 75.88%, typos ("berfore", "dedfined", "siingle", "warants", "..")
- [ ]  **Q2:** Bottom-states sentence lists CE, BA, PA, ES but skips RJ (3rd lowest, 87.02%); add a pointer to the RJ paragraph
- [ ]  Decide whether a delivery *on* the estimated date counts as late; document it and fix `is_late` if needed

## 2. Make it visible

- [ ]  Add charts to `03_analysis.ipynb`: Q1 trend, Q2 state ranking, Q3 size buckets, Q4 score distribution, Q5 Pareto curve
- [ ]  Finish the Power BI dashboard (Q4 page), commit the `.pbix`, and save screenshots to `reports/`
- [ ]  Write an executive summary with 3–4 recommendations, each tied to a number
- [ ]  Write the README: question, key findings, dashboard screenshot, pipeline diagram, tech stack, how to reproduce

## 3. Reproducibility & hygiene

- [ ]  Fix the translation CSV filename in `01_data_profile.ipynb` (`olist_product_category_name_translation.csv`)
- [ ]  Restart & Run All on every notebook, in order
- [ ]  Add `requirements.txt` and a Kaggle download link
- [ ]  Add `.gitattributes` (`* text=auto`) to stop line-ending churn
- [ ]  Move `todo_list.py` / `tasks.txt` out of the repo or add them to `.gitignore`
- [ ]  Update `docs/data_model.md` to match actual column names (e.g. `delivery_date_key`, no `product_vol_cm3`)
- [ ]  Spell-check all markdown (known: "noticable" in Q4's review-score text)
- [X]  Open a PR for `revisions` → `main` (Q4 + Q1) — merged as PR #10 (`a2bd81f`)
- [ ]  Delete the merged `revisions` branch (local and on GitHub)
- [ ]  Start each next chunk on a new branch from `main` (next: `revise-q3`), one PR per chunk

## 4. Stand-out extras (optional)

- [ ]  Route analysis: seller state → customer state, same-state vs cross-region late rates
- [ ]  Finish the size bucket in `dim_products` and reuse it in Q3 and Power BI
- [ ]  **Q1 follow-up:** Compare average promised days (purchase → estimated date) by year, to test whether the 2017→2018 late-rate rise came from slower deliveries or tighter estimates
- [ ]  Write a LinkedIn or blog post on one key insight, linking to the repo
