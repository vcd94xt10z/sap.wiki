A transação ATC aponta os objetos que precisam ser analisados e caso necessário, ajustados para funcionarem no S4/HANA. Em muitos casos, não é necessário nenhum ajuste, você pode apenas inserir um pseudo comentário no código fonte, na linha onde a instrução com problema esta para que o ATC não liste novamente o objeto na próxima verificação.

Algumas tabelas foram substituídas mas não foram excluídas do sistema. Não quer dizer que você pode continuar usando a tabela antiga só porque ela existe. Em muitos casos, a SAP manteve apenas para que os programas e outros objetos usem o tipo mas não podem ser usadas para operações como SELECT, INSERT, UPDATE e DELETE.

## Principais problemas
- Tabelas Substituídas: Muitas tabelas foram substituídas por outras
- Batch Input: Muitas transações não existem mais ou foram modificadas, quebrando os batch inputs
- Mudança de tamanho de campos: Campos foram aumentados
- BAPIs Substituídas

# Troca de tabelas
- KONV => PRCD_ELEMENTS
- VBUK/VBUP excluídas, campos incorporados nas tabelas de SD VBAK, VBAP, LIKP etc
- VBRK/VBRP tem campo DRAFT para rascunho de um App Fiori, basta passar space nos SELECTs (CDS Views equivalentes V_VBUK_CDS e V_VBUP_CDS)

# CDS para acessar dados igual a tabela antiga
- VBUK -> V_VBUK_CDS
- VBUP -> V_VBUP_CDS
- KONV -> V_KONV ou V_KONV_CDS
- MARD -> NSDM_V_MARD 

# Sobre BSEG e ACDOCA

Em resumo, foi criada uma nova tabela e alguns registros vão para ACDOCA e outros para a BSEG.

Substitua os SELECTs na BSEG por esse código

```abap
SELECT bukrs
         belnr
         gjahr
         buzei
    INTO TABLE it_bseg
    FROM bseg
  FOR ALL ENTRIES IN it_bkpf
  WHERE bukrs = it_bkpf-bukrs
  AND belnr = it_bkpf-belnr
 AND gjahr = it_bkpf-gjahr .
```

Por esse

```abap
DATA: lt_bseg_result TYPE TABLE OF bseg.
  DATA: ls_bseg_result TYPE bseg.
  DATA: lt_fagl_fields TYPE fagl_t_field.

  CLEAR lt_fagl_fields.
  APPEND 'dmbtr' TO lt_fagl_fields.
  APPEND 'wrbtr' TO lt_fagl_fields.

  CALL FUNCTION 'FAGL_GET_BSEG_FOR_ALL_ENTRIES'
    EXPORTING
      i_where_clause     = | BUKRS EQ '{ t_ekko-bukrs }'  AND belnr eq '{ p_belnr }' AND gjahr eq '{ v_data_ajuste(04) }'|
      it_fieldlist       = lt_fagl_fields
    IMPORTING
      et_bseg            = lt_bseg_result
    EXCEPTIONS
      not found          = 1
      others             = 2.

  IF sy-subrc = 0 AND lines( lt_bseg_result ) > 0.
    READ TABLE lt_bseg_result INTO ls_bseg_result INDEX 1.
    IF sy-subrc = 0.
      MOVE-CORRESPONDING ls_bseg_result TO e_bseg.
    ENDIF.
  ENDIF.
```

Fonte https://blogs.sap.com/2022/03/31/handling-of-select-statements-on-simplified-tables-during-s-4-hana-conversion/

## Transações
- ATC: Workbench do ATC, permite rodar verificações, monitorar execuções, administrar resultados etc
- OMSL: Exibe quantas casas o material vai trabalhar, mesmo com 40 caracteres
- FLETS: Exibe se no sistema esta ativado a extensão dos materiais e outros campos

## Correções Semi Automáticas
Se você rodar o ATC no SAP GUI, não terá nenhuma assistência para fazer os ajustes, tudo deverá ser manual. Agora se você usar o Eclipse e rodar o ATC no objeto desejado, ele tem uma opção de "Quick Fix" que te diz como substituir o código. Nem todo o objeto tem esse recurso.

## Mudanças mais relevantes
- O campo matnr aumentou de 18 para 40: Nesse caso, se atende a função de conversão CONVERSION_EXIT_MATN1_INPUT ainda funciona com 18 casas, parece que isso pode ser configurado no sistema.
- Substituição de várias tabelas standard: Algumas tabelas não serão utilizadas, por exemplo, VBUK, VBUP. Sempre olhe a nota indicada para saber se existe uma view substituta ou uma função que retorna os dados da tabela.

# Obter partnerid pelo cliente/fornecedor
- View CVI_CUST_LINK-PARTNER_GUID -> BUT000-PARTNER_GUID
- View CVI_VEND_LINK-PARTNER_GUID -> BUT000-PARTNER_GUID

## Como ignorar falso positivos
Na maior parte dos casos, você não vai precisar alterar nada no código fonte. Para que a transação ATC não pegue o mesmo objeto novamente, você pode usar esses exemplos:

```abap
* Esse é o exemplo mais clássico, basta adicionar um comentário no final de acordo com o padrão
* o código 123 seria o número da nota
SELECT * FROM TAB1 INTO TABLE lt_tab1. "#EC CI_USAGE_OK[123]
```

```abap
* Aqui já existe uma nota 123 e você precisa adicionar outra nota 456, basta quebrar o comando em mais de uma linha

* antes
READ TABLE lt_abc INDEX 1. "#EC CI_USAGE_OK[123]

* depois
READ TABLE lt_abc "#EC CI_USAGE_OK[123]
INDEX 1.          "#EC CI_USAGE_OK[456]
```

```abap
* Caso tenha muitas notas, você pode usar nesse padrão
READ TABLE lt_abc INDEX 1. "#EC CI_USAGE_OK[]
```

### Algumas notas que podem te ajudar no ATC
- https://launchpad.support.sap.com/#/notes/2436688
- https://launchpad.support.sap.com/#/notes/2866977

### Blogs
- https://blogs.sap.com/2022/03/31/handling-of-select-statements-on-simplified-tables-during-s-4-hana-conversion/
- https://blogs.sap.com/2017/02/15/sap-s4hana-system-conversion-custom-code-adaptation-process/
- https://blogs.sap.com/2018/10/02/semi-automatic-custom-code-adaptation-after-sap-s4hana-system-conversion/
- https://blogs.sap.com/2020/07/15/how-to-find-which-transaction-code-that-is-replaced-by-a-new-transaction-code-in-sap-s-4-hana/