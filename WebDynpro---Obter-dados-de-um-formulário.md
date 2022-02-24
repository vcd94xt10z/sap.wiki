```abap
method ONACTIONSALVAR_CLIENTE.
  DATA: lo_node    TYPE REF TO if_wd_context_node,
        lo_element TYPE REF TO IF_WD_CONTEXT_ELEMENT.

  DATA: ls_zkna1 TYPE zkna1.

  wd_this->fire_to_main_plg( ).

  lo_node    = wd_context->get_child_node( wd_this->wdctx_rootnode ).
  lo_element = lo_node->get_element( 1 ).

  CLEAR ls_zkna1.
  lo_element->get_attribute( EXPORTING name = 'KUNNR' IMPORTING value = ls_zkna1-kunnr ).
  lo_element->get_attribute( EXPORTING name = 'NAME'  IMPORTING value = ls_zkna1-name  ).

  IF ls_zkna1-kunnr IS NOT INITIAL.
    MODIFY zkna1 FROM ls_zkna1.
  ENDIF.
endmethod.
```