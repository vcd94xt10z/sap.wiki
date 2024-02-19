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

Crie uma entity view para o curso, semestre e resultado do semestre, para os valores do domínio, exemplo

```abap
@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Curso'
@Metadata.ignorePropagatedAnnotations: true
@Metadata.allowExtensions: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_CURSO_VCD 
as select from DDCDS_CUSTOMER_DOMAIN_VALUE_T( p_domain_name: 'ZCURSO_VCD_D' )
{
    key domain_name,
    key value_position,
    @Semantics.language: true
    key language,
    value_low as Value,
    
    @Semantics.text: true
    text as Description
}

```

Crie uma entity view

```abap
@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Interface para resultado acadêmico'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_RA_VCD as 
select from zaluno_ra_vcd
association to parent ZI_ALUNO_VCD as _aluno on $projection.Alunoid = _aluno.Alunoid
association to ZI_CURSO_VCD as _curso on $projection.Curso = _curso.Value
association to ZI_SEMESTRE_VCD as _semestre on $projection.Semestre = _semestre.Value
association to ZI_RESULTSEM_VCD as _resultsem on $projection.SemResult = _resultsem.Value
{
    key alunoid as Alunoid,
    key curso as Curso,
    key semestre as Semestre,
    sem_result as SemResult,
    
    _curso.Description as curso_desc,
    _semestre.Description as semestre_desc,
    _resultsem.Description as resultsem_desc,
    
    _aluno,
    _curso,
    _semestre,
    _resultsem
}
```

