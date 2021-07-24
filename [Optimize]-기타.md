* declare, select into 활용

* sp 내에서 단일 query인 경우 start transacion을 할 필요 없다

* A 테이블과 B 테이블이 1:N 관계 인 경우 {a,b,c,..}와 같이 string을 활용하는 것도 방법

```
A 테이블("accountIdx", "tableIdx")
B 테이블("tableIdx", "tableSubId1", "완료 여부")
B 테이블("tableIdx", "tableSubId2", "완료 여부")
B 테이블("tableIdx", "tableSubId3", "완료 여부")
B 테이블("tableIdx", "tableSubId4", "완료 여부")

->

서버에서 읽을 때, string parser을 이용하여 사용 한다
DB에 inster 할 때는 concat을 이용한다
A 테이블("accountIdx", "tableIdx", "tableSubId1,tableSubId2, tableSubId3")
```

* 