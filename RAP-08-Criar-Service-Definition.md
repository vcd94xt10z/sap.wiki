- Crie uma Service Definition

```abap
@EndUserText.label: 'Service Definition para o Aluno'
define service ZEXPOSE_STUD_VCD {
  expose ZC_ALUNO_VCD;
}
```

- salve e ative