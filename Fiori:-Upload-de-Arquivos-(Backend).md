### Dicionário
Crie uma tabela no banco de dados  

![image](https://github.com/user-attachments/assets/413aaf9a-99ec-497c-b89a-0e237f2bd0f1)

### SEGW
- Criar entity "File" com os campos do arquivo (Fileid [PK], Erdat, Erzet, Ernam, Filename, Filesize, Mimetype, Content)
- Marcar o flag "media" na entity
- Salve e gere os objetos

### Classe MPC_EXT
Redefinir o método DEFINE

```abap
 method DEFINE.
    DATA: obj_entity_type TYPE REF TO /iwbep/if_mgw_odata_entity_typ,
          obj_property    TYPE REF TO /iwbep/if_mgw_odata_property.

    super->define( ).
    obj_entity_type = model->get_entity_type( iv_entity_name = 'File' ).

    IF obj_entity_type IS BOUND.
      obj_property = obj_entity_type->get_property( iv_property_name = 'Fileid' ).
      obj_property->set_as_content_type( ).
    ENDIF.
  endmethod.
```

### Classe DPC_EXT - Métodos com STREAM

Criar arquivo, enviar o conteúdo do arquivo no corpo da requisição, o nome e mime no cabeçalho   
POST /sap/opu/odata/SAP/ZUPLOAD_SRV/FileSet   
Slug: Documento.pdf   
No GW Client, clique no "Add File" para inserir o arquivo na requisição   

```abap
method /IWBEP/IF_MGW_APPL_SRV_RUNTIME~CREATE_STREAM.
  DATA: ld_fileid  TYPE zupload-fileid.
  DATA: ls_file    TYPE zupload.

  DATA(lo_msg) = me->/iwbep/if_mgw_conv_srv_runtime~get_message_container( ).

  IF iv_slug = ''.
    lo_msg->add_message_text_only(
      EXPORTING
        iv_msg_type = 'E'
        iv_msg_text = 'Slug não informado no cabeçalho'
    ).

    RAISE EXCEPTION type /iwbep/cx_mgw_busi_exception
      EXPORTING
        message_container = lo_msg.
  ENDIF.

  CLEAR ld_fileid.

  SELECT MAX( fileid )
    INTO ld_fileid
    FROM zupload.

  CLEAR ls_file.
  ls_file-fileid   = ld_fileid + 1.
  ls_file-filename = iv_slug.
  ls_file-filesize = xstrlen( is_media_resource-value ).
  ls_file-erdat    = sy-datum.
  ls_file-erzet    = sy-uzeit.
  ls_file-ernam    = sy-uname.
  ls_file-mimetype = is_media_resource-mime_type.
  ls_file-content  = is_media_resource-value.
  INSERT zupload FROM ls_file.

  copy_data_to_ref(
    EXPORTING
      is_data = ls_file
    CHANGING
      cr_data = er_entity
  ).
endmethod.
```

Obter somente o conteúdo do arquivo   
GET /sap/opu/odata/SAP/ZUPLOAD_SRV/FileSet(5)/$value      
Observação: dependendo da versão do seu ambiente, pode ser o GET_STREAM ou READ_STREAM, teste e verifique qual funciona para você   

```abap
method /IWBEP/IF_MGW_CORE_SRV_RUNTIME~READ_STREAM.
  DATA: ls_zupload TYPE zupload.
  DATA: ls_key_tab TYPE /iwbep/s_mgw_name_value_pair.
  DATA: ls_header  TYPE ihttpnvp.
  DATA: ls_stream  TYPE ty_s_media_resource.

  DATA(lo_msg) = me->/iwbep/if_mgw_conv_srv_runtime~get_message_container( ).

  READ TABLE is_request_details-key_tab INTO ls_key_tab WITH KEY name = 'Fileid'.
  IF sy-subrc <> 0.
    lo_msg->add_message_text_only(
      EXPORTING
        iv_msg_type = 'E'
        iv_msg_text = 'Id não informado'
    ).

    RAISE EXCEPTION type /iwbep/cx_mgw_busi_exception
      EXPORTING
        message_container = lo_msg.
  ENDIF.

  " process
  CLEAR ls_zupload.

  SELECT SINGLE *
    INTO ls_zupload
    FROM zupload
   WHERE fileid = ls_key_tab-value.

  IF sy-subrc <> 0.
    lo_msg->add_message_text_only(
      EXPORTING
        iv_msg_type = 'E'
        iv_msg_text = 'Id não encontrado'
    ).

    RAISE EXCEPTION type /iwbep/cx_mgw_busi_exception
      EXPORTING
        message_container = lo_msg.
  ENDIF.

  " output
  CLEAR ls_header.
  ls_header-name = 'content-disposition'.
  ls_header-value = 'outline; filename="' && ls_zupload-filename && '.pdf"'.
  set_header( ls_header ).

  ls_stream-value     = ls_zupload-content.
  ls_stream-mime_type = ls_zupload-mimetype.

  copy_data_to_ref(
    exporting
      is_data = ls_stream
    changing
      cr_data = cr_stream
  ).
endmethod.
```

Atualiza o conteúdo do arquivo   
PUT /sap/opu/odata/SAP/ZUPLOAD_SRV/FileSet(5)/$value   
No GW Client, clique no "Add File" para inserir o arquivo na requisição    

```abap
method /IWBEP/IF_MGW_APPL_SRV_RUNTIME~UPDATE_STREAM.
  DATA: ls_zupload TYPE zupload.
  DATA: ls_key_tab TYPE /iwbep/s_mgw_name_value_pair.
  DATA: ls_header  TYPE ihttpnvp.
  DATA: ls_stream  TYPE ty_s_media_resource.

  DATA(lo_msg) = me->/iwbep/if_mgw_conv_srv_runtime~get_message_container( ).

  READ TABLE it_key_tab INTO ls_key_tab WITH KEY name = 'Fileid'.
  IF sy-subrc <> 0.
    lo_msg->add_message_text_only(
      EXPORTING
        iv_msg_type = 'E'
        iv_msg_text = 'Id não informado'
    ).

    RAISE EXCEPTION type /iwbep/cx_mgw_busi_exception
      EXPORTING
        message_container = lo_msg.
  ENDIF.

  " process
  CLEAR ls_zupload.

  SELECT SINGLE *
    INTO ls_zupload
    FROM zupload
   WHERE fileid = ls_key_tab-value.

  IF sy-subrc <> 0.
    lo_msg->add_message_text_only(
      EXPORTING
        iv_msg_type = 'E'
        iv_msg_text = 'Id não encontrado'
    ).

    RAISE EXCEPTION type /iwbep/cx_mgw_busi_exception
      EXPORTING
        message_container = lo_msg.
  ENDIF.

  ls_zupload-filesize = xstrlen( is_media_resource-value ).
  ls_zupload-mimetype = is_media_resource-mime_type.
  ls_zupload-content  = is_media_resource-value.
  MODIFY zupload FROM ls_zupload.
endmethod.
```

Deleta o conteúdo do arquivo   
DELETE /sap/opu/odata/SAP/ZUPLOAD_SRV/FileSet(5)/$value   

```abap
method /IWBEP/IF_MGW_APPL_SRV_RUNTIME~DELETE_STREAM.
  DATA: ls_key_tab LIKE LINE OF it_key_tab.

  DATA(lo_msg) = me->/iwbep/if_mgw_conv_srv_runtime~get_message_container( ).

  READ TABLE it_key_tab INTO ls_key_tab WITH KEY name = 'Fileid'.
  IF sy-subrc <> 0.
    lo_msg->add_message_text_only(
      EXPORTING
        iv_msg_type = 'E'
        iv_msg_text = 'Id não informado'
    ).

    RAISE EXCEPTION type /iwbep/cx_mgw_busi_exception
      EXPORTING
        message_container = lo_msg.
  ENDIF.

  SELECT COUNT(*)
    FROM zupload
   WHERE fileid = ls_key_tab-value.

  IF sy-subrc <> 0.
    lo_msg->add_message_text_only(
      EXPORTING
        iv_msg_type = 'E'
        iv_msg_text = 'Id não encontrado'
    ).

    RAISE EXCEPTION type /iwbep/cx_mgw_busi_exception
      EXPORTING
        message_container = lo_msg.
  ENDIF.

  DELETE FROM zupload
   WHERE fileid = ls_key_tab-value.
endmethod.
```

### Classe DPC_EXT - Métodos sem STREAM

Obter os dados de um arquivo só   
GET /sap/opu/odata/SAP/ZUPLOAD_SRV/FileSet(5)   

```abap
method FILESET_GET_ENTITY.
  DATA: ls_zupload TYPE zupload.
  DATA: ls_key_tab LIKE LINE OF it_key_tab.

  DATA(lo_msg) = me->/iwbep/if_mgw_conv_srv_runtime~get_message_container( ).

  READ TABLE it_key_tab INTO ls_key_tab WITH KEY name = 'Fileid'.
  IF sy-subrc <> 0.
    lo_msg->add_message_text_only(
      EXPORTING
        iv_msg_type = 'E'
        iv_msg_text = 'Id não informado'
    ).

    RAISE EXCEPTION type /iwbep/cx_mgw_busi_exception
      EXPORTING
        message_container = lo_msg.
  ENDIF.

  SELECT SINGLE *
    INTO ls_zupload
    FROM zupload
   WHERE fileid = ls_key_tab-value.

  IF sy-subrc <> 0.
    lo_msg->add_message_text_only(
      EXPORTING
        iv_msg_type = 'E'
        iv_msg_text = 'Id não encontrado'
    ).

    RAISE EXCEPTION type /iwbep/cx_mgw_busi_exception
      EXPORTING
        message_container = lo_msg.
  ENDIF.

  MOVE-CORRESPONDING ls_zupload TO er_entity.
endmethod.
```

Lista todas as entidades   
GET /sap/opu/odata/SAP/ZUPLOAD_SRV/FileSet   

```abap
method FILESET_GET_ENTITYSET.
  DATA: lt_zupload   TYPE STANDARD TABLE OF zupload.
  DATA: ls_zupload   TYPE zupload.
  DATA: ls_entityset LIKE LINE OF et_entityset.

  DATA(lo_msg) = me->/iwbep/if_mgw_conv_srv_runtime~get_message_container( ).

  CLEAR lt_zupload.

  SELECT *
    INTO TABLE lt_zupload
    FROM zupload.

  LOOP AT lt_zupload INTO ls_zupload.
    MOVE-CORRESPONDING ls_zupload TO ls_entityset.
    APPEND ls_entityset TO et_entityset.
  ENDLOOP.
endmethod.
```

Deleta um arquivo   
DELETE /sap/opu/odata/SAP/ZUPLOAD_SRV/FileSet(5)     

```abap
method FILESET_DELETE_ENTITY.
  DATA: ls_key_tab LIKE LINE OF it_key_tab.

  DATA(lo_msg) = me->/iwbep/if_mgw_conv_srv_runtime~get_message_container( ).

  READ TABLE it_key_tab INTO ls_key_tab WITH KEY name = 'Fileid'.
  IF sy-subrc <> 0.
    lo_msg->add_message_text_only(
      EXPORTING
        iv_msg_type = 'E'
        iv_msg_text = 'Id não informado'
    ).

    RAISE EXCEPTION type /iwbep/cx_mgw_busi_exception
      EXPORTING
        message_container = lo_msg.
  ENDIF.

  SELECT COUNT(*)
    FROM zupload
   WHERE fileid = ls_key_tab-value.

  IF sy-subrc <> 0.
    lo_msg->add_message_text_only(
      EXPORTING
        iv_msg_type = 'E'
        iv_msg_text = 'Id não encontrado'
    ).

    RAISE EXCEPTION type /iwbep/cx_mgw_busi_exception
      EXPORTING
        message_container = lo_msg.
  ENDIF.

  DELETE FROM zupload
   WHERE fileid = ls_key_tab-value.
endmethod.
```

Atualiza um arquivo   
PUT /sap/opu/odata/SAP/ZUPLOAD_SRV/FileSet(5)    

```abap
method FILESET_UPDATE_ENTITY.
  DATA: ls_zupload TYPE zupload.
  DATA: ls_key_tab LIKE LINE OF it_key_tab.

  DATA(lo_msg) = me->/iwbep/if_mgw_conv_srv_runtime~get_message_container( ).

  READ TABLE it_key_tab INTO ls_key_tab WITH KEY name = 'Fileid'.
  IF sy-subrc <> 0.
    lo_msg->add_message_text_only(
      EXPORTING
        iv_msg_type = 'E'
        iv_msg_text = 'Id não informado'
    ).

    RAISE EXCEPTION type /iwbep/cx_mgw_busi_exception
      EXPORTING
        message_container = lo_msg.
  ENDIF.

  SELECT SINGLE *
    INTO ls_zupload
    FROM zupload
   WHERE fileid = ls_key_tab-value.

  IF sy-subrc <> 0.
    lo_msg->add_message_text_only(
      EXPORTING
        iv_msg_type = 'E'
        iv_msg_text = 'Id não encontrado'
    ).

    RAISE EXCEPTION type /iwbep/cx_mgw_busi_exception
      EXPORTING
        message_container = lo_msg.
  ENDIF.

  io_data_provider->read_entry_data(
    IMPORTING
      es_data = er_entity
  ).

  ls_zupload-filename = er_entity-filename.
  MODIFY zupload FROM ls_zupload.
endmethod.
```

Não é necessário implementar os métodos abaixo:
* CREATE_ENTITY: Para criar um arquivo, o método CREATE_STREAM será usado