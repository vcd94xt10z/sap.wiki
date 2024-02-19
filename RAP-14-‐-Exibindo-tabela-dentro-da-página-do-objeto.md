Crie uma view de anotação ZI_RA_VCD

```abap
@Metadata.layer: #PARTNER

@UI: {
  headerInfo: { 
    typeName: 'Aluno: Resultado Acadêmico',
    typeNamePlural: 'Aluno: Resultados Acadêmicos',
    title: { 
        type: #STANDARD,
        label: 'Aluno',
        value: 'Alunoid'
    },
    description: { type: #STANDARD, label: 'Resultado Acadêmico' }
  },
  presentationVariant: [ { sortOrder: [ { by: 'semestre', direction: #ASC } ] } ]   
}
@Search.searchable: true

annotate view ZI_RA_VCD
    with 
{
    @UI.facet: [{ 
        id: 'Aluno',
        purpose: #STANDARD,
        type: #IDENTIFICATION_REFERENCE,
        label: 'Aluno: Resultados',
        position: 10
    }]
    
    @UI: {
        identification: [ { position: 10, label: 'ID Aluno' } ] 
    }
    @UI.hidden: true
    Alunoid;
    
    @UI: {
        lineItem: [ { position: 20, importance: #HIGH, label: 'Curso' } ],
        identification: [ { position: 20, label: 'Curso' } ]
    }
    @Search.defaultSearchElement: true
    Curso;
    
    @UI: {
        lineItem: [ { position: 30, importance: #HIGH, label: '' } ],
        identification: [ { position: 30, label: '' } ]
    }
    @Search.defaultSearchElement: true
    curso_desc;
    
    @UI: {
        lineItem: [ { position: 40, importance: #HIGH, label: 'Semestre' } ],
        identification: [ { position: 40, label: 'Semestre' } ]
    }
    @Search.defaultSearchElement: true
    Semestre;
    
    @UI: {
        lineItem: [ { position: 50, importance: #HIGH, label: 'Resultado' } ],
        identification: [ { position: 50, label: 'Resultado' } ]
    }
    @Search.defaultSearchElement: true
    semestre_desc;
    
    @UI: {
        lineItem: [ { position: 60, importance: #HIGH, label: '' } ],
        identification: [ { position: 60, label: '' } ]
    }
    @Search.defaultSearchElement: true
    SemResult;
    
    @UI: {
        lineItem: [ { position: 70, importance: #HIGH, label: '' } ],
        identification: [ { position: 70, label: '' } ]
    }
    @Search.defaultSearchElement: true
    resultsem_desc;
    
    /* Associations */
    //_aluno;
    //_curso;
    //_resultsem;
    //_semestre;
    
}
```