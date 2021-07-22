#### insert에서 if 활용

##### 기존

```
IF (SELECT nValue FROM tfamily_achievement WHERE nFamily_idx = i_nFamily_idx AND nAchieve_class = i_nAchieve_class) > i_nValue THEN
	SET o_error = -1; 
	LEAVE sp_label;
END IF;
INSERT tfamily_achievement (nFamily_idx, nAchieve_class, nValue)
VALUES (i_nFamily_idx, i_nAchieve_class, i_nValue)
ON DUPLICATE KEY UPDATE nValue = i_nValue;
```
##### 변경
```
INSERT tfamily_achievement (nFamily_idx, nAchieve_class, nValue)
VALUES (i_nFamily_idx, i_nAchieve_class, i_nValue)
ON DUPLICATE KEY UPDATE nValue = if(i_nValue > nValue, i_nValue, nValue);
if (row_count() <= 0) then
  set o_error = -1;
  leave sp_label;
end if;
```
---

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

#### ROW_COUNT()

<pre>
set o_error = -9999;
delete from A
where idx = i_nIdx;
if row_count() <= 0 then
 set o_error = -1;
 leave sp_label;
end if;
set o_error = 0
</pre>

----

* explain : 자신이 짠 코드에 인덱싱 여부 파악
* show processlist : 현재 접속 상태 보기
* show status like '%connect%' : 현재 상태 보기