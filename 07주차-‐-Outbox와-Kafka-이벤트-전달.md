원본 PR: [7주차 · Volume 7 · #106](https://github.com/loopers-labs/loop-pack-be-l2-vol4-kotlin/pull/106)

> **설계 포인트:** Outbox를 복구 기준으로 삼고, 커밋 후 즉시 발행과 polling 재시도를 결합했다.

## 배경

**무엇을 만들어야 했는지**

ApplicationEvent로 주문·결제의 부가 작업과 좋아요 집계를 분리한 뒤, Kafka Producer·Consumer 파이프라인을 구축해야 했다. Transactional Outbox와 consumer 멱등 처리로 이벤트를 전달하고 조회·좋아요·판매 통계를 집계하며, Kafka 기반 선착순 쿠폰 발급에서 수량 초과와 중복 발급을 방지하고 처리 결과를 조회할 수 있게 만드는 과제였다. ([Round 7 과제](https://app.notion.com/p/Round-7-Quests-1306b884cf698380b69e81f8205c2519?pvs=23))

**구현 요약**

도메인 DB 변경과 Kafka 발행은 하나의 원자적 트랜잭션으로 묶을 수 없다. DB 커밋 후 발행 전에 장애가 나면 이벤트가 유실될 수 있고, 모든 발행을 polling에 맡기면 정상 요청에도 대기 시간이 생긴다.

이에 도메인 변경과 outbox 기록을 함께 커밋하고, 정상 경로는 즉시 발행하며 미발행 건은 polling relay로 재처리하는 구조를 선택했다.

## 성공기준

- 도메인 변경과 outbox 기록이 같은 트랜잭션에서 커밋된다.
- 정상 경로에서는 커밋 후 Kafka 발행을 즉시 시도한다.
- 발행 실패나 서버 장애 후에도 재시도할 PENDING 기록이 남는다.
- relay가 미발행 이벤트를 재시도하고, consumer가 같은 event_id를 중복 반영하지 않는다.

## 선택지와 결정

| 선택지 | 장점 | 고려할 점 |
| --- | --- | --- |
| (A) 즉시 발행 + polling relay | 정상 경로는 빠르게 전달하고 실패한 건은 outbox에서 재시도한다. | 두 발행 경로, 중복 발행 가능성, consumer 멱등 처리가 필요하다. |
| (B) polling relay가 전담 | 발행 경로가 하나여서 단순하다. | 주기가 길면 전달이 늦고, 짧으면 DB polling 부하가 커진다. |

**최종 결정: (A)**

1. 도메인 트랜잭션에서 ApplicationEvent를 발행한다.
2. BEFORE_COMMIT 리스너가 같은 트랜잭션에 outbox record를 저장한다.
3. AFTER_COMMIT 리스너가 Kafka 발행을 즉시 시도한다.
4. 성공하면 PUBLISHED로 갱신한다.
5. 장애로 남은 PENDING record는 polling relay가 재발행한다.
6. consumer는 event_handled(event_id)를 기준으로 중복 처리를 막는다.

Outbox를 유일한 발행 주체가 아니라 **발행 실패를 복구하기 위한 영속 기록**으로 사용했다. 좋아요·조회수 집계보다 빠른 처리 시작이 필요한 쿠폰 발급 요청까지 고려해 정상 경로의 지연을 줄였다.

**결정 과정에서 고민한 점**

처음에는 Outbox를 사용하면 relay가 반드시 모든 발행을 담당해야 한다고 생각했다. 하지만 신뢰성과 정상 경로 지연을 나눠 보니 즉시 발행을 추가할 수 있었다. 이 선택 이후에는 “어떻게 한 번만 보내는가”보다 “다시 받아도 결과가 중복 반영되지 않는가”가 중요해졌다.

## 트레이드오프

- 정상 경로는 빠르게 전달하고 실패한 건은 outbox에서 재시도한다. 대신 두 발행 경로, 중복 발행 가능성, consumer 멱등 처리가 필요하다.

발행 보장은 At Least Once를 전제로 한다. Kafka 전송이 성공해도 PUBLISHED 기록 전에 장애가 나면 relay가 같은 이벤트를 다시 보낼 수 있다. 따라서 중복 발행 가능성을 없앴다고 표현하지 않고, 소비 단계에서 중복 효과를 막는 구조로 설명한다.

## 한계점 및 개선점

PENDING 재시도를 운영하려면 polling interval과 batch size를 조정해야 한다. 실패 횟수에 따른 FAILED 상태, 수동 재처리와 DLT 도구, relay의 batch 모듈 분리는 후속 개선 과제다.

---

과제 범위는 Notion의 해당 Round 문서를, 구현 내용과 설계 판단은 원본 PR을 기준으로 요약했다. 검증 항목은 PR의 기록·기준이며, Wiki 작성 과정에서 테스트를 새로 실행한 결과는 아니다.

**주차별 이동**

[01주차](https://github.com/0AndWild/E-commerce-Backend/wiki/01%EC%A3%BC%EC%B0%A8-%E2%80%90-%ED%9A%8C%EC%9B%90-%EB%8F%84%EB%A9%94%EC%9D%B8%EA%B3%BC-%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8-%EC%A0%95%EC%B1%85) · [02주차](https://github.com/0AndWild/E-commerce-Backend/wiki/02%EC%A3%BC%EC%B0%A8-%E2%80%90-%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD-%EC%A4%91%EC%8B%AC-%EB%8F%84%EB%A9%94%EC%9D%B8-%EC%84%A4%EA%B3%84) · [03주차](https://github.com/0AndWild/E-commerce-Backend/wiki/03%EC%A3%BC%EC%B0%A8-%E2%80%90-%EC%83%81%ED%92%88-%EC%A1%B0%ED%9A%8C-%EB%AA%A8%EB%8D%B8%EA%B3%BC-%ED%8E%98%EC%9D%B4%EC%A7%95-%EC%A0%95%ED%99%95%EC%84%B1) · [04주차](https://github.com/0AndWild/E-commerce-Backend/wiki/04%EC%A3%BC%EC%B0%A8-%E2%80%90-%EC%BF%A0%ED%8F%B0%EA%B3%BC-%EC%9E%AC%EA%B3%A0%EC%9D%98-%EB%8F%99%EC%8B%9C%EC%84%B1-%EC%A0%9C%EC%96%B4) · [05주차](https://github.com/0AndWild/E-commerce-Backend/wiki/05%EC%A3%BC%EC%B0%A8-%E2%80%90-%EC%9D%BD%EA%B8%B0-%EB%AA%A8%EB%8D%B8%EA%B3%BC-Redis-%EC%BA%90%EC%8B%9C-%EC%B5%9C%EC%A0%81%ED%99%94) · [06주차](https://github.com/0AndWild/E-commerce-Backend/wiki/06%EC%A3%BC%EC%B0%A8-%E2%80%90-%EB%B9%84%EB%8F%99%EA%B8%B0-%EA%B2%B0%EC%A0%9C%EC%99%80-%EB%A9%B1%EB%93%B1%EC%84%B1-%EB%B0%8F-%EC%9E%A5%EC%95%A0-%EB%B3%B5%EA%B5%AC) · [07주차](https://github.com/0AndWild/E-commerce-Backend/wiki/07%EC%A3%BC%EC%B0%A8-%E2%80%90-Outbox%EC%99%80-Kafka-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EC%A0%84%EB%8B%AC) · [08주차](https://github.com/0AndWild/E-commerce-Backend/wiki/08%EC%A3%BC%EC%B0%A8-%E2%80%90-%EC%A3%BC%EB%AC%B8-%EB%8C%80%EA%B8%B0%EC%97%B4%EA%B3%BC-%EC%9E%85%EC%9E%A5-%ED%86%A0%ED%81%B0-%EC%88%98%EB%AA%85) · [09주차](https://github.com/0AndWild/E-commerce-Backend/wiki/09%EC%A3%BC%EC%B0%A8-%E2%80%90-Redis-%EA%B8%B0%EB%B0%98-%EC%8B%A4%EC%8B%9C%EA%B0%84-%EC%83%81%ED%92%88-%EB%9E%AD%ED%82%B9) · [10주차](https://github.com/0AndWild/E-commerce-Backend/wiki/10%EC%A3%BC%EC%B0%A8-%E2%80%90-%EA%B8%B0%EA%B0%84-%EB%9E%AD%ED%82%B9-%EB%B0%B0%EC%B9%98%EC%99%80-%EC%95%88%EC%A0%84%ED%95%9C-%EA%B2%B0%EA%B3%BC-%EB%B0%9C%ED%96%89)
