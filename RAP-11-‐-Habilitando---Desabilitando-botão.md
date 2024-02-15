```abap
METHOD get_instance_features.
    READ ENTITIES OF zi_aluno_vcd IN LOCAL MODE
    ENTITY Aluno
    FIELDS ( Status ) WITH CORRESPONDING #( keys )
    RESULT DATA(alunos)
    FAILED failed.

    result =
    VALUE #(
    FOR aluno IN alunos
    LET statusval = COND #(
        WHEN aluno-Status = abap_true
        THEN if_abap_behv=>fc-o-disabled
        else if_abap_behv=>fc-o-enabled
    )
    IN ( %tky = aluno-%tky %action-admitir = statusval ) ).
  ENDMETHOD.
```