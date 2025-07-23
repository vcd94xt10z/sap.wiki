Se você precisa validar a entrada da sua integração, esse exemplo mostra como validar se a entrada:
- Esta vazia
- é JSON Array
- é JSON Array com ao menos 1 elemento
- Se o objeto JSON tem os campos obrigatórios

Após validar, armazena um JSON em uma propriedade para ser validado na etapa seguinte, em um Router.

iFlow  
<img width="441" height="389" alt="image" src="https://github.com/user-attachments/assets/8cb4c721-c351-4688-83ca-2721a161681d" />

Crie um Groovy no inicio do iFlow (Check Input)   
```groovy
import com.sap.gateway.ip.core.customdev.util.Message;
import groovy.json.JsonSlurper;
import groovy.json.JsonOutput;

def Message processData(Message message) {
    def body = message.getBody(String.class);
    def errors = []; 
    
    def requiredFields = ['Id','Nome'];
            
    message.setProperty("validationErrors","");

    if (body == null || body.trim().isEmpty()) {
        errors.add("Input Vazio: O payload da mensagem está vazio.");
        message.setProperty("validationErrors", JsonOutput.toJson(errors));
        return message;
    }

    try {
        def jsonSlurper = new JsonSlurper();
        def parsedInput = jsonSlurper.parseText(body);

        if (!(parsedInput instanceof List)) {
            errors.add("Formato Inválido: O input não é um array JSON válido.");
        }else if(parsedInput.size() == 0){
            errors.add("Formato Inválido: O input é um array JSON vazio");
        } else {
            def jsonArray = parsedInput;
            
            for (int i = 0; i < jsonArray.size(); i++) {
                def jsonObject = jsonArray[i];

                if (!(jsonObject instanceof Map)) {
                     errors.add("Formato Inválido: O item " + i + " do array não é um objeto JSON.");
                     continue;
                }

                def missingFields = [];
                for (def field : requiredFields) {
                    if (!jsonObject.containsKey(field)) {
                        missingFields.add(field);
                    }
                }

                if (!missingFields.isEmpty()) {
                    errors.add("Campos Ausentes: O item " + i + " do array não possui os campos obrigatórios: " + missingFields.join(', ') + ".");
                }
            }
        }
    } catch (Exception e) {
        errors.add("Erro de Parsing JSON: " + e.getMessage());
    }

    if(errors.size() > 0){
        message.setProperty("validationErrors", JsonOutput.toJson(errors));
    }

    return message;
}
```

Crie um Route após o Groovy (Are there any errors?)   

Expression Type: Non-XML
Condição para Continuar: ${property.validationErrors.trim()} = '""' or ${property.validationErrors.trim()} = ''
Explicação: a propriedade validationErrors deve estar vazia para continuar

<img width="886" height="140" alt="image" src="https://github.com/user-attachments/assets/6d18ba85-f967-404b-a904-d9cdfbdf4f57" />

Em caso de erro, crie um Content Modifier com essas informações (Build Error Message)   
<img width="959" height="260" alt="image" src="https://github.com/user-attachments/assets/322d9013-1e27-49a2-b866-7190cee90805" />

<img width="552" height="179" alt="image" src="https://github.com/user-attachments/assets/cab932c9-1d21-4486-8a5b-d1e521f80dec" />

Após modificar a mensagem com as informações do erro, basta encerrar a mensagem
