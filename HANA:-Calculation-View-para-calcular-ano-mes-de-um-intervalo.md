### Parâmetros de entrada
ID_YEAR1 INTEGER " Ano inicial  
ID_YEAR2 INTEGER " Ano final

```sql
  
 /********* Begin Procedure Script ************/ 
 BEGIN 
 	  DECLARE ld_year  INTEGER DEFAULT 0;
  	  DECLARE ld_month INTEGER DEFAULT 0;
  	  
	  DECLARE ld_year1  INTEGER DEFAULT 0;
  	  DECLARE ld_year2  INTEGER DEFAULT 0;
  	  
  	  DECLARE ld_diff  INTEGER DEFAULT 2020;
  	  DECLARE ld_times INTEGER DEFAULT 0;
  	  DECLARE ld_index INTEGER DEFAULT 0;
  	  
  	  DECLARE ld_date NVARCHAR(7);
  	  
  	  ld_year1 = :ID_YEAR1;
   	  ld_year2 = :ID_YEAR2;
  	  
  	  ld_diff  = ld_year2 - ld_year1 + 1;
  	  ld_times = ld_diff * 12; 
  	  
  	  IF ld_times <= 12 THEN
  	  	ld_times = 12;
  	  END IF;
  	  
  	  -- forçando um SELECT apenas para gerar uma tabela
  	  lt_data = SELECT CAST ('' AS NVARCHAR(7)) AS ano_mes FROM DUMMY;
 	  
 	  ld_year  = ld_year1;
 	  ld_month = 1;
 	  ld_index = 0;
  	  
  	  WHILE :ld_index BETWEEN 0 AND ld_times DO
  	  	IF ld_year <= ld_year2 THEN  	  
          ld_date = CONCAT(CONCAT(ld_year,+'-'),LPAD(ld_month,2,'0'));
  	  	  lt_data = (SELECT ano_mes FROM :lt_data) UNION (SELECT :ld_date AS ano_mes FROM DUMMY);
  	  	END IF;
  	  
  	  	ld_month = ld_month + 1;
  	  	IF ld_month > 12 THEN
    	  	ld_month = 1;
    	  	ld_year = ld_year + 1;
  	  	END IF;
  	  
		ld_index = :ld_index + 1;
	  END WHILE;
 
 	 var_out = SELECT ano_mes FROM :lt_data WHERE ano_mes <> '';

END /********* End Procedure Script ************/
```