Ao criar uma CDS View Table Function para executar um SELECT HANA (AMDP), as vezes você não vai conseguir retornar dados na camada ABAP por exemplo (SE16N) sem motivo aparente (sem erro, DUMP etc), porém, ao executar direto no HANA, funciona.

Isso acontece porque o SAP não esta conseguindo converter os dados ou esta fazendo filtros que impedem a exibição de dados.

Segue algumas possíveis causas e como resolver:
## Campos muito grandes
Se tiver muitos campos string na CDS table function, o sistema simplesmente vai se perder no caminho e não vai mostrar os dados

## Mandante
Se a HANA View não tiver mandante, a CDS Table Function vai obrigar você criar uma coluna desse tipo e vai filtrar automaticamente os dados passando o mandante atual. Para resolver isso e não modificar a HANA View, inclua a coluna mandante no SELECT de forma dinâmica usando a função session_context. 

Exemplo

```abap
METHOD get_data by database function for hdb language sqlscript.
    return SELECT session_context('CLIENT') AS MANDT,
     ....
     FROM "_SYS_BIC"."PACOTE/CV_DADOS";
ENDMETHOD.
```

## Conversão de dados
Pode ser necessário converter os dados no HANA antes de retornar os dados para a camada ABAP.

Exemplos

```sql
SELECT
TO_VARCHAR(DATA_HORA, 'YYYYMMDDHHMISS') AS DATA_HORA,
REPLACE(REPLACE("DATE_SQL",'-',''),':','') AS DATE_SQL,
CAST("CNPJ" AS char(16)) AS CNPJ,
```

## Parâmetros da HANA View
Se a view tiver parâmetro, é necessário passar o valor correto, senão pode não retornar dados. Faça um teste pelo Eclipse e caso funcione, teste o parâmetro no SELECT.

Exemplos
```sql
FROM "_SYS_BIC"."PACOTE.CV_DADOS"(
 PLACEHOLDER."$IP_DT_ATE$" => CURRENT_DATE,
 PLACEHOLDER."$IP_DT_FAT_DE$" => '20240101',
 PLACEHOLDER."$VAR_REGIO$" => 'PR'
)
```

Se você precisar, pode criar uma variável para armazenar o valor ou pegar o valor a partir de um SELECT, e depois passar como parâmetro
![image](https://github.com/user-attachments/assets/530427b4-1c6d-46e0-ab05-1286b7efe99e)

```sql
FROM "_SYS_BIC"."PACOTE/CV_DADOS"
--('PLACEHOLDER' = ('$$IP_PERIODO$$', ANOMES ))
  (PLACEHOLDER."$$IP_PERIODO$$" => :ANOMES)
```