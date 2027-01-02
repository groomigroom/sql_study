데이터베이스 버퍼 캐시(Buffer Cache)에서 더티 버퍼(Dirty Buffer)는 메모리에서 수정됐지만 아직 디스크 데이터 파일에 반영되지 않은 블록이고, 프리 버퍼(Free Buffer)는 비어 있거나 덮어써도 되는(재사용 가능한) 블록이에요. [1] (https://m.blog.naver.com/geartec82/220503120344), [2] (https://www.gurubee.net/wiki/17924097/pages/26742698), [3] (https://jie0025.tistory.com/692)
SQL 언어 자체의 문법이라기보다 DBMS(특히 오라클 같은 아키텍처)가 디스크 I/O를 줄이기 위해 메모리 블록 상태를 나누는 개념이에요. [1] (https://m.blog.naver.com/fbfbf1/223495644153), [2] (https://vitaherb.tistory.com/6), [3] (https://jie0025.tistory.com/692)

핵심 비교


구분        더티 버퍼 (Dirty Buffer)        프리 버퍼 (Free Buffer)
상태        메모리 블록 내용이 변경됨, 디스크 미반영        미사용 상태이거나 디스크 동기화 완료
즉시 덮어쓰기        불가 (먼저 디스크에 기록해야 함)        가능 (새 블록 적재 가능)
전환 경로        수정 발생 → 체크포인트/백그라운드 기록 후 정리        시작 시점 또는 기록 완료 후 확보


동작 흐름 (참고용)

1. 초기·확보: 캐시 공간이 비어 있거나 정리가 끝난 블록은 프리 버퍼로 취급돼 새 데이터 블록을 담을 수 있어요.
2. 수정: INSERT/UPDATE/DELETE 등으로 블록이 바뀌면 더티 버퍼가 되어 기록 대기 목록(더티 리스트 등)에 잡혀요.
3. 반영과 재사용: 백그라운드 기록 프로세스(예: 오라클의 DBWn/DBWR)나 체크포인트 시점에 데이터 파일로 내려쓰고, 조건이 맞으면 다시 프리 버퍼 쪽으로 돌아가 재사용돼요. (참고로 현재 접근·사용 중인 블록은 보통 핀드 버퍼로 따로 구분해요.) [1] (https://m.blog.naver.com/geartec82/220503120344), [2] (https://www.gurubee.net/wiki/17924097/pages/26742698), [3] (https://whats-your-etl.tistory.com/31), [4] (https://aerocode.net/88), [5] (https://m.blog.naver.com/fbfbf1/223495644153), [6] (https://jie0025.tistory.com/692), [7] (https://vitaherb.tistory.com/6)
자세한 아키텍처 정리는 오라클 DB Buffer Cache 설명이나 버퍼 캐시 상태 정리 글에서 함께 볼 수 있어요. [1] (https://m.blog.naver.com/fbfbf1/223495644153), [2] (https://vitaherb.tistory.com/6)
어떤 맥락에서 보셨는지 알려주시면 설명을 더 맞춰드릴 수 있어요:
• DBMS 종류 (Oracle, MySQL/InnoDB 등)
• 학습 목적 (면접·자격증 대비, 장애/성능 튜닝 이해)
