https://mariadb.com/kb/en/library/row_count/
row_count()  현재 실행한 로우 수 이다.
(참고로 GUI 툴에서 쿼리로 하면 row_count() = 0이 계속 나오는데 이는 내부적으로 GUI에 보여주기 위해서 select 혹은 show 등을 수행하기 때문이다
같은 쿼리를 sp로 만들어서 실행하면 정상적으로 수행 되는 것을 볼 수 있음
예
테이블 A 
idx
SP
기존
아래는 우리가 굉장히 많이 사용하는 SP 형태
?
1
2
3
4
5
6
7
8
9
10
11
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
변경
아래 처럼 변경 할 수 있다. 단일 DML은 트랜잭션 처리를 하지 않아도 되기 때문에 delete문 하나로 처리가 가능 하다.
?
1
2
3
4
5
6
7
8
set o_error = -9999;
delete from A
where idx = i_nIdx;
if row_count() <= 0 then
 set o_error = -1;
 leave sp_label;
end if;
set o_error = 0;