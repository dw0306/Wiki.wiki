### REGEXP
```
REGEXP_COUNT(####,'#') 특정문자가 몇개 인지
REGEXP_REPLACE(문자열,패턴,변환형태,검색시작위치,발생횟수,옵션);
```

### SQL
```
-- 2번째 부터 시작해서 나오는 값중에 2번째 값의 위치를 찾아라
SELECT INSTR('CORPORATE FLOOR','OR',2,2) AS idx FROM DUAL;

TO_TIMESTAMP(SYSTIMESTAMP,'YYYY-MM-DD HH24:MI:SS:FF')

```