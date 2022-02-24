```abap
method ONACTIONSALVAR_CLIENTE.
*
* Autor Vinicius
* Desde 24/02/2022
* Método para inserir/atualizar cliente
*
  DATA: lo_node           TYPE REF TO if_wd_context_node,
        lo_element        TYPE REF TO if_wd_context_element.

  DATA lo_api_controller  TYPE REF TO if_wd_view_controller.

  DATA lo_message_manager TYPE REF TO if_wd_message_manager.
  DATA lt_attributes      TYPE string_table.

  DATA: ls_zkna1          TYPE zkna1.

  " inicialização
  lo_api_controller = wd_this->wd_get_api( ).

  CALL METHOD lo_api_controller->get_message_manager
    RECEIVING
      message_manager = lo_message_manager.

  " obtendo elemento
  lo_node    = wd_context->get_child_node( wd_this->wdctx_rootnode ).
  lo_element = lo_node->get_element( 1 ).

  " obtendo atributos
  CLEAR ls_zkna1.
  lo_element->get_attribute( EXPORTING name = 'KUNNR' IMPORTING value = ls_zkna1-kunnr ).
  lo_element->get_attribute( EXPORTING name = 'NAME'  IMPORTING value = ls_zkna1-name  ).

  " validações
  CLEAR lt_attributes.

  IF ls_zkna1-kunnr IS INITIAL.
    APPEND 'KUNNR' TO lt_attributes.
  ENDIF.

  IF lines( lt_attributes ) > 0.
    CALL METHOD lo_message_manager->report_element_error_message
      EXPORTING
        message_text = 'Preencha os campos corretamente'
        element      = lo_element
        attributes   = lt_attributes.

    RETURN.
  ENDIF.

  " salvando
  MODIFY zkna1 FROM ls_zkna1.
  IF sy-subrc <> 0.
    lo_message_manager->raise_error_message(
      exporting
        message_text = 'Erro ao salvar cliente'
    ).

    RETURN.
  ENDIF.

  lo_message_manager->report_success(
    exporting
      message_text = 'Cliente cadastrado com sucesso'
  ).

  " direcionando o usuário para a main senão ele fica parado na mesma tela
  wd_this->fire_to_main_plg( ).
endmethod.
```