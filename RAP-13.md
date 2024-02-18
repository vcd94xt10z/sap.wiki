Crie a tabela 

Crie o domínio para curso

![image](https://github.com/vcd94xt10z/sap/assets/1169971/ec469e13-364a-408e-85ed-6292a81674d9)

Crie o domínio para semestre

![image](https://github.com/vcd94xt10z/sap/assets/1169971/f13b3af0-b542-4ee3-97d8-7306d11ab60f)

Crie o domínio para resultado

![image](https://github.com/vcd94xt10z/sap/assets/1169971/3ea07727-ad57-4b0d-8d4f-c780a40a78a2)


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
  key curso    : zcurso_vcd_e not null;
  key semestre : zsemestre_vcd_e not null;
  sem_result   : zsemresult_vcd_e;

}
```