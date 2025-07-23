Para tratar erros em um iFlow, você pode seguir basicamente de duas maneiras:
1 Lançar uma exceção e tratar em um "Exception Subprocess"
2 Não lançar exceções, validar erros e setar uma propriedade com uma mensagem de erro ou algo semelhante. Depois verificar se o erro ocorreu, gerar uma resposta de erro ao usuário e encerrar a mensagem.

## Modo 1: Lançar Exceção
Nesse modo, quando uma exceção é lançada, o CPI pode seguir dois caminhos:
Exception Subprocess existe?
- Sim: Você pode fazer o tratamento do erro, colocando um groovy, um content modifier etc. Porém, após entrar no Exception Subprocess, não há como voltar ao iflow novamente, você só pode encerrar a mensagem ou deixar o erro se propagar, resultando em um erro 500 genérico
- Não: Um erro 500 genérico será emitido, falando para o usuário olhar o log.

Quando uma exceção é lançada, o iFlow inteiro é interrompido. Se você quiser isolar uma parte da sua integração, para que ela não pare quando uma exceção ocorrer, crie um iFlow novo e isole a lógica lá. Depois chame esse iFlow dentro do iFlow Principal, usando ProcessDirect. Recomendo sempre encerrar a mensagem ao invés de deixar o erro se propagar, exemplo:   
<img width="409" height="149" alt="image" src="https://github.com/user-attachments/assets/d8adfc0c-5c1a-4e93-a65f-2dc00e33ad38" />

Note que a bolinha "End 5" encerra a mensagem, não use o "Error End" porque senão a exceção vai ocorrer no iFlow principal também.

Exemplo de Groovy para lançar uma exceção (Em qualquer lugar do iFlow)    
```groovy
import com.sap.gateway.ip.core.customdev.util.Message;
import groovy.json.JsonSlurper;

def Message processData(Message message) {
    def jsonPayload = message.getBody(java.lang.String);
    def jsonSlurper = new JsonSlurper();
    def parsedJson  = jsonSlurper.parseText(jsonPayload);
    def pedido      = parsedJson.Pedidos;
    
    // Array com os nomes dos campos obrigatórios
    def requiredFields = [
        "Id",
        "Cliente",
        "Data"
    ];

    def missingFields = [];

    for (String field : requiredFields) {
        if (!pedido.containsKey(field)) {
            missingFields << field;
        }
    }

    if (!missingFields.isEmpty()) {
        def errorMessage = "Os seguintes campos obrigatórios não foram informados no JSON de entrada: " + missingFields.join(", ");
        throw new RuntimeException(errorMessage);
    }

    message.setProperty("data.Payload1", jsonPayload);

    return message;
}
```

Groovy para tratar (Dentro do Exception Subprocess)    
```groovy
import com.sap.gateway.ip.core.customdev.util.Message;

import groovy.json.JsonOutput;

def Message processData(Message message) {
    def fullErrorMessage = ""
    
    def newJson            = [];
    def caughtException    = message.getProperty("CamelExceptionCaught");
    
    if (caughtException != null) {
        if (caughtException instanceof Exception) {
            fullErrorMessage = caughtException.getMessage();
        }else{
            fullErrorMessage = caughtException.toString();
        }
        
        def startIndex = fullErrorMessage.indexOf("RuntimeException: ");
        if (startIndex != -1) {
            startIndex += "RuntimeException: ".length();
            def endIndex = fullErrorMessage.indexOf("@ line", startIndex);
            if (endIndex != -1) {
                fullErrorMessage = fullErrorMessage.substring(startIndex, endIndex).trim();
            } else {
                fullErrorMessage = fullErrorMessage.substring(startIndex).trim();
            }
        } else {
            if (fullErrorMessage.contains("Exception: ")) {
                 fullErrorMessage = fullErrorMessage.substring(fullErrorMessage.indexOf("Exception: ") + "Exception: ".length()).trim();
            }
        }
        
        newJson = [
            "errorMessage": fullErrorMessage
        ];
    }else{
        newJson = [
            "errorMessage": "Erro interno"
        ];
    }
    
    body = JsonOutput.toJson(newJson);
    message.setBody(body);
    
    return message;
}
```

## Modo 2: Não lançar exceção, validar e usar um Router para encerrar a mensagem com erro
Nesse modo, você vai validar, seja usando Groovy + Router ou Router direto (se for simples a validação) os erros. Como nenhuma exceção será lançada, você tem mais controle no iFlow, pode ligar a seta do Router aonde quiser e fazer caminhos alternativos.

Exemplo: Você valida o que quiser dentro do Groovy, a entrada do usuário e seta uma propriedade com o erro  
<img width="462" height="328" alt="image" src="https://github.com/user-attachments/assets/c552fec2-50ac-4f89-bf24-0056990140d2" />

Depois basta fazer um Router e verificar se o erro existe ou não. Se existe, basta gerar uma mensagem de erro personalizada e encerrar a mensagem  
<img width="1296" height="145" alt="image" src="https://github.com/user-attachments/assets/3d498412-e503-4d5c-9fce-2e488b1bac23" />

## Observações
- Você pode fazer um bloco try catch dentro de um Groovy para tratar erros
- Alguns adaptadores tem um flag onde você pode decidir se quer lançar uma exceção em caso de erro
- É recomendado sempre fazer um tratamento de erro com Exception Subprocess independente de qualquer coisa, para pegar uma possível Exceção em qualquer lugar no iFlow, e dar uma mensagem amigável para quem estiver consumindo o iFlow, junto com um status HTTP adequado (400, 404, 500 etc.)
