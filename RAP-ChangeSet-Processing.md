ChangeSet é a modificação que você pode fazer em mais de um registro no RAP

Exemplo:
* crie um botão "action" para atualizar algum campo no seu Behavior Definition de Interface

```abap
action atualizarStatus;
```

* use o botão modificando sua Behavior Definition de Consumo

```abap
use action atualizarStatus;
```

* crie o método
* Coloque a seguinte anotação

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
  "tableSettings": {
    "multiSelect": true
  }
}
```