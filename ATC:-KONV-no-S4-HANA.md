# Resumo

A tabela KONV foi substituída pela PRCD_ELEMENTS no S4/HANA. Atualizações diretas não são permitidas, nesse casos, é necessário utilizar API.

A KONV não tem mais dados!

Nos programas Z que executam select na KONV, substitua pela V_KONV ou V_KONV_CDS para garantir a compatibilidade, pois a PRCD_ELEMENTS pode ter diferenças.

Mais informações, consulte a nota https://me.sap.com/notes/0002220005

# KONV não tem mais dados!

Segundo a nota "A select on the database table KONV is also no longer possible since it would not contain any data."

# Campos append Z

Segunda a nota, se você tinha colocado campos Z na KONV, você deve colocar também na estrutura PRCS_ELEMENTS_DATA e MMQTNPRICING_D, não coloque apends diretamente na PRCD_ELEMENTS.

# SELECT (sem API)
Use a tabela PRCD_ELEMENTS ou CDS View V_KONV

# SELECT

```abap
DATA: lt_konv TYPE STANDARD TABLE OF konv.
DATA: ld_knumv TYPE konv-knumv.

ld_knumv = '123'.

TRY. 
  cl_prc_result_factory=>get_instance( )->get_prc_result( )- >get_price_element_db_by_key( 
    EXPORTING 
      iv_knumv = ld_knumv  
    IMPORTING
      et_prc_element_classic_format = lt_konv 
  ). 
CATCH cx_prc_result. 
  ##NO_HANDLER. "implement suitable error handling 
ENDTRY.
```

# INSERT
Nenhum manual ou nota foi encontrado, provavelmente não é possível criar manualmente.

# UPDATE

```abap

* Atenção! Segundo a nota, você deve chamar o método de deletar antes de atualizar os dados!

DATA: lt_konv TYPE STANDARD TABLE OF konv.
DATA: ls_konv TYPE konv.

CLEAR ls_konv.
ls_konv-MANDT = '100'.
ls_konv-KNUMV = '123'. 
APPEND ls_konv TO lt_konv.

CLEAR ls_konv.
ls_konv-MANDT = '100'.
ls_konv-KNUMV = '456'. 
APPEND ls_konv TO lt_konv.

CLEAR LS_DOC_CURR. 
LS_DOC_CURR-KNUMV = '123'. 
LS_DOC_CURR-WAERK = 'BRL'. 
INSERT LS_DOC_CURR INTO TABLE LT_DOC_CURR. 

TRY. 
  CL_PRC_RESULT_FACTORY=>GET_INSTANCE( )->GET_PRC_RESULT( )->SAVE_PRICE_ELEMENT_DB( 
    EXPORTING 
      IT_PRC_ELEMENT_CLASSIC_FORMAT = LT_KONV 
      IT_PRC_ELEMENT_DOC_CURRENCY = LT_DOC_CURR 
  ). 
CATCH CX_PRC_RESULT INTO DATA(LR_EXC2). 
  MESSAGE X535(VH) WITH LR_EXC2->GET_TEXT( ). 
ENDTRY.
```

# DELETE

```abap
DATA: ld_knumv TYPE konv-knumv.

ld_knumv = '132'.

TRY. 
  CL_PRC_RESULT_FACTORY=>GET_INSTANCE( )->GET_PRC_RESULT( )->DELETE_PRICE_ELEMENT_DB_BY_KEY( 
    EXPORTING 
      IV_KNUMV = ld_knumv
  ). 
CATCH CX_PRC_RESULT INTO DATA(LR_EXC). 
  MESSAGE X536(VH) WITH LR_EXC->GET_TEXT( ).
ENDTRY.
```