* Vamos criar a determinação para setar o OVID!
* Entre na transação BOBX
* Expanda Node elements > SEU_NO
* Pasta Determinations > Create
* Determination Name: Exemplo SET_OVID
* Determination Cat.: Persistent
* Class/interface: ZCL_BO_OVID_ROOT
* De duplo clique no nome da classe para criar
* Salve o que esta sendo feito
* Você será encaminhado para a SE24, onde a classe será criada já herdando de outra classe
* Modifique o método EXECUTE

```abap
method /BOBF/IF_FRW_DETERMINATION~EXECUTE.
  CLEAR et_failed_key.
  CLEAR eo_message.

  DATA: lt_soheader    TYPE STANDARD TABLE OF ZBO_SOHEADER.
  DATA: ld_soid        TYPE ZBO_SOHEADER-soid.

  io_read->retrieve(
    EXPORTING
      iv_node = is_ctx-node_key
      it_key  = it_key
    IMPORTING
      et_data = lt_soheader
  ).

  SELECT MAX( soid )
    FROM zbo_soheader
    INTO ld_soid.

  IF sy-subrc = 0.
    ld_soid = ld_soid + 1.
  ELSE.
    ld_soid = 1.
  ENDIF.

  LOOP AT lt_soheader REFERENCE INTO DATA(lr_soheader) WHERE soid IS INITIAL.
    lr_soheader->soid = ld_soid.

    TRY.
      CALL METHOD io_modify->update
        EXPORTING
          iv_node = is_ctx-node_key
          iv_key =  lr_soheader->db_key
          is_data = lr_soheader
          it_changed_fields = VALUE #( ( zif_zbo_so_c=>sc_node_attribute-root-soid ) ).
    CATCH /bobf/cx_frw.
    ENDTRY.

    ld_soid = ld_soid + 1.
  ENDLOOP.
endmethod.
```
* Save e ative a classe
* Voltando a BOBX, entre na abap Trigger Conditions
* Expanda a arvore e marque o nó ROOT e o flag Create, que contém o OVID que será determinado
* No nó Attribute Assigment, marque OVID
* Na aba Evalutation Timepoints, marque o flag Before Save
* Salve
* Menu Business Object > Check > Check & Correct
* Menu Business Object > Check > Check
* Clique no botão para gerar os objetos

# Testar
* Acesse a transação BOBT
* Selecione seu BO
* Teste o cadastro, deixando o campo SOID vazio, pois ele será gerado