# When do backup ports count?

**Historical use of a second port did not reliably improve forecasts of national export shortfalls.** Across five 2022–23 storms, adding route persistence increased average absolute error by 0.007 percentage points under equal market weights and 0.263 points under prior volume weights. With the same indicators for missing forecasts in both models, adding backup weather increased those errors by 0.014 and 0.095 points.

[한국어 보고서](report-ko.pdf) · [English decision memo](decision-memo.pdf) · [Data, code and exhibits](https://github.com/skmun-github/us-agriculture-shipping-locks-and-fuel/raw/refs/tags/2026-12-21-v2/02-backup-ports/review-data.zip) · [All studies](../README.md)

## What should a freight desk review first?

**The most useful priority list depends on the job.** After each of 17 advisory releases in 2022–23, we selected 10% of newly eligible markets, rounding up within each release. This put 692 of 6,810 assignments on a hypothetical review list. A large decline means that U.S. vessel shipments to the destination fell more than 25% below the same three months a year earlier.

| Priority for review | Large declines found | Shipments fell to zero | Share of gross kg decline | Share of real-dollar decline |
|---|---:|---:|---:|---:|
| Predicted percentage loss, standard model | 427 | 212 | 1.26% | 2.36% |
| Predicted percentage loss, including backup use | 425 | 211 | 1.25% | 2.35% |
| Standard prediction × prior-year vessel value | 279 | 20 | 90.63% | 83.37% |
| Prior-year vessel value | 228 | 6 | 90.01% | 83.25% |
| Prior-year vessel kg | 231 | 11 | 92.36% | 80.70% |
| Random selection, expected | 267 | 61 | 10.23% | 10.24% |

The standard list found more cases than a random draw of the same size. The middle 95% of random lists covered 243–291 large declines. Even this stronger list missed 2,202 of 2,629 large declines. The previous year's export value alone covered most of the dollar decline because the largest transactions dominate the total. Removing one storm at a time gave 81.5–84.8% for value ranking and 1.9–2.7% for standard percentage ranking.

At 30 minutes each, the 692 reviews require 346 hours. A wage benchmark from the [2021](https://www.bls.gov/oes/2021/may/oes_nat.htm) and [2022](https://www.bls.gov/oes/2022/may/oes_nat.htm) BLS surveys implies about **$7,802** in direct wages. Volume peaked at 179 reviews in a single advisory. A four-person team with six hours per release could handle only 364 reviews across all releases. This stress test assumes separate work shifts and drops unfinished cases. It excludes overhead and any cost of adjusting a booking. Coverage measures which declines appear on a list. It cannot measure revenue preserved.

Using a common [agricultural export price index](https://fred.stlouisfed.org/data/IQAG), the check-period assignments contained $1.863 billion of gross declines at 2022 prices. Keeping the earliest nonoverlapping windows reduced this to $1.680 billion. The same shipment can appear in more than one warning, declining markets are added without netting increases, and many causes other than storms affect exports. These sums are exposure measures.

## Can a single desk cover both objectives?

At the same 692 reviews, give half the slots at each release to predicted decline times prior value. Fill the rest by percentage risk among the remaining markets. This finds **358 large declines, 125 interruptions and 75.05% of the gross real-dollar decline**. Removing each storm in turn yields 71.45–76.71% dollar coverage. The earlier 2020–21 window gives 64.12%. A four-person shift at 30 minutes per case handles 364 reviews and finds 204 large declines covering 72.41% of dollars. Reserving four more people for six hours at each release adds 408 paid hours but only 72.5 active review hours.

![Allocation between case counts and dollar exposure](figures/K6-allocation.png)

These exploratory lists use fixed forecasts. A higher gross amount on the list need not mean a higher amount saved. Pages 13–14 report the staffing, overlap and timing comparisons.

## What changed in this review

In a fresh working directory we rebuilt the trade inputs, reprocessed all 52 checked days of regional vessel records and refitted every model. All 83 original inputs, result tables and figures in the rebuild ledger matched byte for byte. The extension adds vessel values, prices, wages, review budgets, two comparison fleets and tidal observations. It uses the same prediction models.

We restored 3,340 product–destination markets omitted by the old trade cache. We verified every one of 176 Census ZIPs, rebuilt the panel from the original monthly files and reconciled all 69,843 overlapping records with the earlier release. The [Census](https://www.census.gov/foreign-trade/data/PORTHS6XM.html) and [NHC](https://www.nhc.noaa.gov/archive/) warning cohort includes 32,222 observations in 6,705 markets across 44 Atlantic storms. We kept the 18,599 observations with no qualifying backup and distinguished them from 5,086 with a backup but no published risk. The remaining 8,537 had a published risk for the designated backup.

A shortfall measures how far three months of U.S. vessel exports fell below the same period one year earlier. We set increases to zero loss. The 4,386 cases with zero prior volume enter a separate ledger. The other 27,836 observations cover 43 storms. These counts refer to warning assignments. Multiple storms can affect the same underlying shipment month.

## Prediction results

Positive gains mean a smaller mean absolute error. Each storm receives equal weight. The two columns within a comparison change only the scoring weights across markets.

| Scoring period | Rows | Storms | Persistence, market | Persistence, volume | Backup weather, market | Backup weather, volume |
|---|---:|---:|---:|---:|---:|---:|
| 2020–21 validation | 9,104 | 16 | −0.141 | −0.409 | −0.089 | +0.415 |
| 2022–23 internal check | 6,810 | 5 | −0.007 | −0.263 | +0.002 | −0.080 |
| Annual rolling check, 2020–23 | 15,914 | 21 | −0.096 | −0.253 | −0.067 | +0.231 |

The conventional model includes port count, concentration, prior volume, recent activity, seasonal and market controls and the primary forecast. Persistence adds use of the designated alternative. The original weather columns above include an additional indicator for a missing combined forecast in the larger model. Inputs end three months before the issue month except for current forecast information. All checks are retrospective.

**What did the extra forecasts contribute?** In the final check, 717 observations had an eligible backup but no forecast for any alternative. The frozen comparison included the fraction of alternative volume with a forecast and a flag for missing risk at the designated backup. The larger model also distinguished a missing combined forecast from a low one. A post-review comparison gave both models identical missingness flags and left the larger model unchanged. The tiny original market gain disappeared. The forecast values increased market error in all five final storms.

| With identical missingness indicators | Gain by market | Gain by volume |
|---|---:|---:|
| 2020–21 validation | −0.057 | +0.033 |
| 2022–23 internal check | −0.014 | −0.095 |
| Annual rolling check | −0.039 | −0.003 |

* **Sensitivity to overlapping windows matters.** Restricting both training and scoring to nonoverlapping windows changed the final persistence result to +0.103 and +0.308 points. The same restriction gave −0.201 and −0.200 points in validation. This disagreement prevents a general conclusion.
* **Earlier quieter periods offer no evidence of a special warning benefit.** Across 9,492 pooled pairs, a trade-only persistence model gained −0.102 points during warnings versus +0.046 points in earlier months without a recorded qualifying warning. The 3,839 final-check pairs alone gave −0.040 and −0.152 points. Both deteriorated. The screen cannot exclude unrecorded local weather.
* **Few markets crossed the top-quintile threshold.** In the final check, 24 market–storm observations entered the highest risk quintile when persistence was added. Together they represented 12,480 metric tons of historical three-month-equivalent volume. One Ian market, 220710 to destination 3010, accounted for 12,005 of those tons.

## Can exits verify operational access?

We retrieved 52 [NOAA AIS archives](https://coast.noaa.gov/htdata/CMSP/AISDataHandler/2023/) totaling 18.82 GB and retained 6,415,531 regional position records before deduplication. For four ports around Idalia we required a 30-minute interior stay, outward channel crossing and offshore confirmation within two hours. Each gate was drawn from Coast Pilot geography and July tracks. The comparison uses the same weekday and clock three to six weeks earlier.

| Gateway | 96 h exits | Reference mean | Ratio | Placebos −1 / −2 weeks | Before / between / after closure reports |
|---|---:|---:|---:|---:|---:|
| Jacksonville | 7 | 15.25 | 0.46 | 1.25 / 1.05 | 7 / 0 / 0 |
| Port Canaveral | 3 | 3.50 | 0.86 | 0.29 / 0.86 | 3 / 0 / 0 |
| Wilmington | 5 | 8.75 | 0.57 | 1.14 / 0.80 | 0 / 0 / 5 |
| Morehead City | 2 | 2.25 | 0.89 | 0.00 / 1.33 | 1 / 0 / 1 |

The last column uses first and last clocked closure evidence as landmarks. A gap between reports carries no verified duration. The Coast Guard confirmed suspensions at [Wilmington](https://www.news.uscg.mil/Press-Releases/Article/3510514/coast-guard-sets-port-condition-zulu-for-the-port-of-wilmington-due-to-hurrican/) and [Morehead City](https://www.news.uscg.mil/Press-Releases/Article/3510403/coast-guard-sets-port-condition-zulu-for-the-port-of-morehead-city-north-caroli/) at 16:00 and 22:00 UTC on August 30. Both [reopened with restrictions](https://www.news.uscg.mil/Press-Releases/Article/3513570/coast-guard-opens-ports-of-wilmington-and-morehead-city-north-carolina-with-res/) the following night. [Unrestricted operations](https://www.news.uscg.mil/Press-Releases/Article/3514223/coast-guard-opens-ports-of-wilmington-and-morehead-city-north-carolina-continue/) returned on September 1. The absence of precise reopening times prevents a complete access schedule.

All ten Florida departures preceded the first clocked closure report for their port. Some could reflect evacuation. Morehead City's two exits came from a single vessel. At Wilmington two outbound crossings occurred around 22:14 and 22:44 local time on August 31. Individual permits are unknown. All 384 port-hours had some signal. At 07:00 UTC on September 3 both North Carolina ports had messages in only two or three minutes. The official record supports no complete schedule of operational hours, leaving strict 96-hour open shares between 0 and 1.

A week earlier, Port Canaveral had one exit and Morehead City had none. Both declines exceeded those during Idalia. The comparison windows may contain unrelated restrictions. Even if every signal were received, sparse traffic and these earlier swings would prevent an interpretation as reliable access.

**Masked track review.** Of 40 sampled exits, 37 appeared clear and three were uncertain. All 40 randomly sampled negative cases were arrivals. Of 13 harder failed crossings inspected separately, four were ambiguous. A second AI read agreed on 24 of 25 selected cases, including six shared uncertainties. A six-hour block check differed in one of 16 blocks. The additional exit interpolated by the algorithm came 12 seconds before the block ended. These are AI inspections. Human agreement, recall, permission and cargo contents remain unverified.

**Decision.** Stop developing the score and the operational proxy. The criteria for testing corridor exposures and cargo-handling experience were unmet. We retained the underlying ledgers, descriptive route accounting and failure checks. Neither test supports a standalone paper claiming that a backup port protects exports.

## Additional operating evidence

At four [NOAA tide gauges](https://api.tidesandcurrents.noaa.gov/api/prod/), we matched all 5,088 verified hourly heights to tidal predictions. Observed water exceeded predicted tide by as much as 74.6 cm in Wilmington and 48.3 cm near Morehead City. Both peaks exceeded all six earlier weekly windows. Jacksonville and Canaveral had larger differences in earlier weeks. Tidal residuals include effects of river flows and atmospheric conditions. A gauge cannot establish safe passage.

We reapplied the same gates to tankers and towing vessels. Jacksonville recorded one exit in each group against respective means of two and six. At Canaveral the counts rose to two and seven against means of 1.25 and 4.25. Only three distinct towing vessels made the seven exits. These small, mixed signals reinforce the limits of an access proxy.

## Files and limits

Open `START.md` inside the ZIP for a tested offline build, optional raw retrieval and the file map. The ZIP contains three original figures, five Korean charts, paired scores, source registers, exception notes and the script that generates the separate English memo. The [previous Atlantic release](https://github.com/skmun-github/us-agriculture-market-access-and-fuel/tree/d3be833b354ed8af99d126fc9bbd958f53e8b55c/02-backup-ports) and [West Coast archive](https://github.com/skmun-github/us-agriculture-trade-and-transport/tree/c011292e497a2257f642e9cb03ba97c3d4c95fce/04-west-coast-port-disruption) use different horizons and denominators. This study measures aggregate changes and forecast errors. It cannot establish that a particular exporter switched routes or that paying for a second gateway would have protected shipments.


---

**검토 자료**　압축을 풀고 `START.md`에서 시작하세요. ZIP 내부 파일 검증에는 `sha256sum -c SHA256SUMS`를 사용하세요.
