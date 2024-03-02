Na sua Behavior Definition da Interface

```abap
factory action copiarCliente[1];
```

Clique no aviso para criar o método na classe copiarCliente

```abap
METHOD copiarCliente.
  DATA: lt_cliente TYPE TABLE FOR CREATE zi_cliente.

  READ ENTITIES OF zi_cliente IN LOCAL MODE
  ENTITY Cliente
  ALL FIELDS WITH CORRESPONDING #( keys )
  RESULT DATA(lt_cliente)
  FAILED failed.

  LOOP AT lt_cliente ASSINING FIELD-SYMBOL(<ls_cliente>).
    APPEND VALUE #( %cid = keys[ KEY entity %key = <ls_students>-%key ]-%cid
                   %is_draft = keys[ KEY entity %key = <ls_students>-%key ]-%param-%is_draft 
                   %data = CORRESPONDING #( <ls_cliente> EXCEPT ClienteID ))
                 TO lt_cliente ASSIGNING FIELD-SYMBOL(<ls_newStudent>).
  ENDLOOP.

  " comente a linha %is_draft se não quiser trabalhar com rascunho

  " Criar cópia
  MODIFY ENTITIES OF zi_cliente IN LOCAL MODE
  ENTITY Cliente
  CREATE FIELDS ( ClienteID Nome Email )
  WITH lt_cliente 
  MAPPED DATA( mapped_create ).

  mapped-cliente = mapped_create-cliente.
ENDMETHOD.
```

Na sua Behavior Definition de Consumo

```abap
use action copiarCliente;
```

No metadata annotation

```abap
@UI: {
  lineItem: [
  {position: 10},
  {type: #FOR_ACTION, dataAction: 'copiarCliente',label:'Copiar Cliente'}
  ]
}
```



