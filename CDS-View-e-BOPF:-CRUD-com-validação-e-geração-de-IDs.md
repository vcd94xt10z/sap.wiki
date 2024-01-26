### 1 - Crie uma tabela

```abap
@EndUserText.label : 'Cliente'
@AbapCatalog.enhancementCategory : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #ALLOWED
define table zcliente2 {
  key mandt      : abap.clnt not null;
  key clienteid  : abap.int4 not null;
  nome           : abap.char(120);
  limite_credito : abap.dec(18,2);
}
```

###  2 - Crie uma CDS View
```abap
@AbapCatalog.sqlViewName: 'ZV_CLIENTE2'
@AbapCatalog.compiler.compareFilter: true
@AbapCatalog.preserveKey: true
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Cliente'
@Metadata.allowExtensions: true
@ObjectModel.modelCategory: #BUSINESS_OBJECT
@ObjectModel.compositionRoot: true
@ObjectModel.transactionalProcessingEnabled: true
@ObjectModel.createEnabled: true
@ObjectModel.deleteEnabled: true
@ObjectModel.updateEnabled: true
@ObjectModel.writeActivePersistence: 'ZCLIENTE2'
@ObjectModel.semanticKey: [ 'clienteid' ]
@ObjectModel.alternativeKey: [ 'clienteid' ]
@OData.publish: true
define view ZDD_CLIENTE2 as 
select from zcliente2
{
     key clienteid as Clienteid,
    nome as Nome
}
```

Documentação oficial das anotações   
https://help.sap.com/docs/ABAP_PLATFORM_BW4HANA/cc0c305d2fab47bd808adcad3ca7ee9d/896496ecfe4f4f8b857c6d93d4489841.html

### 3 - Crie um serviço oData
* Entre na transação /n/IWFND/MAINT_SERVICE
* Clique no botão "Add Service"
* Informe no campo "System Alias" LOCAL e clique no botão "Get Services"
* Selecione a linha correspondente ao seu serviço "ZDD_CLIENTE2_CDS" e clique no botão "Add Selected Services"
* Informe o pacote e confirme

### 4 - Crie uma validação
* Entre na transação BOBX
* Clique na pasta "Open Business Object" e informe o nome do BO "ZDD_CLIENTE2"
* Entre no modo modificação clicando no lápis
* Entre no nó Node Elements > ZDD_CLIENTE2 > Validations
* Clique com o direito em Validations > Create Validation > Consistency Validation
* Preencha os campos conforme imagem

