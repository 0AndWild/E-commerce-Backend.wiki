원본 PR: [5주차 · Volume 5 · #78](https://github.com/loopers-labs/loop-pack-be-l2-vol4-kotlin/pull/78)

> **설계 포인트:** 좋아요순 조회에 맞춰 read model과 인덱스를 바꾸고, 캐시 실패가 조회 실패로 번지지 않게 했다.

## 배경

**무엇을 만들어야 했는지**

상품 목록의 브랜드 필터·좋아요순 정렬에서 발생하는 조회 병목을 개선해야 했다. 상품 10만 건 이상을 준비해 EXPLAIN과 전후 성능을 비교하고, 비정규화 또는 Materialized View로 좋아요 정렬 구조를 개선하며, 목록·상세 API에 캐시 키·TTL 또는 무효화 전략을 고려한 Redis 캐시를 적용하는 과제였다. ([Round 5 과제](https://app.notion.com/p/Round-5-Quests-3f66b884cf69830793708134e983e374?pvs=23))

**구현 요약**

상품 목록은 브랜드 필터, 정렬, 페이지네이션을 지원한다. 좋아요순 정렬에서 product 중심 join만으로 product_stat 인덱스를 활용하기 어렵다는 문제를 다루고, 반복되는 목록·상세 조회에 Redis 캐시를 적용했다.

## 성공기준

- 좋아요순 조회가 product_stat 기반 read model을 사용한다.
- 전체·브랜드별 좋아요순 조회에 맞는 복합 인덱스를 제공한다.
- 상품 목록·상세에 Redis 캐시를 적용한다.
- 캐시 오류 시 DB fallback이 동작하고, 캐시 저장·갱신 실패가 조회 실패로 이어지지 않는다.

## 선택지와 결정

| 선택지 | 장점 | 고려할 점 |
| --- | --- | --- |
| (A) product_stat 선행 read model | 좋아요 정렬과 브랜드 필터에 맞춘 조회 경로·인덱스를 구성한다. | brand_id를 중복 보관하므로 상품 브랜드 변경 정책이 생기면 동기화가 필요하다. |
| (B) product 중심 쿼리와 join 유지 | 기존 모델을 유지할 수 있다. | 좋아요순 인덱스 활용 문제를 별도로 해결해야 한다. |

**최종 결정: (A)**

product_stat에 brand_id를 추가해 좋아요 카운트 저장소를 목록 정렬용 read model로 확장했다. 좋아요순 조회를 product_stat에서 시작하도록 분리하고, 조회 조건에 따라 두 복합 인덱스를 구성했다.

- 전체 좋아요순: (like_count, product_id)
- 브랜드별 좋아요순: (brand_id, like_count, product_id)

brandId가 선택 조건이므로 하나의 brand_id 인덱스만으로 ORDER BY like_count DESC, product_id DESC LIMIT을 최적화하기 어렵다고 판단했다.

캐시 정책은 ProductCacheService에 위임하고 facade는 조회 흐름을 조립하게 했다. TTL 자동 만료 대신 저장된 값을 우선 반환한 뒤 비동기로 최신 데이터를 재적재하는 read-driven async refresh를 선택했다. 캐시 조회 오류는 DB로 fallback하고, 저장·갱신 실패도 DB 조회 결과 반환을 방해하지 않게 했다.

**결정 과정에서 고민한 점**

도메인 모델을 깔끔하게 유지하는 것과 실제 조회 조건에 맞춰 데이터를 중복 보관하는 것 사이에서 고민했다. 캐시 로직이 facade에 쌓이면 조회 흐름을 읽기 어려워지는 점도 서비스 분리의 이유였다. 캐시는 조회 성공을 돕는 수단이므로 캐시 저장 자체를 요청 성공의 필수 조건으로 삼지 않았다.

## 트레이드오프

- product_stat 선행 조회로 좋아요 정렬과 브랜드 필터에 맞는 인덱스를 구성하지만, brand_id 중복 보관과 변경 시 동기화 책임이 생긴다.
- TTL 없이 저장된 값을 먼저 반환하고 비동기로 갱신해 응답과 갱신을 분리하지만, 첫 응답이 오래된 값일 수 있다. TTL이 신선도를 제한해 주지 않는다.
- 캐시 오류 시 조회를 계속할 수 있도록 DB fallback을 두었으며, 캐시 저장·갱신 자체를 요청 성공의 필수 조건으로 삼지 않았다.

## 한계점 및 개선점

상품 브랜드 변경 정책이 생기면 product_stat.brand_id 동기화를 관리해야 한다. TTL이 없으므로 오래된 첫 응답을 허용한다는 점도 명확해야 한다.

원본 PR 본문에는 정량 성능 수치가 없어 지연 감소율·처리량 증가를 확정된 성과로 단정하지 않는다. 3주차의 조회 정확성 중심 설계를 좋아요순 접근 패턴에 맞게 특화한 단계다.

---

과제 범위는 Notion의 해당 Round 문서를, 구현 내용과 설계 판단은 원본 PR을 기준으로 요약했다. 검증 항목은 PR의 기록·기준이며, Wiki 작성 과정에서 테스트를 새로 실행한 결과는 아니다.

**주차별 이동**

[01주차](https://github.com/0AndWild/E-commerce-Backend/wiki/01%EC%A3%BC%EC%B0%A8-%E2%80%90-%ED%9A%8C%EC%9B%90-%EB%8F%84%EB%A9%94%EC%9D%B8%EA%B3%BC-%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8-%EC%A0%95%EC%B1%85) · [02주차](https://github.com/0AndWild/E-commerce-Backend/wiki/02%EC%A3%BC%EC%B0%A8-%E2%80%90-%EC%9A%94%EA%B5%AC%EC%82%AC%ED%95%AD-%EC%A4%91%EC%8B%AC-%EB%8F%84%EB%A9%94%EC%9D%B8-%EC%84%A4%EA%B3%84) · [03주차](https://github.com/0AndWild/E-commerce-Backend/wiki/03%EC%A3%BC%EC%B0%A8-%E2%80%90-%EC%83%81%ED%92%88-%EC%A1%B0%ED%9A%8C-%EB%AA%A8%EB%8D%B8%EA%B3%BC-%ED%8E%98%EC%9D%B4%EC%A7%95-%EC%A0%95%ED%99%95%EC%84%B1) · [04주차](https://github.com/0AndWild/E-commerce-Backend/wiki/04%EC%A3%BC%EC%B0%A8-%E2%80%90-%EC%BF%A0%ED%8F%B0%EA%B3%BC-%EC%9E%AC%EA%B3%A0%EC%9D%98-%EB%8F%99%EC%8B%9C%EC%84%B1-%EC%A0%9C%EC%96%B4) · [05주차](https://github.com/0AndWild/E-commerce-Backend/wiki/05%EC%A3%BC%EC%B0%A8-%E2%80%90-%EC%9D%BD%EA%B8%B0-%EB%AA%A8%EB%8D%B8%EA%B3%BC-Redis-%EC%BA%90%EC%8B%9C-%EC%B5%9C%EC%A0%81%ED%99%94) · [06주차](https://github.com/0AndWild/E-commerce-Backend/wiki/06%EC%A3%BC%EC%B0%A8-%E2%80%90-%EB%B9%84%EB%8F%99%EA%B8%B0-%EA%B2%B0%EC%A0%9C%EC%99%80-%EB%A9%B1%EB%93%B1%EC%84%B1-%EB%B0%8F-%EC%9E%A5%EC%95%A0-%EB%B3%B5%EA%B5%AC) · [07주차](https://github.com/0AndWild/E-commerce-Backend/wiki/07%EC%A3%BC%EC%B0%A8-%E2%80%90-Outbox%EC%99%80-Kafka-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EC%A0%84%EB%8B%AC) · [08주차](https://github.com/0AndWild/E-commerce-Backend/wiki/08%EC%A3%BC%EC%B0%A8-%E2%80%90-%EC%A3%BC%EB%AC%B8-%EB%8C%80%EA%B8%B0%EC%97%B4%EA%B3%BC-%EC%9E%85%EC%9E%A5-%ED%86%A0%ED%81%B0-%EC%88%98%EB%AA%85) · [09주차](https://github.com/0AndWild/E-commerce-Backend/wiki/09%EC%A3%BC%EC%B0%A8-%E2%80%90-Redis-%EA%B8%B0%EB%B0%98-%EC%8B%A4%EC%8B%9C%EA%B0%84-%EC%83%81%ED%92%88-%EB%9E%AD%ED%82%B9) · [10주차](https://github.com/0AndWild/E-commerce-Backend/wiki/10%EC%A3%BC%EC%B0%A8-%E2%80%90-%EA%B8%B0%EA%B0%84-%EB%9E%AD%ED%82%B9-%EB%B0%B0%EC%B9%98%EC%99%80-%EC%95%88%EC%A0%84%ED%95%9C-%EA%B2%B0%EA%B3%BC-%EB%B0%9C%ED%96%89)
