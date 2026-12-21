# 미국 농업 연구　항만·갑문·농촌 선거·연료비 지원

**2026년 12월 21일 실행·검증판**　·　연구 2개 공개　·　한국어 보고서 5쪽　·　과제별 독립 실행 자료

같은 항만에 장비가 남는데도 선사별 부족이 생길까? 곡물을 미리 받을 수 있으면 공사를 언제 시작하는 게 유리할까? 농가 경유비는 지역별 득표율과 지원금 배분을 얼마나 설명할까? 아래 표에서 연구별 결과와 검산 자료를 열 수 있다.

| 연구 폴더 | 이번 검증에서 확인한 점 | 보고서와 자료 |
|---|---|---|
| [P3　농가 경유비와 하원 선거](03-farm-diesel-and-votes/) | 630개 군 중 504개를 공식 개표와 대조했다. 농업군 265개에서 주를 하나씩 제외하자 경유비 추가 시 예측오차가 0.96% 늘었다. | [한국어 3쪽](03-farm-diesel-and-votes/report-ko.pdf) · [ZIP 2.04 MB](https://github.com/skmun-github/us-agriculture-shipping-locks-and-fuel/raw/refs/heads/main/03-farm-diesel-and-votes/review-data.zip) |
| [HFR　수확기 연료비 지원](05-harvest-fuel-relief/) | 두 정책 모두 74.71%를 먼저 지급하면 작물별 방식의 배분 오차가 약 381만 달러 줄었다. 한 달 전 가격 확정 비중이 15%에서 16%로 오르면 순위가 바뀐다. | [한국어 2쪽](05-harvest-fuel-relief/report-ko.pdf) · [ZIP 5.67 MB](https://github.com/skmun-github/us-agriculture-shipping-locks-and-fuel/raw/refs/heads/main/05-harvest-fuel-relief/review-data.zip) |

## 선행 결과가 이번 가이드와 만나는 지점

**2026년 하반기**　수출·운송 실험에서 단순한 과거 이력과 판본별 관측 시점을 비교한 경험을 살렸다. 11월부터 수집한 군별 선거 자료와 작물 신고 면적의 발표 시점별 파일은 P3와 HFR에서 각기 다른 용도로 썼다. 유럽 선박 연료 추정치나 다른 연구의 효과계수를 미국 농가 비용에 대입하지 않았다.

**12월 17일 → [19일 연구 5편](https://github.com/skmun-github/us-agriculture-trade-and-transport/tree/c011292e497a2257f642e9cb03ba97c3d4c95fce) → [20일 연구 11편](https://github.com/skmun-github/us-agriculture-market-access-and-fuel/tree/d3be833b354ed8af99d126fc9bbd958f53e8b55c) → 21일 후속 검증**　17일의 항만 분석과 선거 고정본이 출발점이다. 19일에는 항로·장비·수로와 농촌 비교군을 구축했고 20일에는 경보·기상·사전출하·지원금 배분을 검토했다. 아래 번호는 해당 날짜의 저장소 폴더로 연결된다. 21일에는 이번에 전달된 다섯 가이드의 신규 질문을 평가했다.

| 코드 | 12월 19·20일 자료와 이전 결과 | 12월 21일 가이드와 새 검증 |
|---|---|---|
| **P1** | [19일 03](https://github.com/skmun-github/us-agriculture-trade-and-transport/tree/c011292e497a2257f642e9cb03ba97c3d4c95fce/03-imports-and-empty-containers) → [20일 01](https://github.com/skmun-github/us-agriculture-market-access-and-fuel/tree/d3be833b354ed8af99d126fc9bbd958f53e8b55c/01-carrier-warnings)<br>항만 합계가 0 이상이어도 선사별 부족이 드러나는 353주 | P1 Phase IV 가이드·실험표·구현 키트<br>익명 선사별 부족량과 공개 시각을 대조하고 예측·이전 가능성을 검증 |
| **P2** | [19일 04](https://github.com/skmun-github/us-agriculture-trade-and-transport/tree/c011292e497a2257f642e9cb03ba97c3d4c95fce/04-west-coast-port-disruption) → [20일 02](https://github.com/skmun-github/us-agriculture-market-access-and-fuel/tree/d3be833b354ed8af99d126fc9bbd958f53e8b55c/02-backup-ports)<br>서부 항만 차질의 물량 중첩률에서 대서양 폭풍 경보로 확장 | P2 Phase IV 가이드·스타터<br>경보 당시 이용할 수 있던 대체항의 예측력과 실제 출항 기록을 분리 |
| **P3** | [19일 02](https://github.com/skmun-github/us-agriculture-trade-and-transport/tree/c011292e497a2257f642e9cb03ba97c3d4c95fce/02-farm-exposure-and-house-votes) → [20일 07](https://github.com/skmun-github/us-agriculture-market-access-and-fuel/tree/d3be833b354ed8af99d126fc9bbd958f53e8b55c/07-farm-votes)<br>농업군과 비교군의 득표율 차이를 정당별 표수와 선거구 구성으로 분해 | P3 공동연구 가이드·키트<br>12월 17일 고정본을 공식 개표와 대조하고 농업군 안에서 경유비의 추가 예측력을 검증 |
| **P4** | [19일 05](https://github.com/skmun-github/us-agriculture-trade-and-transport/tree/c011292e497a2257f642e9cb03ba97c3d4c95fce/05-inland-waterway-economics) → [20일 03](https://github.com/skmun-github/us-agriculture-market-access-and-fuel/tree/d3be833b354ed8af99d126fc9bbd958f53e8b55c/03-lock-scheduling)<br>직전 8주 물량과 네 착공일 비교. 추가 공사비가 없으면 마지막 날짜가 유리 | P4 결정 보고서 (P4-1 + P4-5)<br>P4-1과 P4-5를 묶어 수취 조건·상류 공사·날짜별 추가 비용을 함께 계산 |
| **HFR** | [20일 11](https://github.com/skmun-github/us-agriculture-market-access-and-fuel/tree/d3be833b354ed8af99d126fc9bbd958f53e8b55c/11-harvest-fuel-relief)<br>작물별 고정 예산 아래 수확 시기와 가격을 반영한 지역 배분 | HFR 2단계 가이드·파일럿<br>같은 조기 지급액과 작물별 예산에서 두 차례 지급·정산 규칙을 비교 |

같은 2020년 수로 공사를 중복 집계하지 않도록 P4의 사전출하와 일정 최적화를 한 폴더에 담았다. 20일판의 비료·브라질산 대두·철도·아이오와 원고는 이번 다섯 가이드의 실험 범위 밖이다. P3의 선거 예측과 HFR의 지원금 모의계산도 서로의 결과를 설명변수로 쓰지 않는다.

## 검토 방법

- **본문부터 읽을 때**　과제명은 연구 설명, 한국어 링크는 PDF로 연결된다. 날짜별로 표본과 질문이 다르므로 시점 간 수치 차이를 정책 효과로 해석하지 않는다.
- **직접 검산할 때**　ZIP을 개별 폴더에 풀어 `START.md`의 입력·버전·명령을 확인한다. 각 ZIP의 `SHA256SUMS`는 내부 파일을 확인하는 용도다. 출처가 큰 경우 연구용 추출본과 원본 취득 경로를 담았다.
