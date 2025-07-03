Crie um groovy script no seu iflow e coloque o seguinte código para pegar o XML do corpo da mensagem e converter em um JSON customizado, depois coloca esse JSON como corpo da mensagem.

```groovy
import com.sap.gateway.ip.core.customdev.util.Message
import groovy.xml.*

def Message processData(Message message) {
    def body = message.getBody(String)
    def xml = new XmlSlurper().parseText(body)

    // Mapeamento manual
    def json = [
        codigoMaterial : xml.materialCode.text(),
        tipoMaterial   : xml.materialType.text()
    ]

    // Converter para JSON string
    def jsonOutput = new groovy.json.JsonBuilder(json).toPrettyString()

    message.setBody(jsonOutput)
    return message
}
```