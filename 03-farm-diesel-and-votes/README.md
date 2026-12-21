# Does harvest diesel exposure help predict the 2026 House swing?

[한국어 보고서](report-ko.pdf) · [Data, code and exhibits](https://github.com/skmun-github/us-agriculture-shipping-locks-and-fuel/raw/refs/heads/main/03-farm-diesel-and-votes/review-data.zip) · [All studies](../README.md)

Across 265 farming-dependent counties, the Democratic share of the two-party House vote rose by **3.97 percentage points** on average. Counties with larger modeled harvest costs showed no clear tendency to shift further toward Democrats. The estimated difference was −0.243 points per additional $100 per voting-age citizen, with a state-clustered 95% interval of −0.552 to +0.065.

**The prediction test favored leaving diesel out.** Holding out one state at a time, adding diesel exposure to acreage and baseline controls increased mean squared error from 3.5202 to 3.5541, or 0.96%. Eleven of 18 states improved, but larger losses elsewhere outweighed those gains. The test scores relative differences between counties facing the same contests. It cannot predict the average swing in a new state.

**Official returns changed one row.** The audit checked 508 of 630 counties across 17 states, including 238 of the 265 principal counties and 97.39% of residual exposure weight. [Florida’s District 2 table](https://floridaelectionwatch.gov/ContestResultsByCounty/140020) and [Gadsden County’s reports](https://enr.electionsfl.org/GAD/4066/Reports/) agree on one more Democratic and two more Republican votes. This affects only the 205-county party accounting. The remaining 122 unchecked counties retain the December 17 snapshot.

The ZIP includes the county audit, cross-validation predictions, state and regional deletions, methods and offline replay. Start with `START.md`. The [December 19 support study](https://github.com/skmun-github/us-agriculture-trade-and-transport/tree/c011292e497a2257f642e9cb03ba97c3d4c95fce/02-farm-exposure-and-house-votes) and [December 20 matched comparison](https://github.com/skmun-github/us-agriculture-market-access-and-fuel/tree/d3be833b354ed8af99d126fc9bbd958f53e8b55c/07-farm-votes) provide the baselines. The modeled cost is a regional exposure proxy. Individual voter behavior and causal effects remain unidentified.


---

**검토 자료**　압축을 풀고 `START.md`에서 시작하세요. ZIP 내부 파일 검증에는 `sha256sum -c SHA256SUMS`를 사용하세요.