![image](https://github.com/vcd94xt10z/sap/assets/1169971/ab5f362d-95a5-444a-b893-ca117bb28373)  
![image](https://github.com/vcd94xt10z/sap/assets/1169971/d361d787-b36c-478a-9167-56888dc174c4)  

* Salve
* Dê duplo clique em cima do nome da classe de validação para criar
* Modifique o método /BOBF/IF_FRW_VALIDATION~EXECUTE

```abap
method /BOBF/IF_FRW_VALIDATION~EXECUTE.
  CLEAR eo_message.
  CLEAR et_failed_key.

  DATA: lt_data    TYPE ztddcliente2.
  DATA: ls_message TYPE symsg.

  io_read->retrieve(
    EXPORTING
      iv_node                 = is_ctx-node_key
      it_key                  = it_key
      iv_fill_data            = abap_true        " Data element for domain BOOLE: TRUE (='X') and FALSE (=' ')
      it_requested_attributes = VALUE #( ( ZIF_DD_CLIENTE2_C=>sc_node_attribute-zdd_cliente2-nome ) )
    IMPORTING
      et_data                 = lt_data
  ).

  eo_message = /bobf/cl_frw_factory=>get_message( ).

  ls_message-msgid = 'FB'.
  ls_message-msgno = 420.
  ls_message-msgty = 'E'.

  LOOP AT lt_data INTO DATA(ls_data).
    IF ls_data-nome = ''.
      CLEAR ls_message-msgv1.

      ls_message-msgv1 = 'Nome vazio'.

      eo_message->add_message(
        EXPORTING
          is_msg       = ls_message
          iv_node      = is_ctx-node_key
          iv_key       = ls_data-key
          iv_attribute = ZIF_DD_CLIENTE2_C=>sc_node_attribute-zdd_cliente2-nome
      ).

      INSERT VALUE #( key = ls_data-key ) INTO TABLE et_failed_key.
    ENDIF.
  ENDLOOP.
endmethod.
```
* Salve o método e ative tudo

### 5 - Crie uma determination
* Entre na transação BOBX
* Clique na pasta "Open Business Object" e informe o nome do BO "ZDD_CLIENTE2"
* Entre no modo modificação clicando no lápis
* Entre no nó Node Elements > ZDD_CLIENTE2 > Determinations
* Clique com o direito em Determinations > Create Determinations
* Preencha os campos conforme imagem

![image](https://github.com/vcd94xt10z/sap/assets/1169971/73d6d46a-1ad8-48fd-844f-4fe8d67b1e74)  
![image](https://github.com/vcd94xt10z/sap/assets/1169971/af2a308f-6f38-4336-baae-fd1fc46c6226)  
![image](https://github.com/vcd94xt10z/sap/assets/1169971/d76898ec-b8a2-41a5-b19f-b627572f21fb)  

* Salve
* Dê duplo clique em cima do nome da classe da determination para criar
* Modifique o método /BOBF/IF_FRW_DETERMINATION~EXECUTE

```abap
method /BOBF/IF_FRW_DETERMINATION~EXECUTE.
  CLEAR et_failed_key.
  CLEAR eo_message.

  DATA: lt_data  TYPE ztddcliente2.
  DATA: ld_id    TYPE zsddcliente2_d-clienteid.

  io_read->retrieve(
    EXPORTING
      iv_node = is_ctx-node_key
      it_key  = it_key
    IMPORTING
      et_data = lt_data
  ).

  SELECT MAX( clienteid )
    FROM zcliente2
    INTO ld_id.

  IF sy-subrc = 0.
    ld_id = ld_id + 1.
  ELSE.
    ld_id = 1.
  ENDIF.

  LOOP AT lt_data REFERENCE INTO DATA(lr_data) WHERE clienteid = 0.
    lr_data->clienteid = ld_id.

    TRY.
      CALL METHOD io_modify->update
        EXPORTING
          iv_node = is_ctx-node_key
          iv_key =  lr_data->key
          is_data = lr_data
          it_changed_fields = VALUE #( ( ZIF_DD_CLIENTE2_C=>sc_node_attribute-zdd_cliente2-clienteid ) ).
    CATCH /bobf/cx_frw.
    ENDTRY.

    ld_id = ld_id + 1.
  ENDLOOP.
endmethod.
```
* Salve o método e ative tudo

### 6 - Verifique e ative os objetos BOPF
* Entre na transação BOBX
* Clique na pasta "Open Business Object" e informe o nome do BO "ZDD_CLIENTE2"
* Entre no modo modificação clicando no lápis
* Menu Business Object > Check > Check & Correct
* Menu Business Object > Check > Check
* Menu Business Object > Check & Generate
* Pronto, objetos gerados

### 7 - Teste
* Entre na transação /n/IWFND/GW_CLIENT
* Informe a URL da entidade /sap/opu/odata/sap/ZDD_CLIENTE2_CDS/ZDD_CLIENTE2
* Informe o método GET e execute, será retornado os registros cadastrados
* Caso não tenha nenhum registro, crie o primeiro manualmente na transação SE16 com o clienteid = 1
* Após criar seu primeiro registro, execute o filtro novamente
* Modifique a URL informando o id do cliente /sap/opu/odata/sap/ZDD_CLIENTE2_CDS/ZDD_CLIENTE2(1) e filtre novamente
* Clique no botão "Use as Request" para copiar o XML para a requisição
* Remova todas as referencias ao id do cliente 1 da URL e do XML, exemplo:
* Antes /sap/opu/odata/sap/ZDD_CLIENTE2_CDS/ZDD_CLIENTE2(1)
* Depois /sap/opu/odata/sap/ZDD_CLIENTE2_CDS/ZDD_CLIENTE2
* Após remover, mude o clienteid dentro do XML para "0"
* Mude o método da requisição para POST
* A requisição deve ficar assim

```xml
POST /sap/opu/odata/sap/ZDD_CLIENTE2_CDS/ZDD_CLIENTE2

<?xml version="1.0" encoding="utf-8"?>
<entry xml:base="http://vhcalnplci:8000/sap/opu/odata/sap/ZDD_CLIENTE2_CDS/" xmlns="http://www.w3.org/2005/Atom" xmlns:m="http://schemas.microsoft.com/ado/2007/08/dataservices/metadata" xmlns:d="http://schemas.microsoft.com/ado/2007/08/dataservices">
 <id>http://vhcalnplci:8000/sap/opu/odata/sap/ZDD_CLIENTE2_CDS/ZDD_CLIENTE2(0)</id>
 <title type="text">ZDD_CLIENTE2</title>
 <updated>2024-01-26T13:32:57Z</updated>
 <category term="ZDD_CLIENTE2_CDS.ZDD_CLIENTE2Type" scheme="http://schemas.microsoft.com/ado/2007/08/dataservices/scheme"/>
 <link href="ZDD_CLIENTE2" rel="edit" title="ZDD_CLIENTE2Type"/>
 <content type="application/xml">
  <m:properties>
   <d:Clienteid>0</d:Clienteid>
   <d:Nome>teste</d:Nome>
  </m:properties>
 </content>
</entry>
```

* Dessa forma, você vai receber o status 201 informando que o registro foi criado
* Segue exemplo de outros tipos de requisição

* Atualização
```xml
PUT /sap/opu/odata/sap/ZDD_CLIENTE2_CDS/ZDD_CLIENTE2(2)

<?xml version="1.0" encoding="utf-8"?>
<entry xml:base="http://vhcalnplci:8000/sap/opu/odata/sap/ZDD_CLIENTE2_CDS/" xmlns="http://www.w3.org/2005/Atom" xmlns:m="http://schemas.microsoft.com/ado/2007/08/dataservices/metadata" xmlns:d="http://schemas.microsoft.com/ado/2007/08/dataservices">
 <id>http://vhcalnplci:8000/sap/opu/odata/sap/ZDD_CLIENTE2_CDS/ZDD_CLIENTE2(2)</id>
 <title type="text">ZDD_CLIENTE2(2)</title>
 <updated>2024-01-26T13:38:18Z</updated>
 <category term="ZDD_CLIENTE2_CDS.ZDD_CLIENTE2Type" scheme="http://schemas.microsoft.com/ado/2007/08/dataservices/scheme"/>
 <link href="ZDD_CLIENTE2(2)" rel="edit" title="ZDD_CLIENTE2Type"/>
 <content type="application/xml">
  <m:properties>
   <d:Clienteid>2</d:Clienteid>
   <d:Nome>teste2</d:Nome>
  </m:properties>
 </content>
</entry>
```

* Remoção
```xml
DELETE /sap/opu/odata/sap/ZDD_CLIENTE2_CDS/ZDD_CLIENTE2(2)
```

* CRUD completo
* Consulta de todos os registros
* Consulta individual
* Cadastro
* Atualização
* Remoção

### Outras informações
Caso deixe o nome vazio, um erro de validação será emitido

