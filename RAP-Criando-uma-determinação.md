Uma determinação pode ser usada para definir um campo a um campo quando outro for modificado

Behavior Definition da Interface

```abap
determination setHora on save { field Data; }
```
Clique no aviso para criar o método setHora

Método
```abap
METHOD setHora.
    READ ENTITIES OF ZI_log_p001 IN LOCAL MODE
     ENTITY Log
     FIELDS ( Hora ) WITH CORRESPONDING #( keys )
     RESULT DATA(lt_log).

     LOOP AT lt_log INTO DATA(ls_log).

     MODIFY ENTITIES OF zi_log_p001 IN LOCAL MODE
      ENTITY Log
      UPDATE
      FIELDS ( Hora ) WITH VALUE #( ( %tky = ls_log-%tky Hora = sy-uzeit ) ).

     ENDLOOP.
  ENDMETHOD.
```

Pronto, ao modificar o campo Data, quando o registro for salvo, o sistema vai passar no método e setar o campo Hora.