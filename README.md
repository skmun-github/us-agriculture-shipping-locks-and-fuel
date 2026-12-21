# 미국 농업 연구 5편

**2026년 12월 21일 재추정·확장판**　[한국어 통합 보고서 62쪽](reports-ko.pdf) · [전체 목차](questions.csv) · [실험별 근거와 재현 방법](VERIFICATION.md) · [고정 배포본](https://github.com/skmun-github/us-agriculture-shipping-locks-and-fuel/releases/tag/2026-12-21-v2)

수출업자가 한 곳만 확인한다면 어느 항만을 골라야 할까? 공사 일정과 농가 지원금 지급일은 어떤 조건에서 바뀌어야 할까? 농가 경유비가 큰 지역에서 선거 결과도 다르게 움직였을까? 각 연구에서 의사결정에 쓸 수 있는 정보와 사후에만 확인되는 결과를 나눠 비교했다.

| 독립 연구 | 12월 21일에 다시 계산한 결과 | 한국어 본문과 실행 자료 |
|---|---|---|
| [P1　선사별 컨테이너 부족](01-carrier-deficits/) | 20피트 건화물에서 주 1곳만 확인하면 합계 기준은 144주 중 86주, 선사별 예보를 더하면 **102주**에 부족을 찾았다. 사흘 전 PDF 생성 조건을 충족한 7주에서는 추가 적중이 없었다. | [PDF 12쪽](01-carrier-deficits/report-ko.pdf)　[ZIP 4.32 MB](https://github.com/skmun-github/us-agriculture-shipping-locks-and-fuel/raw/refs/tags/2026-12-21-v2/01-carrier-deficits/review-data.zip) |
| [P2　폭풍 경보와 대체항](02-backup-ports/) | 대체항 이력은 예측오차를 일관되게 줄이지 못했다. 692건의 검토 기회를 금액과 감소율에 절반씩 배정하자 큰 감소 **358건**과 실질 감소액의 **75.05%**를 포착했다. | [PDF 14쪽](02-backup-ports/report-ko.pdf)　[ZIP 13.65 MB](https://github.com/skmun-github/us-agriculture-shipping-locks-and-fuel/raw/refs/tags/2026-12-21-v2/02-backup-ports/review-data.zip) |
| [P3　수확기 경유비와 미국 하원 선거](03-farm-diesel-and-votes/) | 농업군 265곳에서 민주당 양당 득표율이 평균 3.97%포인트 올랐다. 경유비를 추가하자 주를 하나씩 제외한 평균제곱오차가 **0.96% 증가**했다. 농업비와 통근 여건을 반영해도 0.87% 늘었다. | [PDF 12쪽](03-farm-diesel-and-votes/report-ko.pdf)　[ZIP 3.73 MB](https://github.com/skmun-github/us-agriculture-shipping-locks-and-fuel/raw/refs/tags/2026-12-21-v2/03-farm-diesel-and-votes/review-data.zip) |
| [P4　곡물 운송과 갑문 정비](04-lock-maintenance/) | 2025년 긴급 운송을 주당 2만 5천 단톤으로 제한하면 42주 안에 처리 가능한 일정·인수 조건은 **20개 중 6개**였다. 주문과 운송 능력을 8주 더 포함하면 모두 가능했다. | [PDF 12쪽](04-lock-maintenance/report-ko.pdf)　[ZIP 7.56 MB](https://github.com/skmun-github/us-agriculture-shipping-locks-and-fuel/raw/refs/tags/2026-12-21-v2/04-lock-maintenance/review-data.zip) |
| [HFR　수확기 연료비 선지급](05-harvest-fuel-relief/) | 같은 85% 선지급에서 지역별 예상액에 비례해 지급하면 면적 비례보다 모형상 배분 오차가 **1,795만 달러** 줄었다. 연료 가격을 한 달 먼저 확정한 비중이 48~49% 사이일 때 순위가 바뀌었다. | [PDF 12쪽](05-harvest-fuel-relief/report-ko.pdf)　[ZIP 6.97 MB](https://github.com/skmun-github/us-agriculture-shipping-locks-and-fuel/raw/refs/tags/2026-12-21-v2/05-harvest-fuel-relief/review-data.zip) |

**건수와 금액은 다른 결정을 낳았다.** P2에서 감소율만 보고 고른 692건에는 큰 감소가 427건 있었지만 실질 감소액의 2.36%만 포함됐다. 전년 수출액만 보고 고르면 228건과 83.25%였다. 13~14쪽은 같은 시간 안에서 두 목표를 절충하는 방법을 다룬다. 명단에 포함된 감소액을 실제로 방어할 수 있는지는 알 수 없다.

## 연구 이력과 이번 가이드의 관계

**2026년 9~11월**　수출·선박 연료·저온 운송 연구에서 단순한 과거 이력과 비교하고, 예측 시점에 알 수 있었던 정보를 따로 보존하는 원칙을 가져왔다. 선거 자료와 작물 신고 면적은 발표 시점별로 대조했다. 다른 지역·산업의 추정 계수는 옮겨 쓰지 않았다.

**12월 17일 → [19일 연구 5편](https://github.com/skmun-github/us-agriculture-trade-and-transport/tree/c011292e497a2257f642e9cb03ba97c3d4c95fce) → [20일 연구 11편](https://github.com/skmun-github/us-agriculture-market-access-and-fuel/tree/d3be833b354ed8af99d126fc9bbd958f53e8b55c) → 21일 가이드 5종**　17일의 항만 분석과 선거 고정본에서 출발했다. 표의 날짜와 번호는 19일·20일 당시 공개본으로 연결된다. 이번 분석은 각 가이드의 표본을 따로 고정했다. 한 연구에서 예측력이 높았던 변수를 다른 연구의 설명변수로 자동 채택하지 않았다.

| 과제 | 앞선 공개 연구 | 12월 21일 가이드와 추가 실험 |
|---|---|---|
| **P1** | [19일 03](https://github.com/skmun-github/us-agriculture-trade-and-transport/tree/c011292e497a2257f642e9cb03ba97c3d4c95fce/03-imports-and-empty-containers) → [20일 01](https://github.com/skmun-github/us-agriculture-market-access-and-fuel/tree/d3be833b354ed8af99d126fc9bbd958f53e8b55c/01-carrier-warnings)<br>수입·공컨테이너 → 선사 경보 | P1 Phase IV 가이드·실험표·구현 키트<br>익명 응답을 복원해 주 1회 점검 대상을 정하고, 공개 시차와 월간 수출액으로 재평가했다. |
| **P2** | [19일 04](https://github.com/skmun-github/us-agriculture-trade-and-transport/tree/c011292e497a2257f642e9cb03ba97c3d4c95fce/04-west-coast-port-disruption) → [20일 02](https://github.com/skmun-github/us-agriculture-market-access-and-fuel/tree/d3be833b354ed8af99d126fc9bbd958f53e8b55c/02-backup-ports)<br>서부 항만 차질 → 대서양 폭풍 경보 | P2 Phase IV 가이드·스타터<br>누락 시장을 복원하고 예보 시각·선박 이동·실질 수출액을 대조했다. 두 종류의 검토 순위를 조합했다. |
| **P3** | [19일 02](https://github.com/skmun-github/us-agriculture-trade-and-transport/tree/c011292e497a2257f642e9cb03ba97c3d4c95fce/02-farm-exposure-and-house-votes) → [20일 07](https://github.com/skmun-github/us-agriculture-market-access-and-fuel/tree/d3be833b354ed8af99d126fc9bbd958f53e8b55c/07-farm-votes)<br>농가 비용 노출 → 농업군 비교 | P3 공동연구 가이드·키트<br>공식 개표를 다시 대조하고 농업비·통근·경유 구매 시점과 선거 주기를 바꿔 검증했다. |
| **P4** | [19일 05](https://github.com/skmun-github/us-agriculture-trade-and-transport/tree/c011292e497a2257f642e9cb03ba97c3d4c95fce/05-inland-waterway-economics) → [20일 03](https://github.com/skmun-github/us-agriculture-market-access-and-fuel/tree/d3be833b354ed8af99d126fc9bbd958f53e8b55c/03-lock-scheduling)<br>내륙 수운 → 사전출하와 공사 일정 | P4 결정 보고서의 P4-1과 P4-5<br>동일한 2020년 공사를 한 번만 세고, 상류 공사·트럭 운임·긴급 수송 한도와 정산 기한을 함께 바꿨다. |
| **HFR** | [20일 11](https://github.com/skmun-github/us-agriculture-market-access-and-fuel/tree/d3be833b354ed8af99d126fc9bbd958f53e8b55c/11-harvest-fuel-relief)<br>작물별 수확 비용과 지원금 배분 | HFR 2단계 가이드·파일럿<br>지급일에 알 수 있었던 면적·가격을 복원해 지역별 상한, 신용 제약과 차입 비용을 비교했다. |

**같은 날 공개한 두 판**　[첫 공개본](https://github.com/skmun-github/us-agriculture-shipping-locks-and-fuel/tree/babaffa)과 [텍사스 대조를 반영한 중간본](https://github.com/skmun-github/us-agriculture-shipping-locks-and-fuel/tree/88741686cb7f7513970e4d27e40281d6c0b1d2f6)은 기록으로 남겨 두었다. 이번 판은 P3와 HFR을 포함해 다섯 과제의 계산과 검증을 다시 수행했다. 이미 확인한 원자료·비교값은 출처를 보존해 재사용했다. 기존 결과를 본 후 설계한 추가 분석은 탐색적 검증으로 구분했다.

## 자료를 읽는 방법

- 통합본의 책갈피에서 과제와 절을 선택할 수 있다. 본문에 인쇄된 쪽수는 과제별 번호다. [전체 목차](questions.csv)에는 개별 쪽수와 통합 쪽수를 함께 담았다.
- 과제별 ZIP을 빈 폴더에 풀고 `START.md`를 연다. 원본이 큰 경우 분석용 추출본과 원문 주소, 취득 기록 및 처리 절차를 담았다. [파일 검증값](SHA256SUMS)과 ZIP 내부 검증값을 따로 제공한다.
- P3에서 공식 득표수를 대조하지 못한 122개 군은 12월 17일 값을 유지했다. P4는 실제 입찰과 계약을, HFR은 농가별 구매 내역을 관측할 수 없다. 지원금 배분 오차, 운송비 모의계산, 수출액 감소분을 합산해 편익으로 제시하지 않는다.

**수로 가격자료 정정**　이전 수집 목록의 링크 2,098개 중 419개는 다른 보고서였다. 대상 1,679개 중 1,675개를 받았고, 1,672개에서 호가 8,045행을 추출했다. 2020년 7월 양식 변경 전후의 수치를 이어 붙여 공사의 가격 효과를 추정하지 않았다.
