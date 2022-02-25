**View LIST**
1. Crie um botão "Editar"
2. Defina a ação para o botão e coloque o seguinte código

```abap
method ONACTIONEDITAR_CLIENTE.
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

  wd_this->fire_to_form_plg(
      id_kunnr = ls_customer-kunnr
  ).
endmethod.
```

3. Crie um Outbound Plugin apontando para a VIEW FORM

![image](https://user-images.githubusercontent.com/1169971/155729754-5dc0f7ab-6841-427c-90ad-4684d92f0408.png)

4. O plugin deve ter um parâmetro opcional ID_KUNNR

**View FORM**
1. Crie um Inbound Plug com um parâmetro opcional ID_KUNNR

![image](https://user-images.githubusercontent.com/1169971/155730074-0da289fe-2d07-4c30-b215-edcfaa648e35.png)

2. Preencha o método HANDLESCREEN com o seguinte código

```abap
method HANDLESCREEN.
*
* Autor Vinicius
* Desde 25/02/22
*
  DATA lo_nd_cust  TYPE REF TO if_wd_context_node.
  DATA lo_el_cust  TYPE REF TO if_wd_context_element.
  DATA ls_customer TYPE wd_this->element_rootnode.

  lo_nd_cust = wd_context->get_child_node( name = 'ROOTNODE' ).
  lo_el_cust = lo_nd_cust->get_element( ).

  SELECT SINGLE *
    INTO CORRESPONDING FIELDS OF ls_customer
    FROM zkna1
   WHERE kunnr = id_kunnr.

  lo_el_cust->set_static_attributes(
      static_attributes = ls_customer
  ).
endmethod.
```

3. Ao entrar na tela, os campos já estarão preenchidos.

