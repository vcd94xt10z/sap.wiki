Crie a tabela de cabeçalho
```abap
@EndUserText.label : 'Cabeçalho de ordem de venda'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zso_header_001 {

  key client    : abap.clnt not null;
  key soid      : abap.int4 not null;
  erdat         : abap.dats;
  erzet         : abap.tims;
  ernam         : abap.char(20);
  customerid    : abap.int4;
  customername  : abap.char(80);
  total_itens   : abap.dec(16,2);
  total_freight : abap.dec(16,2);
  total_order   : abap.dec(16,2);
  status        : abap.char(1);

}
```

Crie a tabela de item
```abap
@EndUserText.label : 'Item da ordem de venda'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zso_item_001 {

  key client : abap.clnt not null;
  key soid   : abap.int4 not null;
  key posnr  : abap.int4 not null;
  matnr      : abap.char(18);
  maktx      : abap.char(120);
  quantity   : abap.int4;
  price_uni  : abap.dec(16,2);
  price_tot  : abap.dec(16,2);

}
```

Crie a view de interface de cabeçalho
```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Interface'
define root view entity ZI_ZSO_HEADER_001 
as select from zso_header_001
composition[1..*] of ZI_ZSO_ITEM_001 as _item
{
    key soid as Soid,
    erdat as Erdat,
    erzet as Erzet,
    ernam as Ernam,
    customerid as Customerid,
    customername as Customername,
    total_itens as TotalItens,
    total_freight as TotalFreight,
    total_order as TotalOrder,
    status as Status,
    
    _item
}
```

Crie a view de interface do item
```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Interface do Item'
define view entity ZI_ZSO_ITEM_001 
as select from zso_item_001
association to parent ZI_ZSO_HEADER_001 as _header 
  on $projection.Soid = _header.Soid
{
    key soid as Soid,
    key posnr as Posnr,
    matnr as Matnr,
    maktx as Maktx,
    quantity as Quantity,
    price_uni as PriceUni,
    price_tot as PriceTot,
    
    _header
}
```

Crie a view de consumo do cabeçalho
```abap
@EndUserText.label: 'Consumo'
@AccessControl.authorizationCheck: #NOT_REQUIRED
define root view entity ZC_ZSO_HEADER_001
  provider contract transactional_query 
as projection on ZI_ZSO_HEADER_001
{
    @UI.facet: [{
        id: 'cabecalho', 
        purpose: #STANDARD,
        position: 10, 
        label: 'Dados da Ordem',
        type: #IDENTIFICATION_REFERENCE
    },
    {
        id: 'item',
        purpose: #STANDARD,
        label: 'Itens',
        type: #LINEITEM_REFERENCE,
        position: 20,
        targetElement: '_item'
    }]
    
    @UI: {
        selectionField: [{ position: 10 }],
        lineItem: [{ position: 10, label: 'ID Ordem' }],
        identification: [{ position: 10, label: 'ID Ordem' }]
    }
    @EndUserText.label: 'ID Ordem'
    key Soid,
    
    @UI: {
        lineItem: [{ position: 10, label: 'Data Criação' }],
        identification: [{ position: 10, label: 'Data Criação' }]
    }
    Erdat,
    
    @UI: {
        lineItem: [{ position: 20, label: 'Hora Criação' }],
        identification: [{ position: 20, label: 'Hora Criação' }]
    }
    Erzet,
    
    @UI: {
        lineItem: [{ position: 30, label: 'Usuário Criação' }],
        identification: [{ position: 30, label: 'Usuário Criação' }]
    }
    Ernam,
    
    @UI: {
        selectionField: [{ position: 20 }],
        lineItem: [{ position: 40, label: 'Cód. Cliente' }],
        identification: [{ position: 40, label: 'Cód. Cliente' }]
    }
    @EndUserText.label: 'Cód. Cliente'
    Customerid,
    
    @UI: {
        lineItem: [{ position: 50, label: 'Nome Cliente' }],
        identification: [{ position: 50, label: 'Nome Cliente' }]
    }
    Customername,
    
    @UI: {
        lineItem: [{ position: 60, label: 'Total Itens' }],
        identification: [{ position: 60, label: 'Total Itens' }]
    }
    TotalItens,
    
    @UI: {
        lineItem: [{ position: 70, label: 'Total Frete' }],
        identification: [{ position: 70, label: 'Total Frete' }]
    }
    TotalFreight,
    
    @UI: {
        lineItem: [{ position: 80, label: 'Total Ordem' }],
        identification: [{ position: 80, label: 'Total Ordem' }]
    }
    TotalOrder,
    
    @UI: {
        lineItem: [{ position: 90, label: 'Status' }],
        identification: [{ position: 90, label: 'Status' }]
    }
    Status,
    
    /* Associations */
    _item : redirected to composition child ZC_ZSO_ITEM_001
}
```

