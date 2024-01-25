* Acesse BOBX
* Escolha seu nó
* Abra a classe que determina o SOID
* Modifique o método /BOBF/IF_FRW_DETERMINATION~EXECUTE

![image](https://github.com/vcd94xt10z/sap/assets/1169971/444a3ec7-3ffd-4f65-8746-5cf281603b3a)

```abap
DATA: ls_message TYPE symsg.

eo_message = /bobf/cl_frw_factory=>get_message( ).

LOOP AT lt_soheader REFERENCE INTO DATA(lr_soheader) WHERE soid IS INITIAL.
    lr_soheader->soid = ld_soid.

    TRY.
      CALL METHOD io_modify->update
        EXPORTING
          iv_node = is_ctx-node_key
          iv_key =  lr_soheader->key
          is_data = lr_soheader
          it_changed_fields = VALUE #( ( zif_zbo_so_c=>sc_node_attribute-root-soid ) ).
    CATCH /bobf/cx_frw.
    ENDTRY.

    CLEAR ls_message.
    ls_message-msgid = 'RSIWS'.
    ls_message-msgno = '112'.
    ls_message-msgty = 'S'.
    ls_message-msgv1 = 'SO ID:'.
    ls_message-msgv2 = '123'.

    eo_message->add_message(
      is_msg  = ls_message
      iv_node = is_ctx-node_key
      iv_key  = lr_soheader->key
      iv_attribute = zif_zbo_so_c=>sc_node_attribute-root-soid
    ).

    ld_soid = ld_soid + 1.
ENDLOOP.
```

Ao cadastrar, as mensagens são exibidas   

![image](https://github.com/vcd94xt10z/sap/assets/1169971/e5012f69-cc60-409f-b4fb-2dbc6368b1ae)
