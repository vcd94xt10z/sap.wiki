Até o momento, não encontrei uma forma de validar o body sem groovy script. Procurei na internet, usando IA, etc, tudo que tentei fazer direto no Router não funciona.

Segue exemplo usando Groovy Script

```groovy
import com.sap.gateway.ip.core.customdev.util.Message;

def Message processData(Message message) {
    def messageBody = message.getBody();
    def body        = '';
    
    if (messageBody instanceof org.apache.camel.converter.stream.InputStreamCache) {
        body = messageBody.getText('UTF-8');
    }else{
        body = messageBody.toString();
    }
    
    message.setProperty("emptyBody",'0');
    if(body == ""){
        message.setProperty("emptyBody",'1');
    }
    
    return message;
}
```

![image](https://github.com/user-attachments/assets/2ad175a7-63f1-4d8b-9640-8e22a14b13dc)
