SQL에서 옵티마이저(Optimizer)는 개발자가 작성한 SQL 쿼리를 가장 빠르고 적은 자원으로 처리할 실행 계획(Execution Plan)을 골라내는 DBMS 내부 엔진입니다. 데이터베이스 옵티마이저 개념 정리에서 실행 계획 확인 방법까지 함께 볼 수 있습니다. [1] (https://www.youtube.com/watch?v=gcsu7ni3tBc&t=50), [2] (https://blog.naver.com/spdlqjdudghl/140207445616?viewType=pc), [3] (https://claremont.tistory.com/entry/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EC%98%B5%ED%8B%B0%EB%A7%88%EC%9D%B4%EC%A0%80Optimizer-%EA%B0%9C%EB%85%90%EC%97%90-%EB%8C%80%ED%95%B4), [4] (https://codesk.tistory.com/m/662)
SQL은 "무엇을 가져올지"만 선언할 뿐, 어떻게 가져올지는 옵티마이저가 결정합니다. [1] (https://blog.naver.com/spdlqjdudghl/140207445616?viewType=pc), [2] (https://claremont.tistory.com/entry/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EC%98%B5%ED%8B%B0%EB%A7%88%EC%9D%B4%EC%A0%80Optimizer-%EA%B0%9C%EB%85%90%EC%97%90-%EB%8C%80%ED%95%B4), [3] (https://codesk.tistory.com/m/662)

하는 일

• 접근 방식 선택: 풀 테이블 스캔(Full Table Scan)을 할지, 인덱스를 탈지 결정
• 조인 순서·방식 결정: 여러 테이블을 어떤 순서로, 어떤 조인 알고리즘으로 묶을지 선택
• 쿼리 변환(Query Transformer): 같은 결과를 내는 더 단순하거나 유리한 형태로 SQL 구조를 재구성 [1] (https://wikidocs.net/496268), [2] (https://velog.io/@kwontae1313/%EC%98%B5%ED%8B%B0%EB%A7%88%EC%9D%B4%EC%A0%80), [3] (https://claremont.tistory.com/entry/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EC%98%B5%ED%8B%B0%EB%A7%88%EC%9D%B4%EC%A0%80Optimizer-%EA%B0%9C%EB%85%90%EC%97%90-%EB%8C%80%ED%95%B4), [4] (https://codesk.tistory.com/m/662)

옵티마이저의 종류

• 비용 기반 옵티마이저(CBO, Cost-Based Optimizer): 테이블 행 수, 인덱스 분포, 디스크 I/O·CPU 같은 통계 정보를 바탕으로 예상 비용이 가장 낮은 실행 계획을 고릅니다. 현재 대부분의 RDBMS가 이 방식을 씁니다. [1] (https://bysql.net/index.php?mid=w201201s&document_srl=24614), [2] (https://velog.io/@kwontae1313/%EC%98%B5%ED%8B%B0%EB%A7%88%EC%9D%B4%EC%A0%80), [3] (https://claremont.tistory.com/entry/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EC%98%B5%ED%8B%B0%EB%A7%88%EC%9D%B4%EC%A0%80Optimizer-%EA%B0%9C%EB%85%90%EC%97%90-%EB%8C%80%ED%95%B4)
• 규칙 기반 옵티마이저(RBO, Rule-Based Optimizer): 미리 정해 둔 우선순위 규칙(예: 인덱스 우선)대로 실행 계획을 세우는 과거 방식입니다. [1] (https://velog.io/@kwontae1313/%EC%98%B5%ED%8B%B0%EB%A7%88%EC%9D%B4%EC%A0%80), [2] (https://bysql.net/index.php?mid=w201201s&document_srl=24614), [3] (https://claremont.tistory.com/entry/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EC%98%B5%ED%8B%B0%EB%A7%88%EC%9D%B4%EC%A0%80Optimizer-%EA%B0%9C%EB%85%90%EC%97%90-%EB%8C%80%ED%95%B4)

실무에서 중요한 포인트

• 통계 정보가 핵심: 통계가 오래되었거나 없으면 엉뚱한 실행 계획을 고를 수 있습니다.
• 실행 계획 확인 및 유도: 쿼리 앞에 EXPLAIN을 붙여 의도대로 인덱스가 타는지 확인하고, 필요하면 힌트(Hint)나 쿼리 구조 개선으로 유도합니다. [1] (https://www.youtube.com/watch?v=3kZXwQAirD0), [2] (https://www.youtube.com/watch?v=gcsu7ni3tBc&t=50), [3] (https://velog.io/@kwontae1313/%EC%98%B5%ED%8B%B0%EB%A7%88%EC%9D%B4%EC%A0%80), [4] (https://claremont.tistory.com/entry/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4-%EC%98%B5%ED%8B%B0%EB%A7%88%EC%9D%B4%EC%A0%80Optimizer-%EA%B0%9C%EB%85%90%EC%97%90-%EB%8C%80%ED%95%B4)
자세한 최적화 단계와 RBO·CBO 비교는 옵티마이저(Optimizer) 설명 글과 코딩팩토리 옵티마이저 정리에서도 확인할 수 있습니다. [1] (https://velog.io/@kwontae1313/%EC%98%B5%ED%8B%B0%EB%A7%88%EC%9D%B4%EC%A0%80), [2] (https://coding-factory.tistory.com/743)
원하시는 DBMS(MySQL, Oracle 등)나 지금 겪는 느린 쿼리 상황을 알려주시면 EXPLAIN 해석 포인트나 튜닝 방향을 더 구체적으로 맞춰드릴 수 있어요.
