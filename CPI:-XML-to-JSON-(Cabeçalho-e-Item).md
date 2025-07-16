Para converter XML para JSON, garantindo que o campo para itens seja sempre array!

## Exemplo

De 
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<root>
  <ordemid>1</ordemid>
  <moeda>BRL</moeda>
  <itens>
    <itemid>1</itemid>
    <descricao>Pilha</descricao>
  </itens>	 
</root>
```

Para
```json
{
  "ordemid": "1",
  "moeda": "BRL",
  "itens": [
    {
     "itemid": "1",
     "descricao": "Pilha"
    }
  ]
}
```

## Procedimento

Adicione um conversor de XML para JSON  

<img width="377" height="112" alt="image" src="https://github.com/user-attachments/assets/4cb291e4-4dd6-463d-8930-6deb5210fab4" />

Desmarque o nó root

<img width="499" height="282" alt="image" src="https://github.com/user-attachments/assets/b76ebc9c-1bd9-4a70-a312-8161807c1805" />

Insira o groovy após a conversão para garantir que o nó itens será sempre um array, mesmo que tenha apenas 0, 1 ou mais itens   

```groovy
import com.sap.gateway.ip.core.customdev.util.Message;
import groovy.json.JsonBuilder
import groovy.json.JsonSlurper

def Message processData(Message message) {
    def body = message.getBody(String.class)
    def jsonSlurper = new JsonSlurper()
    def jsonObject = jsonSlurper.parseText(body)

    // Verifica se "itens" existe no JSON
    if (jsonObject.containsKey("itens")) {
        // Se "itens" existe e é um objeto (Map), transforma em um array com o objeto dentro
        if (jsonObject.itens instanceof Map) {
            def objetoParaArray = jsonObject.itens
            jsonObject.itens = [objetoParaArray]
        }
        // Se "itens" já é um array, não faz nada (já está no formato desejado)
        // Se "itens" é de outro tipo (ex: String, Number), você pode adicionar uma lógica aqui
        // para decidir como tratá-lo, talvez convertendo para um array vazio ou um array com o valor.
        // Por enquanto, o script só se preocupa com Map e não altera outros tipos.
    } else {
        // Se "itens" não existe, cria como um array vazio
        jsonObject.itens = []
    }

    // Converte o objeto Groovy de volta para JSON
    def jsonBuilder = new JsonBuilder(jsonObject)
    message.setBody(jsonBuilder.toPrettyString())

    return message
}
```

## Teste com 2 ou mais itens  
<img width="706" height="337" alt="image" src="https://github.com/user-attachments/assets/31410658-d1d0-4c13-93f8-d19905134489" />

## Teste com 1 item  
<img width="616" height="275" alt="image" src="https://github.com/user-attachments/assets/68a0a777-2f7b-4d94-a6e2-a61a2bdebac5" />

## Teste com 0 itens  
<img width="565" height="220" alt="image" src="https://github.com/user-attachments/assets/d3801820-59dc-419e-93d7-0ca826f38c7b" />
