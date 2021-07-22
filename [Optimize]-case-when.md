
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
12
13
14
sp_companion_consume
```
SET c_nAccount_idx1 = (SELECT nAccount_idx FROM tcompanion WHERE nCompanion_idx = i_nCompanion_idx);
SET c_nAccount_idx2 = (SELECT nAccount_idx FROM tcompanion WHERE nCompanion_idx = i_nVictim_companion_idx);
```
--- 변경
```
select
  ifnull(sum(case when nCompanion_idx = i_nCompainon_idx then nAccount_idx else 0 end), 0) as idx1,
  ifnull(sum(case when nCompanion_idx = i_nVictim_companion_idx then nAccount_idx else 0 end), 0) as idx2
into c_nAccount_idx1, c_nAccount_idx2 
from tcompanion
where nCompanion_idx in (i_nCompainon_idx, i_nVictim_companion_idx);
```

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
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
sp_friend_request_set
```
-- 유저 확인
IF NOT EXISTS ( SELECT nAccount_idx FROM tfamily WHERE nAccount_idx = i_nAccount_idx ) THEN 
  SET o_error = -1;
  LEAVE sp_label;
END IF;
     
-- 대상 확인
IF NOT EXISTS ( SELECT nAccount_idx FROM tfamily WHERE nAccount_idx = i_nTarget_idx ) THEN 
  SET o_error = -2;
  LEAVE sp_label;
END IF;  
```
 
-- 변경
 
```
select
  ifnull(sum(case when nAccount_idx = i_nAccount_idx  then nAccount_idx  else 0 end), 0) as idx1,
  ifnull(sum(case when nAccount_idx = i_nTarget_idx  then nAccount_idx  else 0 end), 0) as idx2
into c_nAccount_idx1, c_nAccount_idx2 
from tfamily 
where nAccount_idx in (i_nAccount_idx, i_nTarget_idx);
 
if c_nAccount_idx1 = 0 then
  SET o_error = -1;
  LEAVE sp_label;
end if
 
if c_nAccount_idx2 = 0 then
  SET o_error = -2;
  LEAVE sp_label;
end if
```




* Update에서도 활용 가능

* sp_family_asset_set 발췌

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
UPDATE tfamily_asset
        SET nHonor_point = o_nHonor_point,
            dDonation_date = case when i_nIs_donation = 1 then now()
                                  else dDonation_date
                                    end,
            nDonation_amount = case when i_nIs_donation = 1 and DATE_FORMAT(c_dDonation_date, '%Y-%m-%d') <> @today then i_nHonor_point_add
                                    when i_nIs_donation = 1 and date_format(c_dDonation_date, '%Y-%m-%d') = @today then nDonation_amount - i_nHonor_point_add
                                     end 
       WHERE nAccount_idx = i_nAccount_idx; 


ON DUPLICATE KEY UPDATE에 적용 시켜봤습니다.



`sp_family_daily_quest_set_1`



INSERT tfamily_daily_quest_1 (nAccount_idx, nDailyQuest_class, sReward, nCount, dCurrent_day)

VALUES (i_nAccount_idx, i_nDailyQuest_class, '{_}', i_nCount, CURDATE())

ON DUPLICATE KEY UPDATE nCount = CASE WHEN i_isSubstitution = 1 THEN i_nCount ELSE nCount + i_nCount END;