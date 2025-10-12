- 무한 스크롤 방식을 선택한 이유 그 중 Cursor 방식을 선택한 이유
    - 보통의 페이지네이션 Page는 전체 페이지의 개수를 구하기 위해 count(*) 쿼리를 추가 실행하기에 장점은 전체 개수를 계산하여 출력해주지만 단점으로 count(*) 쿼리를 날리기 때문에 성능이 좋지 못하다.
    - 고로, 무한스크롤(Slice + Offset 방식) 으로 개선하였다. 이것과 Page와 다른 점은 count(*) 쿼리를 추가로 날리지 않기에 Page보다 성능이 좋다는 점이다. 하지만 여전히 Offset을 사용하기에 데이터가 많다면 성능이 감소하는 문제가 있다. (데이터베이스는 `OFFSET`에 지정된 수만큼의 데이터를 건너뛰기 위해, 그 데이터를 전부 읽어서 버리는 작업을 하기 때문) 즉, 불필요한 데이터 스캔을 한다… 그리고 사용자가 조회 도중 데이터가 수정된다면 그에 따른 데이터 누락과 중복 데이터가 생길 수 있다..
    - 그래서 그것을 한 층 더 개선한 방식인 무한스크롤(Slice + Cursor 방식) 으로 코드를 리펙토링 하였다. 이 방식은 마지막 데이터의 아이디값이나 그 이외의 값을 입력 받아 `OFFSET` 을 사용하지 않고 id < lastId; 같은 조건으로 다음 데이터를 조회하기에 중복 데이터를 방지한다. 즉, 마지막 데이터를 기준으로 그 이후의 데이터를 조회하는 것이기 때문에 이어서 조회하는 개념이다.
    - 결론 : 성능 최적화함과 동시에 데이터의 무결성을 보장하기 위해 무한스크롤(Cursor) 방식으로 코드를 작성하였다.
- 트러블 슈팅 (무한 스크롤 Cursor 적용 후)
    - Cursor 방식으로 작성하였지만 lastId의 값을 받아 정렬을 하지만 더 나아가 수정시간 기준으로 내림차순을 추가적으로 넣고 싶었다. 그래서 lastModifiedAt을 프론트에서 전달 받아 동작할 수 있도록 개선하였고 수정시각을 1순위로 내림차순하여 조회하지만 만약 같은 수정시각을 가진 데이터가 있다면 2순위로 id 값을 활용하여 id 기준으로 내림차순을 하도록 추가적으로 설정하여 데이터의 무결성 보장 → 정렬 우선순위 및 안정성 확보 하였다.
    - 개선 전과 후 비교
        
        ```java
        // Cursor 방식으로 구현 - 개선 전
            @Override
            public Slice<Review> findByUserId(Long userId, Long lastReviewId, int size) {
                List<Review> reviews = jpaQueryFactory
                        .selectFrom(review)
                        .join(review.user, user).fetchJoin()
                        .where(
                                review.user.id.eq(userId),
                                review.deleted.eq(false),
                                lastReviewId != null ? review.id.lt(lastReviewId) : null // 커서 조건문
                        )
                        .orderBy(review.modifiedAt.desc(), review.id.desc()) // 수정시각 기준으로 정렬 만약 수정시각이 같다면 아이디 순으로 내림차순
                        .limit(size + 1)
                        .fetch();
        
                boolean hasNext = reviews.size() > size; // 현재 true
        
                if (hasNext) {
                    reviews.remove(size); // 동작한다!
                }
        
                return new SliceImpl<>(reviews, PageRequest.of(0, size), hasNext);
            }
        ```
        
        ```java
          // Cursor 방식으로 구현 - 개선 후
            @Override
            public Slice<Review> findByUserId(Long userId, Long lastReviewId, LocalDateTime lastModifiedAt, int size) {
                List<Review> reviews = jpaQueryFactory
                        .selectFrom(review)
                        .join(review.user, user).fetchJoin() // review와 user를 Fetch Join을 하여 N+1 방지
                        .where(
                                review.user.id.eq(userId), // 1. 로그인한 사용자가 작성한 리뷰로 제한
                                review.deleted.eq(false), // 2. Soft Delete된 리뷰는 제외
                                (lastReviewId != null && lastModifiedAt != null) ? // 커서 조건
                                        new BooleanBuilder()
                                                .and(review.modifiedAt.lt(lastModifiedAt)) // 1순위: 이전 커서의 modifiedAt 보다 더 오래된 데이터 -> lt() 는 '<' 이것과 같다. 즉, review.modifiedAt < lastModifiedAt;
                                                .or(review.modifiedAt.eq(lastModifiedAt)).and(review.id.lt(lastReviewId)) // 2순위: modifiedAt이 같으면 id가 작은 데이터
                                        : null
                        )
                        .orderBy(review.modifiedAt.desc(), review.id.desc()) // 수정시각 기준으로 정렬 만약 수정시각이 같다면 아이디 순으로 내림차순
                        .limit(size + 1) // 요청된 size 보다 하나 더 가져와서 다음 페이지가 있는 지 없는 지 판단할 때 사용
                        .fetch();
        
                boolean hasNext = reviews.size() > size; // (size + 1)번째 데이터가 있다면 true
        
                if (hasNext) {
                    reviews.remove(size); // (size + 1)번째 데이터는 확인용 그러므로 제거
                }
        
                return new SliceImpl<>(reviews, PageRequest.of(0, size), hasNext);
            }
        
        ```
        
- 벌크 업데이트 쿼리를 사용한 이유
    - 전제는 softDelete 방식을 사용하여 물리적 삭제가 아닌 데이터의 상태를 변환하는 것으로 구현
    - 해당 테이블의 데이터를 삭제할 때 연관된 데이터를 함께 삭제하는 방법에 대해 고민을 하였고 처음 생각한 방법은 for문 즉, 반복문을 사용하여 가져온 데이터들을 하나 하나 상태를 바꾸는 방법으로 구현하였고 이렇게 구현하니 반복문이 돌 때마다 쿼리가 발생 → N+1 문제 발생
    - 그래서 다음으로 생각한 것이 벌크 업데이트 쿼리를 적용하는 것이다.
    - **`SET r.deleted = true`** 이렇게 적용함으로써 대상이 되는 모든 리뷰의 deleted 필드의 값을 true로 상태 변환 하는 것이다.
    - 즉, 연관된 데이터들의 상태를 단 하나의 쿼리로 일괄 변경하는 쿼리다. → N+1 문제 해결
    - 결론 : N+1 문제가 발생하던 softDelete의 문제를 해결하기 위해 벌크 업데이트 쿼리를 적용하였다.