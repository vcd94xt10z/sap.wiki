- Crie uma tabela no seu pacote

```abap
@EndUserText.label : 'Aluno'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zaluno_vcd {

  key client    : abap.clnt not null;
  key alunoid   : sysuuid_x16 not null;
  nome1         : abap.char(100);
  nome2         : abap.char(100);
  idade         : abap.numc(4);
  curso         : abap.char(50);
  duracao_curso : abap.numc(4);
  status        : abap_boolean;
  genero        : abap.char(1);
  data_nasc     : abap.dats;

}
```

Salve e ative