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
define table zanexo_p002 {

  key client   : abap.clnt not null;
  key anexoid  : sysuuid_x16 not null;
  nome_arquivo : char128;
  mime         : char128;
  conteudo     : zattachment_p001_e;
  descricao    : abap.char(100);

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
define root view entity ZI_ANEXO_P002 
as select from zanexo_p002
{
    key anexoid as Anexoid,
    nome_arquivo as NomeArquivo,
    mime as Mime,
    conteudo as Conteudo,
    descricao as Descricao
}
```

Crie o consumo
```abap
@EndUserText.label: 'Consumo do Anexo'
@AccessControl.authorizationCheck: #NOT_REQUIRED
@Metadata.allowExtensions: true
define root view entity ZC_ANEXO_P002 
as projection on ZI_ANEXO_P002
{
    @EndUserText.label: 'ID Anexo'
    key Anexoid,
    
    @EndUserText.label: 'Nome'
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
    Conteudo,
    
    @EndUserText.label: 'Descrição'
    Descricao
}
```

Crie o Comportamento da Interface
```abap
managed implementation in class zbp_i_anexo_p002 unique;
//strict ( 2 );

define behavior for ZI_ANEXO_P002 alias Anexo
persistent table zanexo_p002
lock master
authorization master ( instance )
//etag master <field_name>
{
  create;
  update;
  delete;

  field ( numbering : managed, readonly ) Anexoid;

  mapping for zanexo_p002 {
      Anexoid = anexoid;
      NomeArquivo = nome_arquivo;
      Mime = mime;
      Conteudo = conteudo;
      Descricao = descricao;
  }
}
```

Crie a classe via assistente clicando no aviso
```abap
CLASS lhc_Anexo DEFINITION INHERITING FROM cl_abap_behavior_handler.
  PRIVATE SECTION.

    METHODS get_instance_authorizations FOR INSTANCE AUTHORIZATION
      IMPORTING keys REQUEST requested_authorizations FOR Anexo RESULT result.

ENDCLASS.

CLASS lhc_Anexo IMPLEMENTATION.

  METHOD get_instance_authorizations.
  ENDMETHOD.

ENDCLASS.
```

Crie o comportamento de consumo
```abap
projection;
//strict ( 2 ); //Uncomment this line in order to enable strict mode 2. The strict mode has two variants (strict(1), strict(2)) and is prerequisite to be future proof regarding syntax and to be able to release your BO.

define behavior for ZC_ANEXO_P002 alias Anexo
{
  use create;
  use update;
  use delete;
}
```

Crie o service definition
```abap
@EndUserText.label: 'SD P003'
define service ZSD_P003 {
  expose ZC_ANEXO_P002;
}
```

Crie o service binding (OData V2)

