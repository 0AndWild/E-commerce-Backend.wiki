원본 PR: [9주차 · Volume 9 · #137](https://github.com/loopers-labs/loop-pack-be-l2-vol4-kotlin/pull/137)

> **설계 포인트:** 일별 랭킹의 빠른 반영을 우선하고, 장기 보관·복구의 한계는 날짜별 key와 명시적인 확장 과제로 관리했다.

## 배경

**무엇을 만들어야 했는지**

Kafka에서 소비하는 조회·좋아요·주문 이벤트를 Redis ZSET에 가중 점수로 누적해 실시간 일간 상품 랭킹을 만들어야 했다. 날짜별 key와 TTL을 설계하고, 상품 정보가 포함된 랭킹 페이지 API와 상품 상세 순위를 제공하며, 이벤트 발생부터 점수 반영·조회까지 검증해야 했다. 가중치 조절·시간별 랭킹·carry-over를 통한 콜드 스타트 완화는 추가 확장 과제였다. ([Round 9 과제](https://app.notion.com/p/Round-9-Quests-ab56b884cf6983b6adf2015d67499c1e?pvs=23))

**구현 요약**

상품 조회·좋아요·결제 성공 이벤트를 Kafka로 받아 일별 랭킹에 반영한다. 랭킹 API는 상품 ID뿐 아니라 상품명·브랜드명·가격·rank·score를 제공하고, 상품 상세에도 현재 순위를 포함한다. 랭킹 밖 상품의 rank는 null이다.

구현에서는 Kafka consumer가 Redis ZSET 점수를 갱신하도록 하고, 날짜별 TTL과 상위 100개 점수의 10% carry-over로 보관 범위와 다음 날 시작 정책을 정했다.

## 성공기준

- Kafka 행동 이벤트가 날짜별 Redis 랭킹 score에 반영되고 중복 이벤트를 방지한다.
- 조회·좋아요·판매 가중치를 적용한다.
- 랭킹 API가 상품 정보·rank·score를 제공하고, 상세는 순위가 없으면 null을 반환한다.
- 매일 23:50 상위 100개 score의 10%를 다음 날로 carry-over한다.
- 날짜별 key·TTL, carry-over, 가중치 변경을 검증한다.

## 선택지와 결정

| 선택지 | 장점 | 고려할 점 |
| --- | --- | --- |
| (A) Kafka 이벤트를 Redis ZSET에 실시간 반영 | 사용자 행동이 빠르게 반영되고 순위 조회가 단순하다. | Redis 유실·TTL 만료 이후 과거 랭킹 복구가 어렵다. |
| (B) RDB metric 저장 후 배치 집계·Redis 적재 | 재계산과 기간별 확장, Redis 복구에 유리하다. | 배치 지연과 저장·집계·복구 구조의 복잡성이 추가된다. |

**최종 결정: (A)**

commerce-streamer가 사용자 행동 이벤트를 소비해 Redis Sorted Set의 score를 갱신하도록 했다. 같은 자료구조로 점수 반영, Top N, 특정 상품의 순위를 다루어 API의 조회 경로를 단순하게 했다.

조회·좋아요·판매의 단위가 다르므로 각기 다른 가중치를 사용했다. 판매는 가격과 수량을 반영하되, 고가 또는 인기 상품의 점수가 과도하게 커지는 것을 완화하기 위해 로그를 적용했다.

날짜별 key와 TTL로 보관 범위를 제한하고, 매일 23:50에 상위 100개 상품 최종 score의 10%를 다음 날로 carry-over하도록 했다. 중복 이벤트 처리는 eventHandled를 기준으로 방지하는 것을 설계 기준으로 삼았다.

**결정 과정에서 고민한 점**

Redis를 랭킹의 유일한 SOT로 둘 수 있는지가 핵심 고민이었다. 기간별 랭킹과 복구를 고려하면 RDB에 원천 metric을 남기는 편이 안전하지만, 당시 목표는 빠르게 갱신되는 일별 인기 상품 랭킹이었다. 실시간성과 조회 단순성을 먼저 택하고 RDB 저장은 요구가 커질 때 도입하기로 했다.

판매 지표도 수량만 쓰면 가격 차이가 사라지고, 금액을 그대로 쓰면 특정 상품이 과도하게 지배할 수 있어 점수 증가 폭을 완화하는 정책을 선택했다.

## 트레이드오프

- 사용자 행동이 빠르게 반영되고 순위 조회가 단순하다. 대신 Redis 유실·TTL 만료 이후 과거 랭킹 복구가 어렵다.

장기 데이터를 모두 유지하지 않아 메모리 부담을 제한하지만, 과거 조회도 제한된다. 상위 100개만 carry-over하므로 100위 밖 상품의 전날 점수는 이어지지 않는다. 가중치 변경 후 기존 최종 score를 바꾸려면 metric ZSET을 기준으로 재계산해야 한다.

## 한계점 및 개선점

Redis 유실·TTL 만료 후 과거 랭킹 복구와 기간별 조회에 한계가 있다. 원천 metric의 RDB 저장과 기간별 Batch가 후속 확장 방향이며 10주차에서 구체화된다.

carry-over 대상 수·비율은 상품 수와 랭킹 변동성을 보며 조정한다. Redis MEMORY USAGE, projection lag, consumer 처리량, DLT, Redis update latency 측정도 필요하다.

---

과제 범위는 Notion의 해당 Round 문서를, 구현 내용과 설계 판단은 원본 PR을 기준으로 요약했다. 검증 항목은 PR의 기록·기준이며, Wiki 작성 과정에서 테스트를 새로 실행한 결과는 아니다.

**주차별 이동**

[01주차](https://github.com/0AndWild/E-commerce-Backend/wiki/01%EC%A3%BC%EC%B0%A8-%E2%80%90-%ED%9A%8C%EC%9B%90-%EB%8F%84%EB%A9%94%EC%9D%B8%EA%B3%BC-%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8-%EC%A0%95%EC%B1%85) · [02주차](https://github.com/0AndWild/E-commerce-Backend/wiki/02%EC%A3%BC%EC%B0%A8-%E2%80%90-%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD-%EC%A4%91%EC%8B%AC-%EB%8F%84%EB%A9%94%EC%9D%B8-%EC%84%A4%EA%B3%84) · [03주차](https://github.com/0AndWild/E-commerce-Backend/wiki/03%EC%A3%BC%EC%B0%A8-%E2%80%90-%EC%83%81%ED%92%88-%EC%A1%B0%ED%9A%8C-%EB%AA%A8%EB%8D%B8%EA%B3%BC-%ED%8E%98%EC%9D%B4%EC%A7%95-%EC%A0%95%ED%99%95%EC%84%B1) · [04주차](https://github.com/0AndWild/E-commerce-Backend/wiki/04%EC%A3%BC%EC%B0%A8-%E2%80%90-%EC%BF%A0%ED%8F%B0%EA%B3%BC-%EC%9E%AC%EA%B3%A0%EC%9D%98-%EB%8F%99%EC%8B%9C%EC%84%B1-%EC%A0%9C%EC%96%B4) · [05주차](https://github.com/0AndWild/E-commerce-Backend/wiki/05%EC%A3%BC%EC%B0%A8-%E2%80%90-%EC%9D%BD%EA%B8%B0-%EB%AA%A8%EB%8D%B8%EA%B3%BC-Redis-%EC%BA%90%EC%8B%9C-%EC%B5%9C%EC%A0%81%ED%99%94) · [06주차](https://github.com/0AndWild/E-commerce-Backend/wiki/06%EC%A3%BC%EC%B0%A8-%E2%80%90-%EB%B9%84%EB%8F%99%EA%B8%B0-%EA%B2%B0%EC%A0%9C%EC%99%80-%EB%A9%B1%EB%93%B1%EC%84%B1-%EB%B0%8F-%EC%9E%A5%EC%95%A0-%EB%B3%B5%EA%B5%AC) · [07주차](https://github.com/0AndWild/E-commerce-Backend/wiki/07%EC%A3%BC%EC%B0%A8-%E2%80%90-Outbox%EC%99%80-Kafka-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EC%A0%84%EB%8B%AC) · [08주차](https://github.com/0AndWild/E-commerce-Backend/wiki/08%EC%A3%BC%EC%B0%A8-%E2%80%90-%EC%A3%BC%EB%AC%B8-%EB%8C%80%EA%B8%B0%EC%97%B4%EA%B3%BC-%EC%9E%85%EC%9E%A5-%ED%86%A0%ED%81%B0-%EC%88%98%EB%AA%85) · [09주차](https://github.com/0AndWild/E-commerce-Backend/wiki/09%EC%A3%BC%EC%B0%A8-%E2%80%90-Redis-%EA%B8%B0%EB%B0%98-%EC%8B%A4%EC%8B%9C%EA%B0%84-%EC%83%81%ED%92%88-%EB%9E%AD%ED%82%B9) · [10주차](https://github.com/0AndWild/E-commerce-Backend/wiki/10%EC%A3%BC%EC%B0%A8-%E2%80%90-%EA%B8%B0%EA%B0%84-%EB%9E%AD%ED%82%B9-%EB%B0%B0%EC%B9%98%EC%99%80-%EC%95%88%EC%A0%84%ED%95%9C-%EA%B2%B0%EA%B3%BC-%EB%B0%9C%ED%96%89)
