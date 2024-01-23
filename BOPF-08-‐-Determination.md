* Vamos criar a determinação para setar o OVID!
* Entre na transação BOBX
* Expanda Node elements > SEU_NO
* Pasta Determinations > Create
* Determination Name: Exemplo SET_OVID
* Determination Cat.: Persistent
* Class/interface: ZCL_BO_OVID_ROOT
* De duplo clique no nome da classe para criar
* Salve o que esta sendo feito
* Você será encaminhado para a SE24, onde a classe será criada já herdando de outra classe
* Modifique o método EXECUTE

```abap
CLEAR et_failed_key.
CLEAR eo_message.
```
* Save e ative a classe
* Voltando a BOBX, entre na abap Trigger Conditions
* Expanda a arvore e marque o nó ROOT e o flag Create, que contém o OVID que será determinado
* No nó Attribute Assigment, marque OVID
* Na aba Evalutation Timepoints, marque o flag Before Save
* Salve
* Menu Business Object > Check > Check & Correct
* Menu Business Object > Check > Check
* Clique no botão para gerar os objetos

* Modifique a classe na SE24

```abap
METHOD execute.
CLEAR et_failed_key.
CLEAR eo_message.

DATA: lt_soheader TYPE ZBO_SOHEADER_T.
DATA: lv_nextid_n  TYPE n LENGHT 6.
DATA: lv_nextid    TYPE char6.

io_read->retrive(
EXPORTING
iv_node = is_ctx-node_key
it_key = it_key
IMPORTING
et_data = lt_soheader
).

SELECT MAX(soid)
FROM zbo_soheader
INTO @DATA(lv_orderid).

IF sy-subrc = 0.
lv_nextid_n = lv_nextid_n + 1.
ELSE.
lv_nextid = lv_orderid_n + 4.
lv_nextid = lv_nextid + 1.
CONDENSE lv_nextid.

CALL FUNCTION 'CONVERSION_EXIT_ALPHA_INPUT'
EXPORTING
input = lv_nextid
IMPORTING
output = lv_nextid_n.
ENDIF.

LOOP AT lt_soheader REFERENCE INTO DATA(lr_soheader) WHERE soid IS INITIAL.
lr_soheader->soid = lv_nextid_n.

TRY.
CALL METHOD io_modify->update
EXPORTING
iv_node = is_ctx-node_key
iv_key = lr_soheader->key
is_data = lr_soheader
it_changed_fields = VALUE #( ( zif_soheader_c=>sc_node_attribute-root-soid ) )
ENDLOOP.
CATCH /bobf/CX_FRW_CONTRCT_VIOLATION.
ENTRY.

lv_nextid_n = lv_nextid_n + 1.
ENDLOOP.
ENDMETHOD.
```

* Salve, ative e teste o cadastro, deixando o campo ovid vazio, pois ele será gerado