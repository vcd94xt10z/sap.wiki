Operação de leitura
```abap
READ ENTITIES OF ZI_log_p001 IN LOCAL MODE
     ENTITY Log
     FIELDS ( Hora ) WITH CORRESPONDING #( keys )
     RESULT DATA(lt_log).
```

Operação de Criação
```abap
```

Operação de modificação
```abap
MODIFY ENTITIES OF zi_log_p001 IN LOCAL MODE
      ENTITY Log
      UPDATE
      FIELDS ( Hora ) WITH VALUE #( ( %tky = ls_log-%tky Hora = sy-uzeit ) ).
```

Operação de remoção
```abap
```