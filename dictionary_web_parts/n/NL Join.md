SQL에서 NL Join(Nested Loop Join, 중첩 루프 조인)은 프로그래밍의 이중 반복문(for문 안에 for문)처럼 선행 테이블에서 행을 하나씩 꺼내 후행 테이블과 맞물려 찾아가는 조인 실행 방식이에요. [1] (https://wikidocs.net/496262), [2] (https://m.blog.naver.com/dnjswls23/222272796166)

동작 방식

1. 외부(선행·Driving) 테이블에서 조건에 맞는 행을 먼저 읽습니다.
2. 그 행의 조인 키 값을 가지고 내부(후행·Driven) 테이블에서 일치하는 행을 찾습니다.
3. 선행 테이블의 대상 행마다 1~2번을 반복합니다. [1] (https://wikidocs.net/496262), [2] (https://m.blog.naver.com/dnjswls23/222272796166)
text
for (외부 테이블의 각 행) {
    for (내부 테이블에서 조인 키가 일치하는 행) {
        결과 조합 생성
    }
}
코드를 사용할 때는 주의가 필요합니다.
 [1] (https://wikidocs.net/496262)

핵심 특징

• 인덱스 의존도가 높음: 내부 테이블의 조인 컬럼에 인덱스가 없으면 행마다 풀 스캔이 일어나 성능이 급격히 떨어집니다.
• 선행 테이블 선택이 중요: 외부 테이블에서 걸러지는 행이 적을수록 반복 횟수와 랜덤 I/O가 줄어듭니다.
• 부분 범위 처리에 유리: 한 건씩 결과를 만들어 내므로 소량 조회나 첫 응답 속도가 중요한 OLTP 환경에 잘 맞고, = 조건 외에 범위·부등호 조인에도 쓸 수 있습니다.
• 대량 데이터에는 불리할 수 있음: 랜덤 액세스 위주라 큰 집합끼리 합칠 때는 Hash Join이나 Sort Merge Join 쪽이 유리한 경우가 많습니다. [1] (https://wikidocs.net/496262), [2] (https://velog.io/@eunhye_/SQL-%EC%A1%B0%EC%9D%B8Join-%EC%88%98%ED%96%89-%EC%9B%90%EB%A6%AC), [3] (https://m.blog.naver.com/dnjswls23/222272796166), [4] (https://zhfvkq.tistory.com/m/122)

힌트 예시 (Oracle 계열 기준)

sql
SELECT /*+ LEADING(C) USE_NL(O) */ C.고객명, O.주문일자
FROM 고객 C
JOIN 주문 O ON O.고객번호 = C.고객번호
WHERE C.고객등급 = 'VIP';
코드를 사용할 때는 주의가 필요합니다.
 [1] (https://wikidocs.net/496262)
자세한 원리는 SQL 조인(Join) 기법의 종류, 수행 원리나 SQL 조인 수행 원리에서 단계별 흐름을 더 살펴볼 수 있어요. [1] (https://velog.io/@eunhye_/SQL-%EC%A1%B0%EC%9D%B8Join-%EC%88%98%ED%96%89-%EC%9B%90%EB%A6%AC), [2] (https://m.blog.naver.com/dnjswls23/222272796166)
원하시는 방향에 맞춰 더 좁혀드릴게요:
• 실행계획 해석 (특정 DBMS의 NESTED LOOPS 출력 읽는 법)
• 인덱스·힌트 튜닝 (현재 쿼리나 테이블 구조 기준)
• Hash / Sort Merge Join 비교 (언제 갈아타야 하는지)
