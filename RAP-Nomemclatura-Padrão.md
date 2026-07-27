## View de interface

É a view que faz os selects nas tabelas, joins, associações, cases etc, renomeando os campos para nomes amigáveis em inglês ao invés de alemão. 
Usa o padrão CamelCase sendo a primeira letra de cada palavra maiúscula, siglas podem ser todas em maiúsculo. Essa view carrega todos os campos disponíveis, cabe o desenvolvedor criar outra view para escolher o que ele precisa.

Exemplo   
```abap
ZI_<nome da sua entidade>
ZI_CUSTOMER
```

Recomendações
* Não é consumida diretamente pela aplicação via oData
* Não possui anotações para a interface gráfica
* Responsável apenas com carregar todos os dados
* Não possui restrições, filtros, limitações etc

## View de Consumo ou projeção
É a view que escolhe quais campos você vai utilizar, dependendo da sua necessidade.

```abap
ZC_<nome da sua entidade>
ZC_CUSTOMER
```

Recomendações
* É consumida via oData
* Possui anotações para a interface gráfica
* Responsável por apresentar os dados para a aplicação
* Usa a view de interface como base (ZI_CUSTOMER por exemplo).
* Pode ter filtros (WHERE) e parâmetros

## Service Definition
Objeto responsável por expor quais entidades podem ser consumidas no serviço oData

```abap
ZUI_<ID do App>  
ZUI_GESTAO_CLIENTES  
  
Caso para APIs  
ZAPI_<ID do App)  
ZAPI_GESTAO_CLIENTES  
```

## Service Binding
Objeto para decidir qual versão do serviço oData será disponibilizada  
  
Mesmo nome do Service Definition mas com o sufixo da versão:
```abap
<Service Definition>_02 para oData v2  
<Service Definition>_04 para oData v4  
```
 
## Behavior Definition
Mesmo nome da CDS View de interface ou consumo

## Metadata Extension
Mesmo nome da CDS View de interface ou consumo

## Tabelas de banco
```abap
ZZA_<entidade>  
ZZA_CUSTOMER para tabelas normais
  
ZZD_<entidade>  
ZZD_CUSTOMER para tabelas de rascunho  
```


