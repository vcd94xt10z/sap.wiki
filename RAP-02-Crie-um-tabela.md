- Crie uma tabela no seu pacote

```abap
@EndUserText.label : 'Dados do cliente'
@AbapCatalog.enhancement.category : #EXTENSIBLE_ANY
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #ALLOWED
define table z003_zcliente {

  key client    : abap.clnt not null;
  key clienteid : sysuuid_x16 not null;
  nome          : abap.char(100);
  birth_date    : abap.dats;
  zipcode       : abap.int4;
  street        : abap.char(160);
  house_num     : abap.char(20);
  latitude      : abap.dec(18,2);
  longitude     : abap.dec(18,2);

}
```

Salve e ative