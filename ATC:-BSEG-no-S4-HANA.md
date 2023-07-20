A tabela BSEG foi substituida no S4/HANA em alguns casos pela tabela ACDOCA, porém, como é complicado saber qual utilizar em cada caso, vamos usar algumas funções que fazem isso

Exemplos encontrados na internet

Fonte https://blogs.sap.com/2022/03/31/handling-of-select-statements-on-simplified-tables-during-s-4-hana-conversion/

# Exemplo substituir SELECT simples na BSEG

```abap
DATA: lt_bseg_result TYPE TABLE OF bseg.
DATA: ls_bseg_result TYPE bseg.
DATA: lt_fagl_fields TYPE fagl_t_field.

CLEAR lt_fagl_fields.
APPEND 'dmbtr' TO lt_fagl_fields.
APPEND 'wrbtr' TO lt_fagl_fields.

CLEAR lt_bseg_result.
CALL FUNCTION 'FAGL_GET_BSEG'
  EXPORTING
    I_BUKRS                 = t_ekko-bukrs
    I_BELNR                 = p_belnr
    I_GJAHR                 = v_data_ajuste(04)
*   I_BUZEI                 =
*   I_BSTAT                 =
    IT_FIELDLIST            = lt_fagl_fields
*   IT_WHERE_CLAUSE         =
*   I_AUTHORITY_CHECK       = ' '
*   I_BUZEI_AS_ACDOCA       = ' '
  IMPORTING
    ET_BSEG                 = lt_bseg_result
  EXCEPTIONS
    NOT_FOUND               = 1
    OTHERS                  = 2.

IF sy-subrc = 0 AND lines( lt_bseg_result ) > 0.
  READ TABLE lt_bseg_result INTO ls_bseg_result INDEX 1.
  IF sy-subrc = 0.
    MOVE-CORRESPONDING ls_bseg_result TO e_bseg.
  ENDIF.
ENDIF.
```
# SELECT com FOR ALL ENTRIES

```abap
DATA: lt_bseg_result TYPE TABLE OF bseg.
DATA: ls_bseg_result TYPE bseg.
DATA: lt_fagl_fields TYPE fagl_t_field.

CLEAR lt_fagl_fields.
APPEND 'dmbtr' TO lt_fagl_fields.
APPEND 'wrbtr' TO lt_fagl_fields.

CLEAR lt_bseg_result.
CALL FUNCTION 'FAGL_GET_BSEG_FOR_ALL_ENTRIES'
  EXPORTING
    i_where_clause     = | bukrs EQ it_for_all_entries-bukrs AND | &&
                         | belnr EQ it_for_all_entries-belnr AND | &&
                         | gjahr EQ it_for_all_entries-gjahr|
    it_fieldlist       = lt_fagl_fields
    it_for_all_entries = lt_join_itab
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