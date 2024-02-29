Precheck são validações que você pode fazer na sua entidade assim que algum campo for modificado, como se fosse um "onBlur" do JavaScript

Modifique sua Behavior Definition e adicione
```abap
update (precheck);
```

Clique no aviso e crie o método na classe de implementação, um método precheck_update será criado


```abap
LOOP AT entities ASSINING FIELD-SYMBOL(<ls_entity>).
" 01 = valor foi atualizado / modificado
CHECK <ls_entity>-%control-Campo1 EQ '01' OR 
<ls_entity>-%control-Campo2 EQ '01'.

READ ENTITIES OF zi_customer IN LOCAL MODE
ENTITY Customer
FIELDS ( Campo1 Campo2 ) WITH VALUE #( ( %key = <ls_entity>-%key ) )
RESULT DATA(lt_cliente).

IF sy-subrc = 0.
READ TABLE lt_cliente ASSINING FIELD-SYMBOL(<ls_dbcliente>) INDEX 1.
  IF sy-subrc = 0.
    <ls_dbcliente>-Campo1 = COND #( WHEN <ls_customer>-%control-Campo1 EQ '01' THEN <ls_customer>-Campo1 ELSE <ls_dbcustomer>-Campo1 ).

    <ls_dbcliente>-Campo2 = COND #( WHEN <ls_customer>-%control-Campo2 EQ '01' THEN <ls_customer>-Campo2 ELSE <ls_dbcustomer>-Campo2 ).

    IF <ls_dbcustomer>-Campo1 < 10.
      IF <ls_dbcustomer>-Campo2 = 'ABC'.
        APPEND VALUE #( %tky = <ls_customer>-%tky ) TO failed-customer.
        APPEND VALUE #( %tky = <ls_customer>-%tky %msg = new_message_with_text( severity = if_abap_behv_message=>severity-error text = 'Valor inválido...' ) ) 
           TO reported-customer.
      ENDIF.
    ENDIF.

  ENDIF.
ENDIF.

" 00 = valor não foi modificado



ENDLOOP.
```
