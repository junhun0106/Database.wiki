https://mariadb.com/kb/en/library/row_count/

* row_count() 현재 실행한 로우 수 이다.
* (참고로 GUI 툴에서 쿼리로 하면 row_count() = 0이 계속 나오는데 이는 내부적으로 GUI에 보여주기 위해서 select 혹은 show 등을 수행하기 때문이다

* 업데이트, 삭제 시에 sp에서 결과(output)을 주어 후처리를 진행하게 되는데
* 처음에는 간단하게 A의 방법으로 검증을 진행
* 하지만 정말 가끔 불리는 sp는 상관이 없지만, 아이템과 같이 수량 변경 등이 자주 일어나는 경우 비용을 무시 할 수 없음
* 따라서, row_count()을 이용하여 같은 결과를 내지만 상대적으로 비용을 줄일 수 있음

기존
```
set o_error = -9999;
if not exists (select idx from A where idx = i_nIdx) then
  set o_error = -1
  leave sp_label;
end if;
 
start transaction;
  delete from A
  where idx = i_nIdx;
commit;

set o_error = 0;
```

변경 : 단일 DML은 트랜잭션 처리를 하지 않아도 되기 때문에 delete문 하나로 처리가 가능 하다.
```
set o_error = -9999;
delete from A
where idx = i_nIdx;

if row_count() <= 0 then
 set o_error = -1;
 leave sp_label;
end if;

set o_error = 0;
```