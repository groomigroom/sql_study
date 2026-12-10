MySQL에서 SYSDATE()는 함수가 호출(실행)되는 시점의 현재 날짜와 시간을 반환하는 함수예요. [1] (https://victorydntmd.tistory.com/143), [2] (https://kimjh0727.tistory.com/entry/MySQL%EC%9D%98-NOW%EC%99%80-SYSDATE-%EC%B0%A8%EC%9D%B4%EC%A0%90-%EC%99%84%EB%B2%BD-%EC%A0%95%EB%A6%AC)

기본 사용법

sql
SELECT SYSDATE();
-- 예: 2026-12-10 15:21:00 (문자열) 또는 SYSDATE() + 0 으로 숫자(YYYYMMDDHHMMSS) 형태 반환
코드를 사용할 때는 주의가 필요합니다.
• 괄호 ()를 꼭 붙여야 하며, 소수점 자릿수(SYSDATE(6))를 지정해 마이크로초까지 가져올 수도 있어요.

자주 쓰는 활용 예시

• INSERT / UPDATE에서 현재 시각 넣기sql
INSERT INTO logs (message, created_at)
VALUES ('작업 시작', SYSDATE());

UPDATE users
SET updated_at = SYSDATE()
WHERE id = 1;
코드를 사용할 때는 주의가 필요합니다.
• 날짜 포맷 변환 (DATE_FORMAT)sql
SELECT DATE_FORMAT(SYSDATE(), '%Y-%m-%d %H:%i:%s');
코드를 사용할 때는 주의가 필요합니다.

### `NOW()`와의 차이점
* **`SYSDATE()`**: 함수가 **실행되는 순간**마다 시각을 새로 구해요 [0.6.4, 0.6.6]. 긴 쿼리나 `SLEEP()` 중간에 다시 호출하면 바뀐 시각이 나옵니다 [0.6.6, 0.6.7, 0.6.9].
* **`NOW()`**: **쿼리가 시작된 시점**의 시각으로 고정돼요 [0.6.6, 0.6.7]. 한 쿼리 안에서 여러 번 써도 같은 시각이 나옵니다 [0.6.3, 0.6.9].

참고로 테이블 컬럼의 기본값(`DEFAULT`)으로 현재 시각을 넣을 때는 보통 `CURRENT_TIMESTAMP`나 `NOW()`를 쓰는 편이에요.

<FollowUp>
원하시는 **사용 목적**이나 **작성 중인 쿼리 상황**을 알려주시면, 그에 맞춰 **예시 쿼리**나 **함수 선택 기준**을 더 자세히 정리해 드릴게요.
</FollowUp>
