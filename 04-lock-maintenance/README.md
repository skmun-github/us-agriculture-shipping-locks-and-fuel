# When is it worth postponing a lock closure?

[한국어 보고서](report-ko.pdf) · [Data, code and exhibits](https://github.com/skmun-github/us-agriculture-shipping-locks-and-fuel/raw/refs/tags/2026-12-21-v2/04-lock-maintenance/review-data.zip) · [All studies](../README.md)

**A larger gain from waiting three weeks can make the last date less secure.** At La Grange in the 2025 scenario, allowing every buyer to receive early raised the model's gain from moving from the first to the fourth date by 495 thousand short ton-weeks. Yet the maximum weekly premium consistent with retaining date 4 fell from 1,304 to 1,148 in the same units. Date 3 became the closest competitor. Ten of 56 historical comparisons show this reversal. Without any construction premium both endpoint regimes selected the last date in all 56 cases. The earlier benchmark anticipated these counts.

![Date-specific costs and their minimum](figures/01-envelopes.png)

## What could change a decision?

* **Route.** [The 2020 notice](https://www.waterwayscouncil.org/file/222/IW%2019-11058%20LOCK%20CLOSURES%20Marseilles%20Starved%20Rock%20Peoria%20LaGrange.pdf) placed a 92-day closure inside a 121-day coordinated window. If all grain must pass the upstream works, moving only La Grange by three weeks restores no through service in the fixed upstream scenario. The sign of the interaction with early receipt reverses in three of four evaluation years when the through share moves from zero to one half.
* **Buyers.** At a weekly premium of 1,200 in 2025, guarding against the two extreme contract regimes favors date 4. Including intermediate shares favors date 3. Re-estimating orders and capacities for every five-season resample preserves the latter choice in only 20.48% of the 3,125 ordered draws. The exercise measures sensitivity to the training histories.
* **Freight and finance.** In a scenario with a $1 million weekly premium, 100 extra miles, 100 ordinary truck trips per day and $0.50 of additional delay cost per short ton-week, the 2025 model selected date 3. Its reduction in maximum regret relative to date 4 falls from about +$2,500 at earlier prices to −$264,400 at contemporaneous prices. The worst receiving state can differ across dates. At a fixed receiving share the comparison ranges from −$393,000 to +$129,000.
* **Capacity.** With emergency service capped at 25,000 short tons per week in that setting, only 6 of 20 combinations of dates and permissions clear in 42 weeks. No date works across all five receiving states. Extending settlement by eight weeks, including new orders and capacity, makes all 20 feasible. The terminal condition is consequential.
* **Timing of measurement.** We re-extracted 50 weekly 2026 USDA reports. All 49 comparable totals agree with the revised data to within 500 short tons. The [December 17 issue](https://www.ams.usda.gov/sites/default/files/media/GTR12172026.pdf) prints 98,000 tons for December 12 while the four online cells are missing. Moving the evaluation endpoint affects the hindsight ranking more than the rounding difference.

![Sensitivity of selected dates to re-estimated orders and capacity](figures/07-history.png)

## What remains unknown?

The [completion announcement](https://www.mvr.usace.army.mil/Media/News-Releases/Article/2398846/illinois-waterway-reopens-to-navigation-construction-complete/) records actual reopening dates. We could verify no alternative with the same resources, duration and authorized scope. The public record does not identify the bid schedule, orders, contract rights, emergency fleet or queue. None of 36 historical site/year/decision-time cells passed the original-publication screen. We therefore report a retrospective conditional appraisal. We cannot recommend a construction date or claim realized savings.

The 2020 pre-closure error fell by 17,860 short tons per week when the assumed early-eligible share moved from zero to one quarter. Two of six pre-2019 placebo seasons also improved. A single week accounts for more than the entire observed excess over the crop-median reference. These observations cannot establish a contract share.

This study joins P4-1 and P4-5 and builds on [December 19](https://github.com/skmun-github/us-agriculture-trade-and-transport/tree/c011292e497a2257f642e9cb03ba97c3d4c95fce/05-inland-waterway-economics) and [December 20](https://github.com/skmun-github/us-agriculture-market-access-and-fuel/tree/d3be833b354ed8af99d126fc9bbd958f53e8b55c/03-lock-scheduling). The ZIP contains dated sources, the full premium grid, sealed choices, path-level failures, residual checks, source tables for all 11 charts and a fresh run log.


---

**검토 자료**　압축을 풀고 `START.md`에서 시작하세요. ZIP 내부 파일 검증에는 `sha256sum -c SHA256SUMS`를 사용하세요.
