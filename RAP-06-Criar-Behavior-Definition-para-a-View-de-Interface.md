- Clique com o direito na sua view e crie um Behavior Definition 
- Implementation type: Managed

```abap
managed implementation in class zbp_i_aluno_vcd unique;
//strict ( 2 );

define behavior for ZI_ALUNO_VCD alias Aluno
persistent table zaluno_vcd
lock master
authorization master ( instance )
//etag master <field_name>
{
  create;
  update;
  delete;

  field ( numbering: managed, readonly ) Alunoid;

  mapping for zaluno_vcd {
    Alunoid      = alunoid;
    Nome1        = nome1;
    Nome2        = nome2;
    Idade        = idade;
    Curso        = curso;
    DuracaoCurso = duracao_curso;
    Status       = status;
    Genero       = genero;
    DataNasc     = data_nasc;
  }
}
```

- Salve e ative
- Crie a classe zbp_003_zi_cliente, salve e ative