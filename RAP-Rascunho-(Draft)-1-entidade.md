O recurso de rascunho permite que o sistema salve o que foi digitado em uma tabela auxiliar antes de salvar o registro de fato na tabela principal

Observações
* Draft funciona com ODataV2 e V4 mas funciona melhor com V4.
* Não é possível usar Draft com chave primária manual, somente com ID auto incremento ou GUID  

Crie uma tabela conforme modelo, os últimos dois campos devem estar presentes
```abap
@EndUserText.label : 'Cliente'
@AbapCatalog.enhancement.category : #EXTENSIBLE_ANY
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zcliente_p002 {

  key client         : abap.clnt not null;
  key clienteid      : abap.int4 not null;
  nome               : abap.char(120);
  email              : abap.char(255);
  born_date          : abap.dats;
  lastchangedat      : timestampl;
  locallastchangedat : timestampl;

}
```

Crie a Interface do Cliente (Root Entity View)
```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Interface de Cliente'
define root view entity ZI_CLIENTE_P002 as select from zcliente_p002
{
    key clienteid as Clienteid,
    nome as Nome,
    email as Email,
    born_date as BornDate,
    lastchangedat as Lastchangedat,
    locallastchangedat as Locallastchangedat
}
```

Crie a view de consumo (Projeção)
```abap
@EndUserText.label: 'Consumo de Cliente'
@AccessControl.authorizationCheck: #NOT_REQUIRED
@Metadata.allowExtensions: true
define root view entity ZC_CLIENTE_P002
  provider contract transactional_query 
as projection on ZI_CLIENTE_P002
{
    @EndUserText.label: 'ID do Cliente'
    key Clienteid,
    
    @EndUserText.label: 'Nome'
    Nome,
    
    @EndUserText.label: 'E-mail'
    Email,
    
    @EndUserText.label: 'Data Nascimento'
    BornDate,
    
    @EndUserText.label: ''
    Lastchangedat,
    
    @EndUserText.label: ''
    Locallastchangedat
}
```

Crie as anotações (Metadata Extension)
```abap
@Metadata.layer: #CUSTOMER

@UI: {
  headerInfo: { 
    typeName: 'Cliente',
    typeNamePlural: 'Clientes',
    title: { 
        type: #STANDARD,
        label: 'Cliente',
        value: 'Clienteid'
    },
    description: {
        value: 'Nome'
    }
  }   
}
annotate view ZC_CLIENTE_P002
    with 
{
    @UI.facet: [{ 
        id: 'Cliente',
        purpose: #STANDARD,
        type: #IDENTIFICATION_REFERENCE,
        label: 'Cliente',
        position: 10
    }]

    @UI: { 
        lineItem: [{ position: 10, label: 'ID Cliente' }],
        identification: [{ position: 10, label: 'ID Cliente' }],
        selectionField: [{ position: 10 }]
    }
    Clienteid;
    
    @UI: { 
        lineItem: [{ position: 20, label: 'Nome1' }],
        identification: [{ position: 20, label: 'Nome2' }],
        selectionField: [{ position: 20 }]
    }
    Nome;
    
    @UI: { 
        lineItem: [{ position: 30, label: 'Email1' }],
        identification: [{ position: 30, label: 'Email2' }],
        selectionField: [{ position: 30 }]
    }
    Email;
    
    @UI: { 
        lineItem: [{ position: 40, label: 'Data Nasc1' }],
        identification: [{ position: 40, label: 'Data Nasc2' }],
        selectionField: [{ position: 40, exclude: true }]
    }
    BornDate;
    
    @UI.hidden: true
    Lastchangedat;
    
    @UI.hidden: true
    Locallastchangedat;
}
```

Crie a comportamento da Interface
```abap
managed implementation in class zbp_i_cliente_p002 unique;
//strict ( 2 );
with draft;

define behavior for ZI_CLIENTE_P002 alias Cliente
persistent table zcliente_p002
draft table zcliented_p002
lock master
total etag Locallastchangedat
authorization master ( global )
etag master Lastchangedat
late numbering
{
  create;
  update;
  delete;

  field ( readonly ) Clienteid;

  draft action Edit;
  draft action Activate;
  draft action Discard;
  draft action Resume;
  draft determine action Prepare;

  mapping for zcliente_p002 {

    Clienteid = clienteid;
    Nome = nome;
    Email = email;
    BornDate = born_date;
    Lastchangedat = lastchangedat;
    Locallastchangedat = locallastchangedat;
  }
}
```

Crie a tabela de rascunho (clique no aviso para o assistente criar)
```abap
@EndUserText.label : 'Draft Cliente'
@AbapCatalog.enhancement.category : #EXTENSIBLE_ANY
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zcliented_p002 {

  key mandt          : mandt not null;
  key clienteid      : abap.int4 not null;
  key draftuuid      : sdraft_uuid not null;
  nome               : abap.char(120);
  email              : abap.char(255);
  borndate           : abap.dats;
  lastchangedat      : timestampl;
  locallastchangedat : timestampl;
  "%admin"           : include sych_bdl_draft_admin_inc;

}
```

Crie a classe do comportamento (clique no aviso para o assistente criar)
```abap
METHOD adjust_numbers.
    DATA: ld_maxid TYPE int4.

    SELECT SINGLE MAX( clienteid )
      FROM zcliente_p002
      INTO @ld_maxid.

    LOOP AT mapped-cliente REFERENCE INTO DATA(entity).
        ld_maxid = ld_maxid + 1.
        entity->Clienteid = ld_maxid.
    ENDLOOP.
  ENDMETHOD.
```

Crie o comportamento do consumo
```abap
projection;
//strict ( 2 ); //Uncomment this line in order to enable strict mode 2. The strict mode has two variants (strict(1), strict(2)) and is prerequisite to be future proof regarding syntax and to be able to release your BO.
use draft;

define behavior for ZC_CLIENTE_P002 alias Cliente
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

Crie o serviço (Service Definition)
```abap
@EndUserText.label: 'SD P002'
define service ZSD_P002 {
  expose ZC_CLIENTE_P002;
}
```

Crie o Service Binding  
Pode ser tanto o V2 como V4. Quando for criar aponte sua Service Definition criada anteriormente

Pronto! Publique o serviço e teste no navegador