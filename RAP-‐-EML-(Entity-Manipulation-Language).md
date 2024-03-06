Operação de leitura
```abap
READ ENTITIES OF ZI_log_p001 IN LOCAL MODE
     ENTITY Log
     FIELDS ( Hora ) WITH CORRESPONDING #( keys )
     RESULT DATA(lt_log).
```

Operação de Criação
```abap
DATA: lt_header TYPE TABLE FOR CREATE zi_zso_header_001.
DATA: ls_header LIKE LINE OF lt_header.

CLEAR ls_header.

" passar o CID é obrigatório para funcionar
ls_header-%cid = '3'.

" preencha os dados
ls_header-Erdat        = sy-datum.
ls_header-Customerid   = 1.
ls_header-Customername = 'TESTE'.

" é obrigatório habilitar os campos para funcionar
ls_header-%control-Erdat        = if_abap_behv=>mk-on.
ls_header-%control-Customerid   = if_abap_behv=>mk-on.
ls_header-%control-Customername = if_abap_behv=>mk-on.

APPEND ls_header TO lt_header.

MODIFY ENTITIES OF zi_zso_header_001
ENTITY Header
CREATE FROM lt_header
MAPPED DATA(ls_mapped)
FAILED DATA(ls_failed)
REPORTED DATA(ls_reported).

IF ls_failed IS NOT INITIAL.
  CALL METHOD out->write
	EXPORTING
	  data = ls_failed
	  name = 'Failed'.
ELSE.
  COMMIT ENTITIES.
ENDIF.
```

Operação de modificação
```abap
MODIFY ENTITIES OF zi_log_p001 IN LOCAL MODE
      ENTITY Log
      UPDATE
      FIELDS ( Hora ) WITH VALUE #( ( %tky = ls_log-%tky Hora = sy-uzeit ) ).
```

Operação de remoção
```abap
```