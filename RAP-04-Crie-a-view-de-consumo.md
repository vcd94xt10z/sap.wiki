- Crie uma entity root view

```abap
@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'View de consumo do aluno'
@Metadata.ignorePropagatedAnnotations: true
@Metadata.allowExtensions: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define root view entity ZC_ALUNO_VCD 
as projection on ZI_ALUNO_VCD as Aluno
{
    @EndUserText.label: 'ID do Aluno'
    key Alunoid,
    
    @EndUserText.label: 'Primeiro Nome'
    Nome1,
    
    @EndUserText.label: 'Último Nome'
    Nome2,
    
    @EndUserText.label: 'Idade'
    Idade,
    
    @EndUserText.label: 'Curso'
    Curso,
    
    @EndUserText.label: 'Duração Curso'
    DuracaoCurso,
    
    @EndUserText.label: 'Status'
    Status,
    
    @EndUserText.label: 'Gênero'
    Genero,
    
    @EndUserText.label: 'Data de Nascimento'
    DataNasc
}
```
- Salve e ative