Crie a view de consumo do item
```abap
@EndUserText.label: 'Consumo'
@AccessControl.authorizationCheck: #NOT_REQUIRED
define view entity ZC_ZSO_ITEM_001
as projection on ZI_ZSO_ITEM_001
{
    @UI.facet: [{
        id: 'item', 
        purpose: #STANDARD,
        position: 10, 
        label: 'Dados do item',
        type: #IDENTIFICATION_REFERENCE
    }]
    
    @UI: {
        selectionField: [{ position: 10 }],
        lineItem: [{ position: 10, label: 'Ordem ID' }],
        identification: [{ position: 10, label: 'Ordem ID' }]
    }
    key Soid,
    
    @UI: {
        selectionField: [{ position: 20 }],
        lineItem: [{ position: 20, label: 'Item' }],
        identification: [{ position: 20, label: 'Item' }]
    }
    key Posnr,
    
    @UI: {
        lineItem: [{ position: 30, label: 'Material' }],
        identification: [{ position: 30, label: 'Material' }]
    }
    Matnr,
    
    @UI: {
        lineItem: [{ position: 40, label: 'Descrição' }],
        identification: [{ position: 40, label: 'Descrição' }]
    }
    Maktx,
    
    @UI: {
        lineItem: [{ position: 50, label: 'Quantidade' }],
        identification: [{ position: 50, label: 'Quantidade' }]
    }
    Quantity,
    
    @UI: {
        lineItem: [{ position: 60, label: 'Preço Unitário' }],
        identification: [{ position: 60, label: 'Preço Unitário' }]
    }
    PriceUni,
    
    @UI: {
        lineItem: [{ position: 70, label: 'Preço Total' }],
        identification: [{ position: 70, label: 'Preço Total' }]
    }
    PriceTot,
    
    /* Associations */
    _header : redirected to parent ZC_ZSO_HEADER_001
}
```

Crie o Behavior Definition de interface do Cabeçalho e Item
```abap
managed implementation in class zbp_i_zso_header_001 unique;
strict ( 2 );

define behavior for ZI_ZSO_HEADER_001 alias Header
//implementation in class zbp_i_zso_header_001 unique
persistent table zso_header_001
lock master
authorization master ( instance )
//etag master <field_name>
late numbering
{
  create;
  update;
  delete;
  association _item { create; }


  field ( readonly ) Soid;

  mapping for zso_header_001 {
    Soid         = soid;
    Erdat        = erdat;
    Erzet        = erzet;
    Ernam        = ernam;
    Customerid   = customerid;
    Customername = customername;
    TotalItens   = total_itens;
    TotalFreight = total_freight;
    TotalOrder   = total_order;
    Status       = status;
  }

}

define behavior for ZI_ZSO_ITEM_001 alias Item
//implementation in class zbp_i_zso_item_001 unique
persistent table zso_item_001
lock dependent by _header
authorization dependent by _header
//etag master <field_name>
late numbering
{
  update;
  delete;
  field ( readonly ) Soid, Posnr;
  association _header;

  mapping for zso_item_001 {
    Soid = soid;
    Posnr = posnr;
    Matnr = matnr;
    Maktx = maktx;
    Quantity = quantity;
    PriceUni = price_uni;
    PriceTot = price_tot;
  }
}
```

Crie o Behavior Definition de Consumo do Cabeçalho e Item
```abap
projection;
strict ( 2 );

define behavior for ZC_ZSO_HEADER_001 alias Header
{
  use create;
  use update;
  use delete;

  use association _item { create; }
}

define behavior for ZC_ZSO_ITEM_001 alias Item
{
  use update;
  use delete;

  use association _header;
}
```

Crie a classe de implementação do behavior de interface
```abap
METHOD adjust_numbers.
    DATA: ld_soid  TYPE int4.
    DATA: ld_posnr TYPE int4.

    IF lines( mapped-header ) > 0.
      SELECT SINGLE MAX( soid )
        FROM zso_header_001
        INTO @ld_soid.

      LOOP AT mapped-header REFERENCE INTO DATA(entity).
        ld_soid = ld_soid + 1.
        entity->soid = ld_soid.
      ENDLOOP.
    ENDIF.

    IF lines( mapped-item ) > 0.
      " pegando o soid do primeiro item
      READ TABLE mapped-item REFERENCE INTO DATA(entity2) INDEX 1.
      IF sy-subrc = 0.
        ld_soid = entity2->%tmp-Soid.
      ENDIF.

      IF ld_soid <> 0.
        SELECT SINGLE MAX( posnr )
          FROM zso_item_001
         WHERE soid = @ld_soid
          INTO @ld_posnr.

        LOOP AT mapped-item REFERENCE INTO entity2.
          ld_posnr = ld_posnr + 1.
          entity2->Soid = ld_soid.
          entity2->Posnr = ld_posnr.
        ENDLOOP.
      ENDIF.
    ENDIF.
  ENDMETHOD.
```

Crie o Service Definition
```abap
@EndUserText.label: 'Service Definition'
define service ZVCD1_SD_001 {
  expose ZC_ZSO_HEADER_001;
  expose ZC_ZSO_ITEM_001;
}
```

Crie o Service Binding V2 ou V4  
* Salve, ative, publique e teste


***

Caso for utilizado early numbering, o que muda são os métodos
```abap
METHOD earlynumbering_create.
    DATA: ld_maxid TYPE int4.

    SELECT SINGLE MAX( soid )
      FROM zso_header_001
      INTO @ld_maxid.

    LOOP AT entities INTO DATA(entity).
        ld_maxid = ld_maxid + 1.
        mapped-header = VALUE #( ( %cid = entity-%cid Soid = ld_maxid ) ).
    ENDLOOP.
  ENDMETHOD.

  METHOD earlynumbering_cba_Item.
  DATA: ld_maxid TYPE int4.

    LOOP AT entities ASSIGNING FIELD-SYMBOL(<ls_entity>).
      LOOP AT <ls_entity>-%target ASSIGNING FIELD-SYMBOL(<ls_item_create>).
      ld_maxid = ld_maxid + 1.
        INSERT VALUE #( %cid            = <ls_item_create>-%cid
                        Soid  = <ls_entity>-Soid
                        Posnr      = ld_maxid )
                        INTO TABLE mapped-item.
      ENDLOOP.
    ENDLOOP.
  ENDMETHOD.
```
