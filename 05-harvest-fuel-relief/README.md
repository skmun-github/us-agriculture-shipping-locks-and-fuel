# How much harvest fuel relief can be paid early?

[검토 자료 다운로드](https://github.com/skmun-github/us-agriculture-shipping-locks-and-fuel/raw/refs/tags/2026-12-21-v2/05-harvest-fuel-relief/review-data.zip) · [다섯 연구의 관계](../README.md)

**An 85% advance is feasible if per-acre rates can vary inside each crop.** Paying 85% of every local forecast cuts modeled allocation error by $17.95 million relative to a flat per-acre advance. Wheat accounts for $17.59 million. The advantage reverses if 49% of fuel is priced a month early, or if gallons per acre are equal within each crop.

[한국어 보고서](report-ko.pdf) · Rebuild offline (`START.md` in ZIP) · New experiments (`credit-methods.md` in ZIP) · Original methods (`methods.md` in ZIP) · Sources (`sources.md` in ZIP)

The [USDA program](https://www.fsa.usda.gov/hfr) provides for a one-time payment. We simulate two checks, one on November 2 and a second on December 15, with no recoveries. Each of nine crops receives $10 per acre of the previous crop year's final publicly reported acreage. This produces a $2.335 billion experimental budget. The target allocates that money in proportion to modeled increases in harvest diesel costs within each crop. Distance measures the dollars that would need to move to reach that target. Actual receipts, farm losses and budget savings are unobserved.

## Three ways to send $1.985 billion on November 2

Every crop releases 85% of its own budget. Only the distribution across counties and technical crop classes changes. A ceiling is each cell's share of the crop budget forecast using October acreage, historical harvest timing and regional prices through August.

| First check | Shifted from flat | Above forecast | Irreversible excess over final target | Final allocation error |
|---|---:|---:|---:|---:|
| Uniform per acre | $0 | $19.55m | $25.81m | $46.48m |
| Reduce checks above the ceiling and redistribute | $19.55m | $0 | $7.23m | $30.19m |
| Pay 85% of each local forecast | $115.00m | $0 | $2.28m | $28.53m |

The middle option reaches most of the improvement while moving much less early cash. A ±10% limit around the uniform advance leaves $7.02 million of unavoidable overcommitment relative to the forecast. Allowing ±25% eliminates it. Thirty-six independent linear programs verify the bounds. A zero forecast overrun can still leave irreversible errors once later evidence arrives. Payment ledger (`results/protected_payments.csv.gz` in ZIP) · Band comparison (`results/equity_bands.csv` in ZIP) · State and crop effects (`results/protected_geography.csv` in ZIP)

The choice also depends on what agencies intend to cover. A December [producer survey](https://www.fb.org/intel/markets/rising-diesel-costs-affect-all-of-agriculture) covers broader operations. The forecast-proportional rule loses its advantage when a hypothetical additional per-acre expense reaches just 6% of the gap between the survey median and modeled mean in five overlapping crops. That gap combines different populations, prices and scopes. It cannot identify actual non-harvest costs. Scope challenge (`results/broad_target.csv` in ZIP) · Purchase timing (`results/protected_crossings.csv` in ZIP)

## Does priority for borrowing needs help?

* Prior federal operating loan counts per farm track FY2025 state rankings closely, with Spearman correlation 0.942 across 50 states. The same comparison for non-real-estate interest prevalence gives 0.224. Neither variable identifies who borrows to buy fuel. Source checks (`results/credit_validation.csv` in ZIP)
* Shifting $3.30 million of the first checks using the county interest measure saves an extra $3,022 in interest when borrowing participation follows that same proxy. It costs $1,638 under universal borrowing. Allowing different state take-up while fixing national financed dollars at half the incremental fuel bill gives a range of −$15,123 to +$13,485. Invoice assumptions (`results/protected_costs.csv` in ZIP) · Common borrowing bounds (`results/protected_bounds.csv` in ZIP)
* At an 85% forecast-proportional advance, financing the entire increase in fuel expense at 7.51% saves $6.72 million of interest against $9.82 million of public carrying cost. Paying down full fuel invoices changes the net to +$4.49 million. On the one-point grid the incremental-bill balance crosses zero between 56% and 57% early cash, or between 38% and 39% with the 5.375% FSA direct rate. These partial financing comparisons exclude administration and welfare. Reserve grid (`results/reserve_grid.csv` in ZIP)

## Why the earlier 74.71% limit still matters

With a single amount per acre inside each crop, even its lowest forecast per acre constrains the whole crop. This restriction allows just 74.71% overall. At a common $1.744 billion release, varying crop rates reduces error by $3.81 million, of which $3.78 million comes from wheat. Wheat areas wait 43 more days for $27.69 million. The ranking reverses at 16% earlier pricing in that comparison.

## What changed after rebuilding the payment dates?

| Scenario | Early share | Uniform distance | Variable-rate distance | One-month pricing switch |
|---|---:|---:|---:|---:|
| Supplied pilot, 87 selected profiles | 85.00% | $26.40m | $19.62m | 35–36% |
| Full roster, August-based crop limits | 74.71% | $32.53m | $28.71m | 15–16% |
| Full roster, rule trained on previous settlement errors | 85.00% | $46.48m | $31.11m | 45–46% |

Compare dollars within a row. The pilot uses December acreage and announced rates, while the other rows use dated rosters and synthetic budgets. The last row permits early commitments above some August predictions. It advances 97.0% in corn, 51.1% in wheat and 25.9% in cotton. Matched payments (`results/comparison.csv` in ZIP) · Feasibility (`results/feasibility.csv` in ZIP) · Crop allocations (`results/alternative_rates.csv` in ZIP)

![Who gains early cash and who waits](figures/matched_cash.png)

The main gain is 0.163 percentage points of the budget. Excluding wheat and rematching the remaining dollars leaves about $15,000. Of 1,000 random permutations of the nine limits, 406 can fund the same advance and 29 improve on the proposed assignment. This is a diagnostic of the assignment of limits. Crop labels are not exchangeable.

## What can overturn the ranking?

![Fixed checks evaluated under different advance purchase shares](figures/purchase_reversal.png)

* With equal gallons per acre within crops on the evaluation side alone, uniform advances win by $3.00 million even under spot prices. A wheat-only machinery substitution using Missouri and Idaho budgets also favors the uniform rate by $3.00 million. The direction changes under both EIA prices and USDA farm quotes in a three-state winter wheat comparison.
* Counting only observed harvest increments reverses the result by $3.56 million. With tighter 10% and 90% endpoint screens and historical completion of missing calendars, variable rates lead by $4.42 million. Measurement tests (`results/variants.csv` in ZIP) · Purchase thresholds (`results/prebuy_switches.csv` in ZIP) · Quote comparison (`results/price_crosscheck.csv` in ZIP)
* Equal aggregate early cash does not equalize borrowing relief. At 7.51% private and 4.20% public interest, full financing of the incremental spot bill through December 15 offsets $6.63 million in private interest under crop limits against $8.63 million in public carry. Financing the entire fuel invoice makes the difference positive. Financing scenarios (`results/cash_timing.csv` in ZIP)

## How far does the evidence travel?

The December roster includes 11,950 county-by-class cells and 231.55 million acres. Current harvest calendars cover 200.65 million acres, or 86.7%. The unobserved share receives $359.18 million of the modeled target using historical proxies. Holding this missing mass fixed by crop and varying its placement gives a conservative joint gain range of $2.73–3.99 million. Changing the mass itself can erase the sign guarantee. These are assumption ranges without a confidence level.

![Expanding historical comparison](figures/years.png)

Only 2018, 2019, 2021 and 2022 have positive denominators for every crop in the original August validation sample. A flat fallback and calendar imputation keep the other years visible. The very large 2023 and 2024 swings occur in years with missing or zero denominators. They cannot establish predictive reliability. Historical machinery is partly standardized. The worst-regret rule trained through 2025 chooses delayed settlement under the joint financing and targeting scenarios.

The practical question is whether more precise final targeting warrants delaying payments to wheat regions. Procurement timing, harvest-only gallons and the outstanding share of fuel debt would change the answer. The comparisons support a conditional result about the value of keeping a reserve. They do not establish an optimal national advance rate.


## Verification

The second edition rebuilt the 29 original acreage archives and all 45 original return tables, then added 18 new tables on credit, geographic constraints and alternative targets. Every original return table matched byte for byte. Fresh-run comparison (`inputs/edition_replay.csv` in ZIP) · Second-edition choices (`new-design.md` in ZIP) · Reproduction log (`fresh-run.txt` in ZIP)


---

**검토 자료**　압축을 풀고 `START.md`에서 시작하세요. ZIP 내부 파일 검증에는 `sha256sum -c SHA256SUMS`를 사용하세요.
