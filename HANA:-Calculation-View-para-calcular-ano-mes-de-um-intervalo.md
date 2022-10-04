```sql
  
 /********* Begin Procedure Script ************/ 
 BEGIN 
 	  DECLARE ld_year  INTEGER DEFAULT 0;
  	  DECLARE ld_month INTEGER DEFAULT 0;
  	  
	  DECLARE ld_year1  INTEGER DEFAULT 2020;
  	  DECLARE ld_year2  INTEGER DEFAULT 2022;
  	  
  	  DECLARE ld_diff  INTEGER DEFAULT 2020;
  	  DECLARE ld_times INTEGER DEFAULT 0;
  	  DECLARE ld_index INTEGER DEFAULT 0;
  	  
  	  DECLARE ld_date NVARCHAR(7);
  	  
  	  ld_diff  = ld_year2 - ld_year1;
  	  ld_times = ( ld_diff * 12 ) - 1; 
  	  
  	  IF ld_times <= 12 THEN
  	  	ld_times = 12;
  	  END IF;
  	  
  	  -- forçando um SELECT apenas para gerar uma tabela
  	  lt_data = SELECT CAST ('' AS NVARCHAR(7)) AS ano_mes FROM DUMMY;
 	  
 	  ld_year  = ld_year1;
 	  ld_month = 1;
 	  ld_index = 0;
  	  
  	  WHILE :ld_index BETWEEN 0 AND ld_times DO
    	  ld_date = CONCAT(CONCAT(ld_year,+'-'),LPAD(ld_month,2,'0'));
  	  	lt_data = (SELECT ano_mes FROM :lt_data) UNION (SELECT :ld_date AS ano_mes FROM DUMMY);
  	  
  	  	ld_month = ld_month + 1;
  	  	IF ld_month > 12 THEN
    	  	ld_month = 1;
    	  	ld_year = ld_year + 1;
  	  	END IF;
  	  
		ld_index = :ld_index + 1;
	  END WHILE;
 
 	 var_out = SELECT ano_mes FROM :lt_data;

END /********* End Procedure Script ************/
```