# Which port should a container desk call first?

[한국어 보고서](report-ko.pdf) · [Decision memo](decision-memo.pdf) · [Data, code and exhibits](https://github.com/skmun-github/us-agriculture-shipping-locks-and-fuel/raw/refs/tags/2026-12-21-v2/01-carrier-deficits/review-data.zip) · [All studies](../README.md)

**Anonymous responses helped locate a reported shortage. They did much less to identify export losses.** If a desk checked one gateway per week, adding the distribution of next-week carrier forecasts to the aggregate model found shortages in 102 of 144 weeks, up from 86. Both rules had the current report. Neither observes a specific customer's contract.

![Weekly scores and priority checks across equipment types](figures/05-priority.png)

Three tests change the business interpretation.

* **Real lead time.** Rank the 1,048 available alternatives before seeing which following reports survive. The advantage is 15–17 checks over 150 weeks under cover dates. Requiring a PDF creation date at least three days ahead leaves seven weeks and no incremental hits. Creation is only a proxy for the timing of release.
* **Capacity.** With handling limited to 100 boxes per visit, the richer rule located 4.12 more potentially actionable boxes per check. The eight-week block interval extends from −0.57 to +8.63. Carrier permission, costs and assignment success are unknown.
* **Economic scale.** Re-extracting 99 months of Census exports reproduced all 672 original gateway-month weights. In a separate monthly exercise, selecting by predicted decline rate covered 12.2% of the gross dollar drop. Ranking by the previous year's export value covered 43.0%. That decline includes price and demand movements.

![Coverage of gross dollar declines](figures/08-triage.png)

The conditional slope on hidden shortages corresponds to −31.45 tonnes for ten boxes and a 60-point historical exposure gap. Two gateways supply 80% of the identifying variation. The restricted wild-cluster p-value is 0.3994. We cannot identify how much agricultural product was lost or redirected.

The analysis extends [December 19's equipment data](https://github.com/skmun-github/us-agriculture-trade-and-transport/tree/c011292e497a2257f642e9cb03ba97c3d4c95fce/03-imports-and-empty-containers) and [December 20's warning study](https://github.com/skmun-github/us-agriculture-market-access-and-fuel/tree/d3be833b354ed8af99d126fc9bbd958f53e8b55c/01-carrier-warnings). The ZIP includes a ten-row guide tracker, archived URLs and hashes, data, code, a bilingual handoff and figure sources. Run `bash replay.sh` in the environment described in `START.md`.


---

**검토 자료**　압축을 풀고 `START.md`에서 시작하세요. ZIP 내부 파일 검증에는 `sha256sum -c SHA256SUMS`를 사용하세요.
