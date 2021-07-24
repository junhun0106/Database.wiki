### DB 패치 시 유의 사항

* DB 패치를 직접 나갈 때, 종종 string 고나련 버그들이 리포트 되는 경우가 많음
* 전혀 다른 두 개의 단어가 중복되는 경우
* 처음에는 SP 내부에서 실수가 있는 것으로 시작하여 버그를 발견하기까지 제법 시간이 오래 걸림

아래 단어들이 다르지만 SP에서 서로 같다고 판단하는 경우
```
ネギ　⇒　ネキ
ネコ　⇒　ネゴ
キキ　⇒　ギギ
フライド　⇒　フライト　⇒　プライド　⇒　ブライド　⇒　ブライト
```

* 데이터베이스에서 utf8mb4_general_ci를 사용한다고 가정 했을 때, 테이블과 sp들을 확인해보니 서로 다른 charset인 경우가 생김
* 컬럼에 charset이 변경 된 경우는 collation을 건들지 않으면 table을 따라가게 되어 있는데, charset을 지정한 경우는 테이블이 변경되더라도 따라서 변경되지 않음
> * 'sChar_name` VARCHAR(128) NOT NULL COMMENT '캐릭터 이름(계정 내 중복금지)' **COLLATE 'utf8_general_ci'**
>> * 컬럼은 show full columns from 'table명'을 통해서 확인 할 수 있음
>> * ALTER TABLE tfamily MODIFY COLUMN  `sFamily_name` VARCHAR(128) NOT NULL COMMENT '팀 명'와 같은 예시를 통해서 collation을 삭제 하면 됨  

* sp는 생성 당시에 database에 charset을 따라가고, database가 charset이 변경 되더라도 따라가지 않음
> * sp는 show procedure status like 'sp명%'로 여러 sp 동시에 확인 가능
> * sp는 다시 재성성하면 데이터베이스에 charset을 따라감

```
TODO 스테이지 서버에서는 발견한 버그지만 개발 환경에서는 버그를 발견하지 못함
 1. 특정 환경(개발 환경)에서는 table과 sp에 charset이 다른데 정상 동작
 2. db 툴에서 직접 호출하면 정상 동작(call sp, insert)
```

---

* 테이블들의 charset을 한번에 볼 수 있는 query 
```
select TABLE_SCHEMA,TABLE_NAME, CHARACTER_SET_NAME , COLLATION_NAME, COLUMN_TYPE from information_schema.columns where TABLE_SCHEMA in ('TableName') and COLLATION_NAME is not null;
```