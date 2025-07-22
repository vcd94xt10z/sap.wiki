Esse exemplo mostra como garantir que um array de itens seja sempre um array, independente da entrada. Não encontrei uma forma de fazer 100% sem groovy script, só com message mapping (mesmo especificando o tag itens como minOccurs="0" maxOccurs="unbounded"). Também não encontrei solução pesquisando diretamente no Google, usando IA etc.

Cenários possíveis:
* XML sem itens
* XML com 1 item
* XML com 2 ou mais itens

iFlow (conecte as linhas de acordo com o cenário que deseja testar)

<img width="895" height="275" alt="image" src="https://github.com/user-attachments/assets/2caef877-e687-499d-a288-b6778564db4c" />

Message Mapping e arquivo XSD não são necessários, visto que vamos manter os mesmo campos do XML e do JSON.

XML to JSON  
<img width="652" height="447" alt="image" src="https://github.com/user-attachments/assets/c5ca32d7-42d8-455d-8cc1-113b4fbaaea5" />

ForceArray (Groovy)
```groovy
import com.sap.gateway.ip.core.customdev.util.Message;

import groovy.json.JsonOutput;
import groovy.json.JsonSlurper;

def Message processData(Message message) {
    def body = message.getBody(String.class)
    def jsonSlurper = new JsonSlurper()
    def jsonObject = jsonSlurper.parseText(body)

    // A lógica para verificar e criar o array vazio
    if (!jsonObject.root.Itens) { // Assumindo que 'root' sempre existe
        jsonObject.root.Itens = [] // Cria um array vazio para 'Itens'
    }

    // Converte o objeto JSON modificado de volta para uma string
    message.setBody(JsonOutput.toJson(jsonObject))
    
    return message
}
```

## Cenário 1 - XML sem Itens

Entrada   
```xml
<?xml version="1.0" encoding="UTF-8" ?>
 <root>
     <OrdemId>123</OrdemId>
     <NomeCliente>Teste</NomeCliente>
 </root>
```

Saída  
```json
{"root":{"OrdemId":"123","NomeCliente":"Teste","Itens":[]}}
```

## Cenário 2 - XML com 1 item

Entrada   
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<root>
  <OrdemId>123</OrdemId>
  <NomeCliente>Teste</NomeCliente>
  <Itens>
    <ItemId>1</ItemId>
    <Titulo>Teclado</Titulo>
  </Itens>
</root>
```

Saída  
```json
{"root":{"OrdemId":"123","NomeCliente":"Teste","Itens":[{"ItemId":"1","Titulo":"Teclado"}]}}
```

## Cenário 3 - XML com 2 ou mais itens

Entrada   
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<root>
  <OrdemId>123</OrdemId>
  <NomeCliente>Teste</NomeCliente>
  <Itens>
    <ItemId>1</ItemId>
    <Titulo>Teclado</Titulo>
  </Itens>
  <Itens>
    <ItemId>2</ItemId>
    <Titulo>Mouse</Titulo>
  </Itens>
</root>
```

Saída  
```json
{"root":{"OrdemId":"123","NomeCliente":"Teste","Itens":[{"ItemId":"1","Titulo":"Teclado"},{"ItemId":"2","Titulo":"Mouse"}]}}
```

Observação: Se preferir, pode suprimir o nó root no JSON, só precisa ajustar o arquivo do Groovy também.
