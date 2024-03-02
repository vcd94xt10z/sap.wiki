Behavior Defintion da Interface

```abap
static factory action createInstance[1];
```

Clique no aviso, crie o método

```abap
METHOD createInstance.
  MODIFY ENTITIES OF zi_cliente IN LOCAL MODE
  ENTITY Cliente
  CREATE FROM VALUE #( FOR <instance> IN keys (
    %cid = <instance>-%cid
    Nome = 'teste'
    Email = 'teste@teste.com'
    %control = VALUE #(  
      Nome = if_abap_behv=>mk-on
      Email = if_abap_behv=>mk-off
    )
    )
   MAPPED mapped
   FAILED failed
   REPORTED reported.
ENDMETHOD.
```

Behavior Definition de Projeção

```abap
use action createInstance;
```

Metadata Extensions
```abap
{type: #FOR_ACTION, dataAction: 'createInstance', label: 'Criar instancia'}
```