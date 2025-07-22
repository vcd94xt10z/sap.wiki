Cenários possíveis:
* XML sem itens
* XML com 1 item
* XML com 2 ou mais itens

iFlow (conecte as linhas de acordo com o cenário que deseja testar)

<img width="1055" height="283" alt="image" src="https://github.com/user-attachments/assets/9a2f9064-cc11-4a43-83eb-2a463b62de74" />

Message Mapping (use o mesmo arquivo na entrada e saída)
<img width="946" height="305" alt="image" src="https://github.com/user-attachments/assets/ccabc712-1c63-4186-9851-fb171e90152b" />

```xsd
<?xml version="1.0" encoding="UTF-8"?>
<xs:schema xmlns:xs="http://www.w3.org/2001/XMLSchema" elementFormDefault="qualified">
  <xs:element name="root">
    <xs:complexType>
      <xs:sequence>
        <xs:element name="OrdemId" type="xs:string"/>
        <xs:element name="NomeCliente" type="xs:string"/>
        <xs:element name="Itens" minOccurs="0" maxOccurs="unbounded">
          <xs:complexType>
            <xs:sequence>
              <xs:element name="ItemId" minOccurs="0" type="xs:string"/>
              <xs:element name="Titulo" minOccurs="0" type="xs:string"/>
            </xs:sequence>
          </xs:complexType>
        </xs:element>
      </xs:sequence>
    </xs:complexType>
  </xs:element>
</xs:schema>
```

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
