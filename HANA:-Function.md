Funções são como procedures, ou seja, permitem programação, parâmetros de entrada e apenas um parâmetro de saída.
São geralmente utilizadas em campos no SELECT, INSERT etc.

## Criando uma função

Essa função é apenas hipotética, o próprio SAP HANA tem uma forma de conversão de moeda nativa e também
esta tudo fixo, o correto seria buscar os fatores de conversão de uma tabela de banco de dados para ficar tudo dinâmico, portanto
essa é apenas um exemplo, não vai ficando nervoso ABAPinho, toma um café, toma uma água, vai fazer um transporte para PRD e depois 
volta aqui

```sql
FUNCTION "SYSTEM"."zmain::F_CURR_CONVERSION" ( I_CURR_FROM CHAR(3), I_CURR_TO CHAR(3), I_DATE DATE, I_VALUE DECIMAL(18,2) ) 
	RETURNS O_VALUE DECIMAL(18,2)
	LANGUAGE SQLSCRIPT
	SQL SECURITY INVOKER AS
BEGIN
 	DECLARE l_fator DECIMAL(18,2);
 	
 	IF i_date = '2022-01-01' THEN
 		l_fator = 5;
 	END IF;
 	
 	IF i_date = '2022-01-02' THEN
 		l_fator = 6;
 	END IF;
 
 	IF i_curr_from = 'BRL' AND i_curr_to = 'USD' THEN
      o_value = i_value / l_fator;
    end if;
    
    IF i_curr_from = 'USD' AND i_curr_to = 'BRL' THEN
      o_value = i_value * l_fator;
    end if;
END;
```

## Chamando a função

```sql
SELECT MATNR, PRICE AS PRICE_BRL, 
"zmain::F_CURR_CONVERSION"('BRL','USD','2022-01-01',PRICE) AS PRICE_USD
FROM "SYSTEM"."ZVBAP"
```

Resultado

![image](https://user-images.githubusercontent.com/1169971/181996918-877d02d9-0c6f-4429-950a-f6630a6048ec.png)

