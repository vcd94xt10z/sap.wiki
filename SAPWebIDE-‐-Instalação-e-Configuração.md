O SAP Web IDE pode ser usado para criar e modificar Apps Fiori na versão antiga, que não é suportada no VSCode ou no BAS.

Guia oficial  
https://help.sap.com/docs/web-ide/sap-web-ide-full-stack/install-sap-web-ide-personal-edition

1) Baixe e instale o Java 7 (tem que ser essa versão senão não funciona!)

2) Baixe o zip do SAP Web IDE  
https://tools.hana.ondemand.com/#sapui5

3) Extraia no C:\SAPWebIDE

4) Execute o arquivo C:\SAPWebIDE\eclipse\orion.exe  
Uma janela da linha de comando vai ficar aberta, apenas minimize

5) Acesse pelo navegador, de preferencia um moderno como Google Chrome  
http://localhost:8080/webide/index.html

6) Crie uma conta local e faça login

7) Crie o arquivo de destination do seu ambiente conforme modelo  
https://help.sap.com/docs/web-ide/sap-web-ide-full-stack/connect-remote-systems-in-sap-web-ide-personal-edition  
Local: C:\SAPWebIDE\eclipse\config_master\service.destinations\destinations

Exemplo

```abap
Description=NPL description
Type=HTTP
TrustAll=true
Authentication=NoAuthentication
Name=NPL
ProxyType=Internet
URL=https://vhcalnplci:44300
WebIDEUsage=odata_abap,odata_gen,ui5_execute_abap,dev_abap,bsp_execute_abap,odata_xs
WebIDESystem=NPL
WebIDEEnabled=true
sap-client=001
```

Ao tentar estender um App standard no MiniSAP ECC, criando um projeto de extensão e colocando um botão simples ou um alert no controller, o deploy deu certo mas o App Z com estensão não funciona, gerando vários erros no console. 