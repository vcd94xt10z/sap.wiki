Modifique os objetos

Anotação  
```abap
@UI: { 
        lineItem: [
            { position: 70, label: 'Status' },
            { type: #FOR_ACTION, dataAction: 'admitir', label: 'Admitir' }
        ],
        identification: [
            { position: 70, label: 'Status' },
            { type: #FOR_ACTION, dataAction: 'admitir', label: 'Admitir' }
        ] 
    }
    Status;
```

Behavior Definition Interface
```abap
action( features : instance ) admitir result[1] $self;
```

Behavior Definition Consumo
```abap
use action admitir;
```

Crie um novo método na classe (clique no aviso)  

```abap
METHOD admitir.
  MODIFY ENTITIES OF zi_aluno_vcd IN LOCAL MODE
  ENTITY Aluno
  UPDATE
  FIELDS ( Status )
  WITH VALUE #( FOR key in keys ( %tky = key-%tky Status = 'X' ) )
  FAILED failed
  REPORTED reported.
  
  READ ENTITIES OF zi_aluno_vcd IN LOCAL MODE
  ENTITY Aluno
  ALL FIELDS WITH CORRESPONDING #( keys )
  RESULT DATA(alunos).
  
  result = VALUE #( FOR aluno in alunos ( %tky = aluno-%tky %param = aluno ) ).
ENDMETHOD.
```

- teste

