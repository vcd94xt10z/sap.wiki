Pendências para aprender
- Criar anexos pelo groovy
- Log pelo groovy
- Copiar uma integração do discovery
- Exportar iflow
- Importar iflow
- Looping Process Call
- XMLSlurper
- JSONSlurper

CPI é um sistema no BTP que permite fazer integrações entre sistemas, seja SAP ou não SAP.

## Camel Message Model
A integração é baseada no Camel Message Model, são 3 partes:
* Cabeçalhos: são os cabeçalhos HTTP que serão usados nas requisições durante a execução da integração
* Propriedades: São como se fossem variáveis que podem ser usadas durante a execução da integração
* Corpo: É o corpo da mensagem, pode ter um XML, JSON etc. O formato mais compatível com os recursos do CPI é XML, porém você pode a qualquer momento converter XML para outro formato como JSON, CSV etc e vice versa.

## Steps disponíveis
* Sender: Sistema que inicia a comunicação
* Receiver: Sistema que recebe a comunicação
* Content Modifier: permite modificar a mensagem (cabeçalho, propriedade e corpo)
* Groovy Script: permite fazer praticamente tudo que a parte visual faz, porém via código estilo Java mas tem sua sintaxe especifica.
* Request Reply: permite fazer requisições com outros sistemas. Para se comunicar com outro sistema, é necessário se ligar a um Receiver, quando a seta for ligada, você poderá informar qual o tipo de conexão (adaptador) será usado como HTTP, oData etc.
* General Spliter: Divide uma mensagem em duas ou mais. Exemplo, você tem um array (Vários tags XML com as informações dos clientes) de clientes para criar e quer chamar uma API que cria apenas 1 cliente por vez. Você pode dividir esse XML e o CPI vai criar uma mensagem por cliente.
* Gather: Unifica duas ou mais mensagens em uma única mensagem. Exemplo, criou 3 clientes em mensagens separadas e no final, quer aprender como resposta, uma lista de códigos de clientes gerados
* Start/End Message: Inicia ou termina uma mensagem
* Start/End Event: Inicia ou termina um evento (como se fosse um mini iFlow dentro de um iFlow pai)
* Integration Process: Onde você constrói a integração
* Local integration process: Tem a mesma função do Integration Process porém, é usado para separar a complexidade de um iFlow quando você tem muita coisa acontecendo dentro do mesmo lugar. Dessa forma, você consegue criar um processo separado do principal e depois só conectar ambos numa só timeline usando um Process Call
* Process Call: Chama um Local integration process
* Converters: Converte um formato para outro, é possível mudar algumas configurações durante a conversão
* Timer: Permite que seu iFlow seja iniciado a partir de um temporizador, como se fosse um crontab
* Message Mapping: Permite mapear campos de um XML de entrada para outro XML de saída usando XSD
* Encoders/Decoders: Converte o corpo da mensagem de um formato para outro, como base64.

## Processo geral
* Criar o iFlow
* Fazer o deploy
* Testar a integração
* Se quiser ver detalhadamente, passo a passo o que esta acontecendo na integração, você pode ligar o trace e executar. Após a execução, você consegue acessar todos os logs pelo painel

## Simulação
É possível simular uma integração ou um pedaço do iflow usando simulações, basta definir nas setas o ponto de inicio, ponto de fim, estabelecer o input da mensagem e rodar a simulação. Dessa forma, você consegue testar o iflow sem fazer o deploy.

Pontos já mapeados
* Gerar URL para iniciar a integração (deploy)

Fazer artigo avulso passo a passo
* Criar um artigo para cada recurso do CPI, exemplo CPI: Content Modifier
* Debugar integração para resolver erros e conferir dados
* Registrar serviço oData v2
* Registrar serviço oData v4
* Converter JSON para XML
* Converter XML para JSON
* Mapear XML para XML
* Dividir array XML em várias requisições
* Unificar duas ou mais requisições (como a barra de sincronização do RUP)
* Bifurcar chamadas (asincrono) (multicast)
* Chamar requisição sem espera de resposta
* Chamar requisição com espera de resposta
* Fazer duas versões de cada tutorial, uma groovy e outra visual (se aplicável)
* Fazer requisição HTTP
* Fazer requisição HTTPS
* Fazer requisição SOAP
* Chamar API SAP
* Validar se body esta vazio
* Validar campos obrigatórios
* Tratamento de erros
* Groovy: Fazer loop
* Groovy: Declarar variaveis, métodos, POO etc