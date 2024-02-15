- Crie uma nova metadata extension (Anotated View)

```abap
@Metadata.layer: #PARTNER

@UI: {
  headerInfo: { 
    typeName: 'Aluno',
    typeNamePlural: 'Alunos',
    title: { 
        type: #STANDARD,
        label: 'Aluno',
        value: 'Alunoid'
    }
  }   
}
annotate view ZC_ALUNO_VCD
    with 
{
    @UI.facet: [{ 
        id: 'Aluno',
        purpose: #STANDARD,
        type: #IDENTIFICATION_REFERENCE,
        label: 'Aluno',
        position: 10
    }]

    @UI: { 
        lineItem: [{ position: 10, label: 'ID do Aluno' }],
        identification: [{ position: 10, label: 'ID do Aluno' }]
    }
    Alunoid;
    
    @UI: { 
        lineItem: [{ position: 20, label: 'Primeiro Nome' }],
        identification: [{ position: 20, label: 'Primeiro Nome' }]
    }
    Nome1;
    
    @UI: { 
        lineItem: [{ position: 30, label: 'Último Nome' }],
        identification: [{ position: 30, label: 'Último Nome' }]
    }
    Nome2;
    
    @UI: { 
        lineItem: [{ position: 40, label: 'Idade' }],
        identification: [{ position: 40, label: 'Idade' }]
    }
    Idade;
    
    @UI: { 
        lineItem: [{ position: 50, label: 'Curso' }],
        identification: [{ position: 50, label: 'Curso' }]
    }
    Curso;
    
    @UI: { 
        lineItem: [{ position: 60, label: 'Duração Curso' }],
        identification: [{ position: 60, label: 'Duração Curso' }]
    }
    DuracaoCurso;
    
    @UI: { 
        lineItem: [{ position: 70, label: 'Status' }],
        identification: [{ position: 70, label: 'Status' }]
    }
    Status;
    
    @UI: { 
        lineItem: [{ position: 80, label: 'Gênero' }],
        identification: [{ position: 80, label: 'Gênero' }]
    }
    Genero;
    
    @UI: { 
        lineItem: [{ position: 90, label: 'Data de Nascimento' }],
        identification: [{ position: 90, label: 'Data de Nascimento' }]
    }
    DataNasc;
}
```