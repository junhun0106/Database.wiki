* db 패치 시 유의 사항



최근에 넘어온 버그 리포트에 이름 중복 관련 된 내용이 있음

내용은 대강 전혀 다른 두 개의 단어가 중복 된다고 에러가 뜨는 내용이었음



처음에는 어디에서 에러 코드를 잘못 반환해주는 것으로 찾았는데, 정말로 sp 내에서 중복 된다고 나왔음



ネギ　⇒　ネキ
ネコ　⇒　ネゴ
キキ　⇒　ギギ
フライド　⇒　フライト　⇒　プライド　⇒　ブライド　⇒　ブライト



위 단어들이 그 예시



* NK DBA팀에 이주영씨와 시스템팀에 임소연씨에 많은 도움으로 찾아냄



결론부터 이야기하자면, charset 문제. 우리 데이터 베이스는 utf8mb4_general_ci를 사용함

아래의 스크린샷을 보면 그렇지 않은 테이블 내에 컬럼들과 sp들이 존재함



컬럼에 charset이 이상해진 건 collation을 건들지 않으면 table을 따라 가는데, charset을 강제로 넣어놔서 바뀌지 않았던 것

 * 'sChar_name` VARCHAR(128) NOT NULL COMMENT '캐릭터 이름(계정 내 중복금지)' COLLATE 'utf8_general_ci'

sp는 생성 당시에 database에 charset을 따라가고, database가 charset이 변경 되더라도 따라가지 않음



 * sp는 show procedure status like 'sp명%'로 여러 sp 동시에 확인 가능

 * sp는 다시 재성성하면 데이터베이스에 charset을 따라감

여기도 문제.PNG

  * 컬럼은 show full columns from 'table명'을 통해서 확인 할 수 있음

  * ALTER TABLE tfamily MODIFY COLUMN  `sFamily_name` VARCHAR(128) NOT NULL COMMENT '팀 명'와 같은 예시를 통해서 collation을 삭제 하면 됨  



이것도 문제.PNG



찾기가 정말 힘들었는데,

 1. table과 sp에 charset이 다른데 정상 동작

 2. db 툴에서 query(call sp, insert)하면 정상 동작

아직도 왜 2번은 동작하는 지 모르겠음


현재 팀 명에만 적용하고 정상 동작하는 거 확인하고, 하다가 까먹을까봐 블로그 먼저 작성함