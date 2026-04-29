Para criar uma nova aba de cabeçalho, conforme exemplo, siga os passos:

<img width="864" height="497" alt="image" src="https://github.com/user-attachments/assets/106d1f60-bb7f-402a-a633-81caed215879" />

## 1) Crie um grupo de função, exemplo ZFG_CUS_TAB_SALES_ORDER

## 2) Implemente a BADI BADI_SLS_HEAD_SCR_CUS

<img width="1097" height="307" alt="image" src="https://github.com/user-attachments/assets/eca3847e-6e85-44a9-abb1-eb371276e41a" />

## Exemplo de implementação

```abap
class ZCL_BADI_SLS_HEAD_SCR_CUS definition
  public
  final
  create public .

public section.

  interfaces IF_BADI_INTERFACE .
  interfaces IF_EX_SLS_HEAD_SCR_CUS .
protected section.
private section.
ENDCLASS.



CLASS ZCL_BADI_SLS_HEAD_SCR_CUS IMPLEMENTATION.


* <SIGNATURE>---------------------------------------------------------------------------------------+
* | Instance Public Method ZCL_BADI_SLS_HEAD_SCR_CUS->IF_EX_SLS_HEAD_SCR_CUS~ACTIVATE_TAB_PAGE
* +-------------------------------------------------------------------------------------------------+
* | [--->] IS_VBAK                        TYPE        VBAK
* | [<-->] CT_CUS_HEAD_TAB                TYPE        SALES_CUST_TAB_PAGE_T
* +--------------------------------------------------------------------------------------</SIGNATURE>
method IF_EX_SLS_HEAD_SCR_CUS~ACTIVATE_TAB_PAGE.
  data:ls_head_tab like line of ct_cus_head_tab.

    ls_head_tab-head_caption = 'Campos Customizados'.        " Descrição que aparece na aba
    ls_head_tab-head_program = 'SAPLZFG_CUS_TAB_SALES_ORDER'. " Grupo de função que você deve criar
    ls_head_tab-head_dynpro = '9000'.                      " Sub tela que vai aparecer
    append ls_head_tab to ct_cus_head_tab.
endmethod.


* <SIGNATURE>---------------------------------------------------------------------------------------+
* | Instance Public Method ZCL_BADI_SLS_HEAD_SCR_CUS->IF_EX_SLS_HEAD_SCR_CUS~PASS_FCODE_TO_SUBSCREEN
* +-------------------------------------------------------------------------------------------------+
* | [--->] IV_FCODE_SAME_PAGE             TYPE        FCODE
* | [--->] IV_FCODE                       TYPE        FCODE
* | [--->] IS_CUS_HEAD_TAB                TYPE        SALES_CUST_TAB_PAGE(optional)
* +--------------------------------------------------------------------------------------</SIGNATURE>
method IF_EX_SLS_HEAD_SCR_CUS~PASS_FCODE_TO_SUBSCREEN.
  FIELD-SYMBOLS: <ld_fcode> TYPE any.
  
  " recomendo que seu código sempre começe com Z para diferenciar do standard
  IF iv_fcode(1) <> 'Z'.
    RETURN.
  ENDIF.

  CALL FUNCTION 'ZFG_CUS_TAB_SO_SET_FCODE'
    EXPORTING
      id_fcode = CONV syucomm( iv_fcode ).

  ASSIGN ('(SAPMV45A)FCODE') TO <ld_fcode>.
  IF sy-subrc = 0.
    <ld_fcode> = 'ENT1'.
  ENDIF.
endmethod.


* <SIGNATURE>---------------------------------------------------------------------------------------+
* | Instance Public Method ZCL_BADI_SLS_HEAD_SCR_CUS->IF_EX_SLS_HEAD_SCR_CUS~TRANSFER_DATA_FROM_SUBSCREEN
* +-------------------------------------------------------------------------------------------------+
* | [--->] IS_T180                        TYPE        T180
* | [--->] IS_CUS_HEAD_TAB                TYPE        SALES_CUST_TAB_PAGE(optional)
* | [<---] EV_DATALOSS                    TYPE        DIALOG
* | [<-->] CS_VBKD                        TYPE        VBKD(optional)
* | [<-->] CS_RV45A                       TYPE        RV45A
* | [<-->] CS_VBAK                        TYPE        VBAK
* | [<-->] CV_FCODE                       TYPE        FCODE
* +--------------------------------------------------------------------------------------</SIGNATURE>
method IF_EX_SLS_HEAD_SCR_CUS~TRANSFER_DATA_FROM_SUBSCREEN.
  DATA: ls_vbak TYPE vbak.

  CALL FUNCTION 'ZFG_CUS_TAB_SO_GET_DATA'
    IMPORTING
      es_vbak = ls_vbak.

  cs_vbak-zzcampo1 = ls_vbak-zzcampo1.
  cs_vbak-zzcampo2 = ls_vbak-zzcampo2.
endmethod.


* <SIGNATURE>---------------------------------------------------------------------------------------+
* | Instance Public Method ZCL_BADI_SLS_HEAD_SCR_CUS->IF_EX_SLS_HEAD_SCR_CUS~TRANSFER_DATA_TO_SUBSCREEN
* +-------------------------------------------------------------------------------------------------+
* | [--->] IS_VBKD                        TYPE        VBKD(optional)
* | [--->] IS_T180                        TYPE        T180
* | [--->] IS_RV45A                       TYPE        RV45A
* | [--->] IS_VBAK                        TYPE        VBAK
* | [--->] IS_CUS_HEAD_TAB                TYPE        SALES_CUST_TAB_PAGE(optional)
* +--------------------------------------------------------------------------------------</SIGNATURE>
method IF_EX_SLS_HEAD_SCR_CUS~TRANSFER_DATA_TO_SUBSCREEN.
  CALL FUNCTION 'ZFG_CUS_TAB_SO_SET_DATA'
    EXPORTING
      is_vbak = is_vbak.
endmethod.
ENDCLASS.
```