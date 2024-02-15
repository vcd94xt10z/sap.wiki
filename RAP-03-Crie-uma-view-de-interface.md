Crie uma Entity Root View

```abap
@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Interface do aluno'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define root view entity ZI_ALUNO_VCD 
as select from zaluno_vcd
{
    key alunoid as Alunoid,
    nome1 as Nome1,
    nome2 as Nome2,
    idade as Idade,
    curso as Curso,
    duracao_curso as DuracaoCurso,
    status as Status,
    genero as Genero,
    data_nasc as DataNasc
}

```

Salve e ative