Permite que você faça validações em mais de um registro ao mesmo tempo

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
    IF <ls_cliente>-tipo = 12.
      APPEND VALUE #( %tky = <ls_cliente>-%tky ) TO failed-cliente.
      APPEND VALUE #( %tky = <ls_cliente>-%tky %msg = new_message_with_text( severity = if_abap_behv_message=>severity-error text = <ls_cliente>-Nome && ' tem tipo 12, o que é um problema!' ))
TO reported-cliente.
    ELSE.
      <ls_cliente>-Status = abap_true.
    ENDIF.
  ENDLOOP.

  IF failed-cliente is initial.
    MODIFY ENTITIES OF ZI_CLIENTE IN LOCAL MODE
    ENTITY Cliente
    UPDATE FIELDS( Status ) WITH CORRESPONDING #( lt_cliente ).
  endif.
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
        invocationGrouping: #ISOLATED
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