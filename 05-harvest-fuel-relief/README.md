# How much harvest fuel relief can be paid early?

[검토 자료 다운로드](https://github.com/skmun-github/us-agriculture-shipping-locks-and-fuel/raw/refs/heads/main/05-harvest-fuel-relief/review-data.zip) · [다섯 연구의 관계](../README.md)

**The proposed crop limits cannot deliver an 85% advance on the full 2026 roster.** They allow 74.71%. At that common release of $1.744 billion, varying early rates reduces modeled allocation distance by $3.81 million. Wheat accounts for $3.78 million of this improvement and waits 43 more days for $27.69 million. The ranking reverses if 16% of gallons are priced one month early.

[한국어 보고서](report-ko.pdf) · Methods (`methods.md` in ZIP) · Sources (`sources.md` in ZIP) · Offline reproduction (`START.md` in ZIP)

The [USDA program](https://www.fsa.usda.gov/hfr) provides for a one-time payment. We simulate two checks, one on November 2 and a second on December 15, with no recoveries. Each of nine crops receives $10 per acre of the previous crop year's final publicly reported acreage. This produces a $2.335 billion experimental budget. The target allocates that money in proportion to modeled increases in harvest diesel costs within each crop. Distance measures the dollars that would need to move to reach that target. Actual receipts, farm losses and budget savings are unobserved.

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


---

**검토 자료**　압축을 풀고 `START.md`에서 시작하세요. ZIP 내부 파일 검증에는 `sha256sum -c SHA256SUMS`를 사용하세요.
