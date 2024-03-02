Tabela
```abap
@EndUserText.label : 'Cliente'
@AbapCatalog.enhancement.category : #EXTENSIBLE_ANY
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zcliente_p001 {

  key client    : abap.clnt not null;
  key clienteid : abap.int4 not null;
  nome          : abap.char(120);
  email         : abap.char(255);
  born_date     : abap.dats;

}
```

View de Interface
```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Interface para Cliente'
define root view entity ZI_CLIENTE_P001 as 
select from zcliente_p001
{
    key clienteid as Clienteid,
    nome as Nome,
    email as Email,
    born_date as BornDate
}
```

View de Consumo
```abap
@EndUserText.label: 'Consumo'
@AccessControl.authorizationCheck: #NOT_REQUIRED
@Metadata.allowExtensions: true
define root view entity ZC_CLIENTE_P001 as 
projection on ZI_CLIENTE_P001
{
    @EndUserText.label: 'ID do Cliente'
    key Clienteid,
    
    @EndUserText.label: 'Nome'
    Nome,
    
    @EndUserText.label: 'E-mail'
    Email,
    
    @EndUserText.label: 'Data Nascimento'
    BornDate
}
```

View de Anotação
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
annotate view ZC_CLIENTE_P001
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
        lineItem: [{ position: 10, label: 'ID Cliente1' }],
        identification: [{ position: 10, label: 'ID Cliente2' }],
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
}
```

Behavior Definition - Interface
```abap
managed implementation in class zbp_i_cliente_p001 unique;
//strict ( 2 );

define behavior for ZI_CLIENTE_P001 alias Cliente
persistent table zcliente_p001
lock master
authorization master ( instance )
//etag master <field_name>
{
  create;
  update;
  delete;

  field ( readonly : update ) Clienteid;

  mapping for zcliente_p001 {
    Clienteid = clienteid;
    Nome = nome;
    Email = email;
    BornDate = born_date;
  }
}
```

Behavior Definition - Consumo
```abap
projection;
//strict ( 2 );

define behavior for ZC_CLIENTE_P001 alias Cliente
{
  use create;
  use update;
  use delete;
}
```

Service Definition
```abap
@EndUserText.label: 'Service Definition Cliente'
define service ZSD_CLIENTE {
  expose ZC_CLIENTE_P001;
}
```

Service Binding
* Clique com o direito na Service Definition e crie como OData.V2 UI
* Ative
* Publique
* Teste