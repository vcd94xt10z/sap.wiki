* Entre na BOBX
* Crie uma Consistency Validation no nó ROOT, confirme imagens

![image](https://github.com/vcd94xt10z/sap/assets/1169971/a1d0b67d-a918-4c4e-ba9d-adfc13d7fe3e)

![image](https://github.com/vcd94xt10z/sap/assets/1169971/d89bea1a-fc67-4eab-b9ae-066ba96e8034)

* Salve

* Dê duplo clique na classe da validação
* Modifique o método execute

```abap
method /BOBF/IF_FRW_VALIDATION~EXECUTE.
  CLEAR eo_message.
  CLEAR et_failed_key.

  DATA: lt_data    TYPE zbo_soheader_ctt.
  DATA: ls_message TYPE symsg.

  io_read->retrieve(
    EXPORTING
      iv_node                 = is_ctx-node_key
      it_key                  = it_key
      iv_fill_data            = abap_true
      it_requested_attributes = VALUE #(
        ( zif_zbo_so_c=>sc_node_attribute-root-customerid )
        ( zif_zbo_so_c=>sc_node_attribute-root-status )
      )
    IMPORTING
      et_data                 = lt_data
  ).

  eo_message = /bobf/cl_frw_factory=>get_message( ).

  LOOP AT lt_data INTO DATA(ls_data).
    IF ls_data-customerid = ''.
      CLEAR ls_message.
      ls_message-msgid = 'ACM'.
      ls_message-msgno = 001.
      ls_message-msgty = 'E'.
      ls_message-msgv1 = 'Cliente vazio'.

      eo_message->add_message(
        EXPORTING
          is_msg       = ls_message
          iv_node      = is_ctx-node_key
          iv_key       = ls_data-key
          iv_attribute = zif_zbo_so_c=>sc_node_attribute-root-customerid
      ).

      INSERT VALUE #( key = ls_data-key ) INTO TABLE et_failed_key.
    ENDIF.

    IF ls_data-status <> '' AND NOT ( ls_data-status = '1' OR ls_data-status = '2' OR ls_data-status = '3' ).
      CLEAR ls_message.
      ls_message-msgid = 'ACM'.
      ls_message-msgno = 001.
      ls_message-msgty = 'E'.
      ls_message-msgv1 = 'Status inválido'.

      eo_message->add_message(
        EXPORTING
          is_msg       = ls_message
          iv_node      = is_ctx-node_key
          iv_key       = ls_data-key
          iv_attribute = zif_zbo_so_c=>sc_node_attribute-root-status
      ).

      INSERT VALUE #( key = ls_data-key ) INTO TABLE et_failed_key.
    ENDIF.
  ENDLOOP.
endmethod.
```
* Salve e ative a classe
* Na BOBX, salve e gere os objetos

* Entre na BOBT
* Tente cadastrar um pedido sem cliente ou com status inválido, verifique se vai impedir o cadastro
* O sistema ainda esta permitindo cadastrar dados inválidos. Para resolver, crie um grupo de consistência

* Volte na BOBX
* Crie um grupo de consistência conforme imagem

![image](https://github.com/vcd94xt10z/sap/assets/1169971/7cc929a9-ea15-4923-b42b-287747ca5c57)

![image](https://github.com/vcd94xt10z/sap/assets/1169971/b4f2ca5b-f94c-490e-8402-1a5cef2f8367)

* Salve e gere os objetos
* Teste novamente e verifique se a validação esta funcionando agora