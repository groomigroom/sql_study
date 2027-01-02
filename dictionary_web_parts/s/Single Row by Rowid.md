```
Single Row by Rowid (Table Access by Index Rowid / By User Rowid)는 오라클(Oracle) 
데이터베이스의 실행 계획(Execution Plan)에서 나타나는 액세스 기법으로, 데이터의 물리적 
주소값인 ROWID를 이용해 테이블에서 정확히 단 한 건(1 Row)의 데이터를 즉시 찾아가는 가장 빠른 데이터 접근 방식입니다.
```

# 핵심 원리

```
• ROWID란?: 오라클 테이블의 각 행(Row)이 저장된 물리적인 위치 주소(데이터 파일 번호, 블록 번호, 블록 내 행 번호 등)를 나타내는 고유 식별자입니다.
• 작동 방식: 테이블 전체를 처음부터 끝까지 뒤지는(Full Table Scan) 대신, 이미 확보한 ROWID 주소를 통해 디스크나 메모리 블록의 정확한 위치로 바로 점프하여 데이터 1건을 읽어옵니다.
```

# 주로 발생하는 상황

```
• 조건절(WHERE)에 ROWID를 직접 명시한 경우:sql
SELECT * FROM 사원 WHERE ROWID = 'AAAR9dAAEAAAACXAAA';
코드를 사용할 때는 주의가 필요합니다.
• 인덱스(Unique Index / Primary Key)를 통해 1건만 조회하는 경우:
	1. UNIQUE 인덱스나 기본 키(PK) 조건(WHERE 사원번호 = 100)으로
	인덱스를 탐색하여 해당 데이터의 ROWID를 먼저 얻습니다 (INDEX UNIQUE SCAN).
	2. 얻어낸 ROWID를 가지고 실제 테이블 블록으로 이동해 나머지 컬럼 데이터를
	1건 읽어옵니다 (TABLE ACCESS BY INDEX ROWID).
```

# 성능적 특징

```
• 최고의 조회 속도: I/O(입출력) 발생량이 최소화되므로, 단건 조회 시
오라클에서 낼 수 있는 가장 빠른 액세스 경로입니다.
• 주의할 점: ROWID는 데이터베이스 내부에서 행의 물리적 위치가 바뀌면(예: 테이블 재구성, 파티션 이동 등)
변경될 수 있으므로, 애플리케이션 코드에 ROWID 문자열을 하드코딩해서 영구적으로 사용하는 것은 피해야 합니다.
```
