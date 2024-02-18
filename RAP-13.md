Crie a tabela 

```abap
@EndUserText.label : 'Resultado Acadêmico do Aluno'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zaluno_ra_vcd {

  key client   : abap.clnt not null;
  @AbapCatalog.foreignKey.screenCheck : false
  key alunoid  : sysuuid_x16 not null
    with foreign key zaluno_vcd
      where client = zaluno_ra_vcd.client
        and alunoid = zaluno_ra_vcd.alunoid;
  key curso    : abap.char(10) not null;
  key semestre : abap.char(10) not null;
  sem_result   : abap.char(10);

}
```