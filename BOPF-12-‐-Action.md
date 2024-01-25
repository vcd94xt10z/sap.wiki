* Acesse a BOBX e carregue seu nó
* Crie uma nova ação no nó ROOT
* Action name: SET_STATUS_CONFIRMADO
* Action cardinaliry: Multiple Node Instances
* Implementing Class: ZCL_SO_STATUS_SET
* Exporting parameter: No exporting parameter
* Salve
* Dê duplo clique na classe para criar
* Modifique o método Execute

![image](https://github.com/vcd94xt10z/sap/assets/1169971/2730b271-8c26-40b0-af29-d9de11f8bef7)


```abap
method /BOBF/IF_FRW_ACTION~EXECUTE.
  DATA: lt_req_attribute TYPE /bobf/t_frw_name.
  DATA: lt_soheader_root TYPE zbo_soheader_ctt.

  CLEAR et_failed_key.
  CLEAR eo_message.
  CLEAR et_data.
  CLEAR ev_static_action_failed.

  INSERT zif_zbo_so_c=>sc_node_attribute-root-status
    INTO TABLE lt_req_attribute.

  io_read->retrieve(
    EXPORTING
      iv_node = ZIF_ZBO_SO_C=>sc_node-root
      it_key = it_key
      iv_fill_data = abap_true
      it_requested_attributes = lt_req_attribute
    IMPORTING
      et_data = lt_soheader_root
  ).

  LOOP AT lt_soheader_root REFERENCE INTO DATA(lr_soheader_root).
    CASE is_ctx-act_key.
      WHEN ZIF_ZBO_SO_C=>sc_action-root-set_status_finalizado.
        lr_soheader_root->status = 'F'.
      WHEN ZIF_ZBO_SO_C=>sc_action-root-set_status_confirmado.
        lr_soheader_root->status = 'C'.
    ENDCASE.

    io_modify->update(
      iv_node = is_ctx-node_key
      iv_key  = lr_soheader_root->key
      is_data = lr_soheader_root
      it_changed_fields = lt_req_attribute
  ).
  ENDLOOP.
endmethod.
```

* Salve e ative tudo
* Volte na BOBX, selecione seu nó
* Menu Business Object > Check > Check & Correct
* Menu Business Object > Check > Check
* Clique no botão para gerar os objetos

* Transação BOBT
* Selecione o nó
* Abra a pasta > By Query > SELECT_ALL
* Duplo clique em uma das linhas
* Procure o ícone de ações e escolha "SET_STATUS_CONFIRMADO"
* Dessa forma, o código da classe será chamado e o status será modificado

* Acesse a transação BOBX
* Para não deixar o campo status em aberto para digitação, você pode deixa-lo como somente leitura e desabilitado nas propriedades estáticas.
* Após modificar, salve
* Faça as verificações e gere os objetos 

Você pode usar a mesma classe da ação para ações diferentes, dentro do método EXECUTE, você consegue saber de qual ação esta vindo.