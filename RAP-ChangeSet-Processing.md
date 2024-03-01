ChangeSet é a modificação que você pode fazer em mais de um registro no RAP

Exemplo:
* Crie um botão "action" para atualizar algum campo no seu Behavior Definition de Interface

```abap
action atualizarStatus;
```

* Use o botão modificando sua Behavior Definition de Consumo

```abap
use action atualizarStatus;
```

* Crie o método clicando no aviso e coloque o código para atualizar os registros

```abap
METHOD atualizarStatus.
  READ ENTITIES OF ZI_CLIENTE IN LOCAL MODE.
  ENTITY Cliente
  ALL FIELDS WITH CORRESPONDING #( keys )
  RESULT DATA(lt_cliente)
  FAILED failed.

  LOOP AT lt_cliente ASSINING FIELD-SYMBOL(<ls_cliente>).
    <ls_cliente>-Status = abap_true.
  ENDLOOP.

  MODIFY ENTITIES OF ZI_CLIENTE IN LOCAL MODE
  ENTITY Cliente
  UPDATE FIELDS( Status ) WITH CORRESPONDING #( lt_cliente ).
ENDMETHOD.
```

* Coloque a seguinte anotação na sua Metadata Extensions

```abap
@UI: {
  lineItem: [
     {
        position: 10,
        label: 'Atualizar Status',
        type: #FOR_ACTION,
        dataAction: 'atualizarStatus',
        invocationGrouping: #CHANGE_SET
     }
  ]
}
```
* crie uma aplicação Fiori Element - List Report Page e consuma o serviço
* No arquivo manifest, faça a modificação nas configurações "pages", após "settings"

```json
{
  "settings": {},
  "tableSettings": {
    "multiSelect": true
  }
}
```