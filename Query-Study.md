#### Where in

<pre>select * from `tcharacter_progress_quest` where `classId` in (31180, 5100870);
select * from `tfield_achieve_quest` where `nClass_id` in (31180, 5100870);</pre>

---

#### 특정 문자열이 들어간 sp 찾기

<pre>
SELECT ROUTINE_SCHEMA, ROUTINE_NAME 

FROM information_schema.routines 

WHERE LOWER(ROUTINE_DEFINITION) LIKE '%tFamily_Cash%';
</pre>

----

* explain : 자신이 짠 코드에 인덱싱 여부 파악
* show processlist : 현재 접속 상태 보기
* show status like '%connect%' : 현재 상태 보기