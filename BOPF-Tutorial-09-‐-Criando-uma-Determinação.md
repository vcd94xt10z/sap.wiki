* Entre na BOBX, no nó ROOT, crie a Determinação conforme figuras

![image](https://github.com/vcd94xt10z/sap/assets/1169971/7dea630e-2d50-4b0f-8f8f-4f27095309eb)

![image](https://github.com/vcd94xt10z/sap/assets/1169971/0c0f6c5c-bb5f-47d5-908a-bdf6118b2e28)

![image](https://github.com/vcd94xt10z/sap/assets/1169971/f0074529-67ee-491c-ae55-adcf4a49578e)

* Salve
* Na primeira aba, dê duplo clique no nome da classe para criar
* Modifique o método execute

```abap
method /BOBF/IF_FRW_DETERMINATION~EXECUTE.
  CLEAR et_failed_key.
  CLEAR eo_message.

  DATA: lt_data  TYPE zbo_soheader_ctt.
  DATA: ld_id    TYPE zbo_soheader-soid.

  io_read->retrieve(
    EXPORTING
      iv_node = is_ctx-node_key
      it_key  = it_key
    IMPORTING
      et_data = lt_data
  ).

  SELECT MAX( soid )
    FROM zbo_soheader
    INTO ld_id.

  ld_id = ld_id + 1.

  LOOP AT lt_data REFERENCE INTO DATA(lr_data) WHERE soid = 0.
    lr_data->soid  = ld_id.
    lr_data->erdat = sy-datum.
    lr_data->erzet = sy-uzeit.

    TRY.
      CALL METHOD io_modify->update
        EXPORTING
          iv_node = is_ctx-node_key
          iv_key =  lr_data->key
          is_data = lr_data
          it_changed_fields = VALUE #(
            ( zif_zbo_so_c=>sc_node_attribute-root-soid )
            ( zif_zbo_so_c=>sc_node_attribute-root-erdat )
            ( zif_zbo_so_c=>sc_node_attribute-root-erzet )
          ).
    CATCH /bobf/cx_frw.
    ENDTRY.

    ld_id = ld_id + 1.
  ENDLOOP.
endmethod.
```

* Salve e ative a classe
* Volte na BOBX, salve e gere os objetos novamente

* Entre na BOBT
* Cadastre um objeto sem informar os campos soid, erdat e erzet
* Verifique se os campos foram gerados após salvar

* Para não deixar o soid no ITEM vazio, vamos preenche-lo por meio de uma determinação no ITEM
* Crie uma determinação no item conforme imagem

![image](https://github.com/vcd94xt10z/sap/assets/1169971/9610b541-1dd0-46a3-bead-2efa163666f0)

![image](https://github.com/vcd94xt10z/sap/assets/1169971/8fe1ee55-710c-442d-808a-d24f56fdc426)

![image](https://github.com/vcd94xt10z/sap/assets/1169971/70bb0ff7-066b-4795-a93d-de6ef498e4c9)

* Salve
* Duplo clique na classe
* Modifique o método execute

```abap
method /BOBF/IF_FRW_DETERMINATION~EXECUTE.
  DATA: lt_data  TYPE zbo_soheader_ctt.
  DATA: lt_item  TYPE zbo_soitem_ctt.
  DATA: ld_id    TYPE int4.

  io_read->retrieve(
    EXPORTING
      iv_node = is_ctx-node_key
      it_key  = it_key
    IMPORTING
      et_data = lt_item
  ).

  io_read->retrieve_by_association(
    EXPORTING
      iv_node        = is_ctx-node_key
      it_key         = it_key
      iv_association = zif_zbo_so_c=>sc_association-item-to_root
      iv_fill_data   = abap_true
    IMPORTING
      et_data        = lt_data
  ).

  READ TABLE lt_data REFERENCE INTO DATA(lr_data) INDEX 1.
  ld_id = lr_data->soid.

  LOOP AT lt_item REFERENCE INTO DATA(lr_item) WHERE soid = 0.
    lr_item->soid  = ld_id.

    TRY.
      CALL METHOD io_modify->update
        EXPORTING
          iv_node = is_ctx-node_key
          iv_key =  lr_item->key
          is_data = lr_item
          it_changed_fields = VALUE #(
            ( zif_zbo_so_c=>sc_node_attribute-item-soid )
          ).
    CATCH /bobf/cx_frw.
    ENDTRY.
  ENDLOOP.
endmethod.
```
* Salve e ative a classe
* Na BOBX, save e gere os objetos novamente
* Teste na BOBT se os IDs estão sendo preenchidos no item