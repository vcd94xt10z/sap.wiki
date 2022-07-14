## Criar uma procedure
```sql
PROCEDURE "SYSTEM"."zmain::sp_get_zmara" ( OUT ET_DATA TABLE ( MATNR VARCHAR(18), MAKTX VARCHAR(255) ) ) 
	LANGUAGE SQLSCRIPT
	SQL SECURITY INVOKER 
	--DEFAULT SCHEMA <default_schema_name>
	READS SQL DATA AS
BEGIN
	ET_DATA = SELECT MATNR, MAKTX FROM ZMARA;
END;
```

## Chamar uma procedure
O caracter "?" indica pode ser informado para tabelas de saída por exemplo, que será interpretado
automaticamente pela IDE para exibir seu conteúdo
```sql
CALL "zmain::sp_get_zmara"( ? )
```