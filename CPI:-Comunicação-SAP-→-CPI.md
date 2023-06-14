# Parte CPI

* Crie seu iFlow e faça o deploy
* Baixe o arquivo WSDL usado no iFlow como entrada de dados para usar mais tarde no SAP
* No monitoramente, copie a URL gerada e guarde para usar mais tarde no SAP

# Parte SAP

Na SE80, selecione o pacote onde deseja criar o serviço

Clique com o direito no pacote Create -> Enterprise Service

![image](https://github.com/vcd94xt10z/sap/assets/1169971/cccc0a9b-83b1-4f5c-b1ee-c3fae5162751)

* Selecione "Service Consumer"
* External WSDL
* Local File
* Informe o WSDL que deseja Consumir
* Selecione uma request ou objeto local, informe um prefixo, exemplo ZCL_
* Completar

O SAP vai criar o serviço e uma classe com métodos para usar o serviço no ABAP, ative tudo.

Acesse a transação SOAMANAGER
* Aba Service Administration > Web Service Configuration
* No filtro, informe o nome da classe gerada, exemplo ZCL_CO_CALCULATOR_SOAP e aperte ENTER
* Clique no nome da classe retornada no resultado
* Clique em Criar > Manual Configuration
* Nome da porta lógica: exemplo "CPI_DEV"
* Informe o usuário e senha se houver
* Informe a URL completa do serviço a ser consumido, exemplo https://5cc0d326trial.it-cpitrial06-rt.cfapps.us10-001.hana.ondemand.com/cxf/test02
* Message ID Protocol: SAP Message ID
* Data Transfer Score: Basic Data Transfer
* Finish
* Você pode testar a conexão com a URL do serviço clicando no botão de teste ou ping. 
Caso você receba o erro ICM_HTTP_HOST_UNKNOW, informe o BASIS sobre o problema.


Pronto, agora você pode testar na SE80, encontrando o service consumer e executando. 
Ele vai pedir a porta lógica e o XML que você pode modificar antes de executar.
