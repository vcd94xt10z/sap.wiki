* Acesse a BOBX e carregue seu nó
* Crie uma validação no nó ROOT
* Validation name: valid_name
* Implementing Class: ZCL_SO_STATUS_CHECK
* Salve

![image](https://github.com/vcd94xt10z/sap/assets/1169971/82c11981-42aa-4785-b9d1-db37d63492c6)

![image](https://github.com/vcd94xt10z/sap/assets/1169971/f8ee9d22-e94c-4d8c-8ef7-c2b614a0bfa7)

* Dê duplo clique na classe para criar
* Modifique o método Execute

```abap
method /BOBF/IF_FRW_VALIDATION~EXECUTE.
  CLEAR eo_message.
  CLEAR et_failed_key.

  DATA: lt_soheader_root TYPE zbo_soheader_ctt.
  DATA: ls_message TYPE symsg.

  io_read->retrieve(
    EXPORTING
      iv_node                 = is_ctx-node_key
      it_key                  = it_key
      iv_fill_data            = abap_true        " Data element for domain BOOLE: TRUE (='X') and FALSE (=' ')
      it_requested_attributes = VALUE #( ( ZIF_ZBO_SO_C=>sc_node_attribute-root-status ) )
    IMPORTING
      et_data                 = lt_soheader_root
  ).

  eo_message = /bobf/cl_frw_factory=>get_message( ).

  ls_message-msgid = 'FB'.
  ls_message-msgno = 420.
  ls_message-msgty = 'E'.

  LOOP AT lt_soheader_root INTO DATA(ls_soheader_root) WHERE status IS NOT INITIAL.
    CLEAR ls_message-msgv1.

    IF ls_soheader_root-status = 'F'.
      ls_message-msgv1 = 'Ordem já finalizada'.

      eo_message->add_message(
        EXPORTING
          is_msg       = ls_message
          iv_node      = is_ctx-node_key
          iv_key       = ls_soheader_root-key
          iv_attribute = ZIF_ZBO_SO_C=>sc_node_attribute-root-status
      ).

      INSERT VALUE #( key = ls_soheader_root-key ) INTO TABLE et_failed_key.
    ENDIF.
  ENDLOOP.
endmethod.
```

* Salve e ative tudo
* Volte na BOBX, selecione seu nó
* Menu Business Object > Check > Check & Correct
* Menu Business Object > Check > Check
* Clique no botão para gerar os objetos
* Teste tentando setar o status finalizado para uma ordem já finalizada