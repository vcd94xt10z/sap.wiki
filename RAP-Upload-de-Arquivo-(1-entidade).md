Para usar upload, é obrigatório:
* usar draft
* usar ODataV4 (V2 também funciona mas em algumas situações, da DUMP)

Crie uma tabela conforme modelo
```abap
@EndUserText.label : 'Anexo'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zanexo_p001 {

  key client         : abap.clnt not null;
  key anexoid        : sysuuid_x16 not null;
  nome_arquivo       : char128;
  mime               : char128;
  conteudo           : zattachment_p001_e;
  lastchangedat      : timestampl;
  locallastchangedat : timestampl;

}
```
Campos obrigatórios
* nome_arquivo: é recomendado ter o  tipo char128;
* mime: é recomendado ter o tipo char128;
* conteudo: deve ter um elemento de dados que tenha um tipo RAWSTRING, não pode atribuir diretamente abap.rawstring que não vai funcionar

Você pode definir um tamanho no seu elemento de dados ou deixar zero para "ilimitado"

Crie a Interface
```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Interface para Anexo'
define root view entity ZI_ANEXO_P001 as select from zanexo_p001
{
    key anexoid as Anexoid,
    nome_arquivo as NomeArquivo,
    mime as Mime,
    conteudo as Conteudo,
    lastchangedat as Lastchangedat,
    locallastchangedat as Locallastchangedat
}
```

Crie o consumo
```abap
@EndUserText.label: 'Consumo do Anexo'
@AccessControl.authorizationCheck: #NOT_REQUIRED
@Metadata.allowExtensions: true
define root view entity ZC_ANEXO_P001
  provider contract transactional_query 
as projection on ZI_ANEXO_P001
{
    @EndUserText.label: 'ID Anexo'
    key Anexoid,
    
    @EndUserText.label: 'Nome do arquivo'
    NomeArquivo,
    
    @EndUserText.label: 'MIME'
    @Semantics.mimeType: true
    Mime,
    
    @EndUserText.label: 'Conteúdo'
    @Semantics.largeObject: {
        fileName: 'NomeArquivo',
        mimeType: 'Mime',
        contentDispositionPreference: #INLINE
    }
    Conteudo
}
```
Crie as anotações do consumo
```abap
@Metadata.layer: #CUSTOMER

@UI.headerInfo:
{
    typeName: 'Anexo',
    typeNamePlural: 'Anexos',
    title:  {
        label: 'Anexo',
        value: 'Anexoid',
        type: #STANDARD 
    }
}

annotate view ZC_ANEXO_P001
    with 
{
    @UI.facet: [{ 
        position: 10, 
        label: 'Anexo', 
        type: #IDENTIFICATION_REFERENCE
    }]

    @UI.identification: [{ position: 10, label: 'ID Anexo' }]
    @UI.lineItem: [{ position: 10, label: 'ID Anexo' }]
    @UI.selectionField: [{ position: 10 }]
    Anexoid;
    
    @UI.identification: [{ position: 20, label: 'Nome arquivo' }]
    @UI.lineItem: [{ position: 20, label: 'Nome arquivo' }]
    @UI.selectionField: [{ position: 20 }]
    @UI.hidden: true
    NomeArquivo;
    
    @UI.identification: [{ position: 40, label: 'MIME' }]
    @UI.lineItem: [{ position: 40, label: 'MIME' }]
    @UI.selectionField: [{ position: 40 }]
    @UI.hidden: true
    Mime;
    
    @UI.identification: [{ position: 50, label: 'Conteúdo' }]
    @UI.lineItem: [{ position: 50, label: 'Conteúdo' }]
    @UI.selectionField: [{ position: 50 }]
    @UI:{ fieldGroup:     [ { position: 50, qualifier: 'Upload' , label: 'Attachment'} ]}
    Conteudo;
}
```

Crie o Comportamento da Interface
```abap
managed implementation in class zbp_i_anexo_p001 unique;
//strict ( 2 );

with draft;

define behavior for ZI_ANEXO_P001 alias Anexo
persistent table zanexo_p001
draft table zanexod_p001
lock master
total etag Locallastchangedat
authorization master ( global )
etag master Lastchangedat
{
  create;
  update;
  delete;

  field ( numbering : managed, readonly ) Anexoid;

  draft action Edit;
  draft action Activate;
  draft action Discard;
  draft action Resume;
  draft determine action Prepare;

  mapping for zanexo_p001 {
  Anexoid = anexoid;
  NomeArquivo = nome_arquivo;
  Mime = mime;
  Conteudo = conteudo;
  Lastchangedat = lastchangedat;
  Locallastchangedat = locallastchangedat;
  }
}
```
Crie a tabela de rascunho via assistente clicando no aviso
```abap
@EndUserText.label : 'Draft'
@AbapCatalog.enhancement.category : #EXTENSIBLE_ANY
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zanexod_p001 {

  key mandt          : mandt not null;
  key anexoid        : sysuuid_x16 not null;
  nomearquivo        : char128;
  mime               : char128;
  conteudo           : zattachment_p001_e;
  lastchangedat      : timestampl;
  locallastchangedat : timestampl;
  "%admin"           : include sych_bdl_draft_admin_inc;

}
```

Crie a classe via assistente clicando no aviso
```abap
CLASS lhc_Anexo DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.

    METHODS get_global_authorizations FOR GLOBAL AUTHORIZATION
      IMPORTING REQUEST requested_authorizations FOR Anexo RESULT result.

ENDCLASS.

CLASS lhc_Anexo IMPLEMENTATION.

  METHOD get_global_authorizations.
  ENDMETHOD.

ENDCLASS.
```

Crie o comportamento de consumo
```abap
projection;
//strict ( 2 );
use draft;

define behavior for ZC_ANEXO_P001 alias Anexo
{
  use create;
  use update;
  use delete;

  use action Edit;
  use action Activate;
  use action Discard;
  use action Resume;
  use action Prepare;
}
```

Crie o service definition
```abap
@EndUserText.label: 'Service Definition Cliente'
define service ZSD_P001 {
  expose ZC_ANEXO_P001;
}
```

Crie o service binding (OData V4)

Pronto! Ative e publique o serviço e teste no navegador