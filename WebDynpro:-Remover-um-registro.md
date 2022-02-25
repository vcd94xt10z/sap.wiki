```abap
method ONACTIONDELETAR_CLIENTE .
*
* Autor Vinicius
* Desde 25/02/2022
*
  DATA lt_zkna1           TYPE STANDARD TABLE OF zkna1.

  DATA ls_customer        TYPE wd_this->element_customers.
  DATA lo_nd_cust         TYPE REF TO if_wd_context_node.
  DATA lo_el_cust         TYPE REF TO if_wd_context_element.

  DATA lo_api_controller  TYPE REF TO if_wd_view_controller.
  DATA lo_message_manager TYPE REF TO if_wd_message_manager.

  " inicialização
  lo_api_controller = wd_this->wd_get_api( ).

  CALL METHOD lo_api_controller->get_message_manager
    RECEIVING
      message_manager = lo_message_manager.

  " obtem o elemento selecionado
  lo_nd_cust = wd_context->get_child_node( name = 'CUSTOMERS' ).
  lo_el_cust = lo_nd_cust->get_element( ).

  " obtem os atributos do cliente
  lo_el_cust->get_static_attributes(
    IMPORTING
      static_attributes = ls_customer ).

  " deletando do banco
  DELETE zkna1 FROM ls_customer.
  IF sy-subrc <> 0.
    lo_message_manager->raise_error_message(
      exporting
        message_text = 'Erro ao remover cliente'
    ).

    RETURN.
  ENDIF.

  lo_message_manager->report_success(
    exporting
      message_text = 'Cliente removido com sucesso'
  ).

  " recarregando dados
  CLEAR lt_zkna1.

  SELECT *
    FROM zkna1
    INTO TABLE lt_zkna1.

  lo_nd_cust->bind_table( lt_zkna1 ).
endmethod.
```