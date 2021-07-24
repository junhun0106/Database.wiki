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