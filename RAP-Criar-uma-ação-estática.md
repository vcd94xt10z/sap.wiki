Uma ação estática não precisa estar vinculada com uma instância, ela é independente, avulsa.

Para criar, siga os passos

Behavior Definition Interface
```abap
static action criarOrdem;
```

Behavior Definition Consumo
```abap
use action criarOrdem;
```

Anotações para colocar o botão na tela (Coloque na CDS View de Consumo ou em uma Metadata Extension)
```abap
@UI: {
	selectionField: [{ position: 10 }],
	lineItem: [{ position: 10, label: 'ID Ordem' },
	{ type: #FOR_ACTION, dataAction: 'criarOrdem', label: 'Criar Ordem' }],
	identification: [{ position: 10, label: 'ID Ordem' }, 
	{ type: #FOR_ACTION, dataAction: 'criarOrdem', label: 'Criar Ordem' }]
}
@EndUserText.label: 'ID Ordem'
key Soid,
```

Ao criar a ação, no arquivo "Behavior Definition Interface", vai dar um aviso no nome da ação, clique no aviso para criar o método.

Pronto, agora é só colocar a sua lógica dentro do método