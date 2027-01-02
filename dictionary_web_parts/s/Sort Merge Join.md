SQL에서 Sort Merge Join(소트 머지 조인)은 두 테이블을 조인 키 기준으로 각각 정렬(Sort)한 뒤, 정렬된 결과를 위에서부터 함께 내려가며 병합(Merge)하는 조인 방식입니다. 자세한 원리와 특징은 SQL Sort Merge Join(소트머지 조인)에서 확인할 수 있습니다. [1] (https://wikidocs.net/496263), [2] (https://bommbom.tistory.com/entry/SQL-Sort-Merge-Join%EC%86%8C%ED%8A%B8%EB%A8%B8%EC%A7%80-%EC%A1%B0%EC%9D%B8)

동작 방식

1. 소트(Sort) 단계: 각 테이블에서 조인 대상 데이터를 읽고 조인 컬럼 기준으로 정렬합니다(보통 메모리 영역을 활용하며, 커지면 디스크 임시 영역을 씁니다).
2. 머지(Merge) 단계: 정렬된 두 집합의 위치를 전진시키며 조건에 맞는 행을 결합합니다. 한쪽에서 조건을 넘는 값이 나오면 그 구간은 멈추고 다음 위치부터 이어가므로, Nested Loop Join처럼 매번 처음부터 다시 찾지 않습니다. [1] (https://zhfvkq.tistory.com/123), [2] (https://modumunje.com/learn/sql/sqlp/theories/lesson-29e8), [3] (https://wikidocs.net/496263), [4] (https://bommbom.tistory.com/entry/SQL-Sort-Merge-Join%EC%86%8C%ED%8A%B8%EB%A8%B8%EC%A7%80-%EC%A1%B0%EC%9D%B8)

주요 특징

• 독립적 읽기: 양쪽 테이블을 각자의 필터 조건으로 먼저 읽고 정렬한 뒤 합치므로, 각 테이블의 조건으로 범위를 줄이는 것이 중요합니다.
• 인덱스 의존도가 낮음: 조인 컬럼에 인덱스가 없어도 정렬된 구조를 즉석에서 만들어 조인할 수 있습니다.
• 스캔 중심: 랜덤 액세스 반복보다 순차 스캔 위주로 동작합니다.
• 부분범위처리 제약: 양쪽 정렬이 끝나야 병합을 시작하는 경우가 많아 첫 화면 응답이 늦어질 수 있습니다(단, Outer 쪽이 이미 정렬된 순서로 읽히면 정렬을 생략할 수 있는 여지가 있습니다). [1] (https://wikidocs.net/496263), [2] (https://velog.io/@eunhye_/SQL-%EC%A1%B0%EC%9D%B8Join-%EC%88%98%ED%96%89-%EC%9B%90%EB%A6%AC), [3] (https://bommbom.tistory.com/entry/SQL-Sort-Merge-Join%EC%86%8C%ED%8A%B8%EB%A8%B8%EC%A7%80-%EC%A1%B0%EC%9D%B8), [4] (https://coding-factory.tistory.com/757)

언제 유리한가

• 조인 조건이 =(등치)가 아닌 비등치·범위 조건(BETWEEN, <, <=, >, >=)일 때 (Hash Join은 주로 등치 조인 중심)
• 조인 컬럼에 인덱스가 없거나, 대량 데이터라 Nested Loop Join의 랜덤 액세스 비용이 클 때
• 이미 필요한 정렬 순서가 확보된 집합을 합칠 때 [1] (https://wikidocs.net/496263), [2] (https://velog.io/@eunhye_/SQL-%EC%A1%B0%EC%9D%B8Join-%EC%88%98%ED%96%89-%EC%9B%90%EB%A6%AC), [3] (https://zhfvkq.tistory.com/123), [4] (https://modumunje.com/learn/sql/sqlp/theories/lesson-29e8), [5] (https://coding-factory.tistory.com/757)
실행 계획에서는 보통 MERGE JOIN과 함께 양쪽 SORT (JOIN) 형태로 나타나며, 힌트(예: Oracle 계열의 USE_MERGE)로 유도하기도 합니다. [1] (https://wikidocs.net/496263), [2] (https://blog.naver.com/salinokl/221013502799)
원하시는 방향에 맞춰 더 좁혀 볼 수 있어요:
Nested Loop Join / Hash Join과의 차이 및 선택 기준 비교실행 계획·힌트 예시 (Oracle 기준 USE_MERGE 등)SQLD·SQLP 시험 포인트 위주 요약
