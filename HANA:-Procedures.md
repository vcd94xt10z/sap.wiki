## Criar uma procedure
Procedures devem ser criadas no repositório dentro de um pacote Z, se forem criadas diretamente no console SQL,
não irão aparecer na árvore

![image](https://user-images.githubusercontent.com/1169971/179042338-1f5f4a87-6321-4a54-93b3-19f778b8aaeb.png)

Pode-se usar uma tabela de banco de dados já existente como tipo do parâmetro

```sql
PROCEDURE "SYSTEM"."zmain::sp_get_zmara" ( OUT ET_DATA ZMARA ) 
	LANGUAGE SQLSCRIPT
	SQL SECURITY INVOKER 
	--DEFAULT SCHEMA <default_schema_name>
	READS SQL DATA AS
BEGIN
	ET_DATA = SELECT * FROM ZMARA;
END;
```

Ou criar um tipo inline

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

Ou pode usar um tipo "ZT_ZMARA"

```sql
PROCEDURE "SYSTEM"."zmain::sp_get_zmara" ( OUT ET_DATA ZT_ZMARA ) 
	LANGUAGE SQLSCRIPT
	SQL SECURITY INVOKER 
	--DEFAULT SCHEMA <default_schema_name>
	READS SQL DATA AS
BEGIN
	ET_DATA = SELECT MATNR, MAKTX FROM ZMARA;
END;
```

Parâmetros de entrada e saída

```sql
CREATE PROCEDURE "SYSTEM"."zmain::sp_get_zmara_enabled" ( IN id_enabled BOOLEAN, OUT ET_DATA ZMARA ) 
	LANGUAGE SQLSCRIPT
	SQL SECURITY INVOKER 
	--DEFAULT SCHEMA <default_schema_name>
	READS SQL DATA AS
BEGIN
	ET_DATA = SELECT * FROM ZMARA WHERE enabled = :id_enabled;
END;
```

## Chamar uma procedure
Para chamar uma procedure, basta abrir o console SQL e executa-la.

O caractere "?" indica pode ser informado para tabelas de saída por exemplo, que será interpretado
automaticamente pela IDE para exibir seu conteúdo

![image](https://user-images.githubusercontent.com/1169971/179042472-1d4a55c0-2353-4c16-8cc7-617db3b029ec.png)


```sql
CALL "zmain::sp_get_zmara"( ? )
```

Se a procedure foi criada em um schema diferente do atual, execute dessa forma

```sql
call "TRAINING"."zmain::sp_show_sales"( ? )
```

Parâmetros de entrada e saída

```sql
CALL "zmain::sp_get_zmara_enabled"( false, ? )
```