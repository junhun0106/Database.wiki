* declare, select into를 적극 활용하고, 부득이하게 select를 하게 되었을 때는 최대한 한 번에 값을 얻어와야 한다

* SP 내부에서 단일 DML은 트랜잭션 처리를 하지 않아도 된다(무분별한 start transaction은 부하를 불러 온다)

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