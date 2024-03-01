No seu Behavior Definition

```abap
authorization master ( global, instance );

action ( features : instance, authorization: update ) setCampo result[1] $self;
```

Clique no aviso para criar o método get_instance_authorization

```abap
DATA: update_request TYPE abap_bool.
DATA: updated_granted TYPE abap_bool.

READ ENTITIES OF zi_cliente IN LOCAL MODE
FIELDS ( Status ) WITH CORRESPONDING #( keys )
RESULT DATA(lt_cliente)
FAILED failed.

CHECK lt_cliente IS NOT INITIAL.

update_requested = COND #( WHEN requested_authorizations-%update = if_abap_behv=>mk-on OR requested_authorizations-%action-Edit = if_abap_behv=>mk-on THEN abap_true ELSE abap_false ).

LOOP AT lt_cliente ASSIGNING FIELD-SYMBOL(<ls_cliente>).
  IF <ls_cliente>-Status = abap_false.
    IF update_requested = abap_true.
      update_grandted = abap_true. // verifica aqui se tem ou não permissão
      IF updated_granded = abap_false.
        APPEND VALUE #( %tky = <ls_cliente>-%tky ) TO failed-cliente.
        APPEND VALUE #( %tky = keys[ 1 ]-%tky %msg = new_message_with_text ( severity = if_abap_behv=>severity-error text = 'Sem autorização para atualizar o status' ) ) TO reported-cliente.
      ENDIF.
    ENDIF.
  ENDIF.
ENDLOOP.
```