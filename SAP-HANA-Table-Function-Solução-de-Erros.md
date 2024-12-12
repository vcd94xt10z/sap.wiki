Ao criar uma CDS View Table Function para executar um SELECT HANA (AMDP), as vezes você não vai conseguir retornar dados na camada ABAP por exemplo (SE16N) sem motivo aparente (sem erro, DUMP etc), porém, ao executar direto no HANA, funciona.

Isso acontece porque o SAP não esta conseguindo converter os dados ou esta fazendo filtros que impedem a exibição de dados.

Segue algumas possíveis causas e como resolver:
1) Campos muito grandes: Se tiver muito campo string na CDS table function, o sistema simplesmente vai se perder no caminho e não vai mostrar os dados
2) Mandante: Se a HANA View não tiver mandante, a CDS Table Function vai obrigar você criar uma coluna desse tipo e vai filtrar automaticamente os dados passando o mandante atual. Para resolver isso e não modificar a HANA View, inclua a coluna mandante no SELECT de forma dinâmica usando a função session_context, exemplo

```sql
METHOD get_data by database function for hdb language sqlscript.
    return SELECT session_context('CLIENT') AS MANDT,
     ....
     FROM "_SYS_BIC"."PACOTE/CV_DADOS";
ENDMETHOD.
```sql