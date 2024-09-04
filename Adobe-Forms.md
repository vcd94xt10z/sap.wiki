## Pré-requisitos
- SAP GUI
- Adobe LiveCycle Designer(ALD)
- Java AS (Application Server)
- ADS ( Adobe Document Service ) configurado no servidor Java, destinations etc

## Instalação
2187332 - Adobe LiveCycle Designer 11.0 - Instalação/Patch

## Transação SFP
Transação onde você cria as interfaces (parâmetros de entrada, saída, variáveis globais, forms etc), parecido
com o SmartForms.

Você também cria o form de fato. Porém, o design é feito dentro do Adobe LiveCycle Designer, que abre dentro da
transação SFP.

# Tutoriais
https://www.youtube.com/watch?v=9YK8S2xefzU

## Links
Adobe LiveCycle Designer(ALD)  
https://www.sapvista.com/sap-ald-download-install-guide  

Segundo o post abaixo, não é possível usar o Adobe sem um servidor Java AS rodando ADS ( Adobe Document Service )  
https://community.sap.com/t5/technology-q-a/quot-invalid-http-connection-ads-quot/qaq-p/10546693  

https://www.laurix.com/post/abap/forms/check-ads-installation/  

Adobe Document Services ADS Configuration for SAP NetWeaver 7.5 (S/4HANA)  
https://www.youtube.com/watch?v=SDbvKNJwSHA  

Manual  
https://drive.google.com/file/d/1thmwSngCNFYj1PuHjUOGkbNuRHNrPGkI/view  

## Testar funcionamento do Adobe Forms  
Programas para testar  
* FP_TEST_00
* FP_PDF_TEST_00

## End of support
Application Server Java within SAP NetWeaver 7.50 will be supported in mainstream maintenance to end of 2027.  
Extended maintenance will be offered until end of 2030.  

O serviço de nuvem substitui a solução local anterior
Para muitas empresas que usam o SAP NetWeaver Application Server (AS) Java, o anúncio da SAP de que oferecerá manutenção apenas para esse componente até o final de 2027 traz consigo um problema. Isso ocorre porque o SAP Interactive Forms by Adobe (= Adobe Document Service), um componente importante, é executado nele. Criar e imprimir documentos é um serviço crítico para os negócios, o que significa que o uso contínuo de formulários interativos é essencial para os processos de negócios em muitas empresas.

Para continuar usando formulários, a SAP recomenda migrar para o SAP Forms Service by Adobe, um serviço de nuvem baseado na Business Technology Platform. Não há planos para uma solução local como produto sucessor. Isso significa que as empresas que continuarem a depender de formulários interativos após 2027 (ou 2030 - com um custo adicional para Manutenção Estendida) terão que migrar para a nuvem.

Neste contexto, o grupo de usuários SAP de língua alemã DSAG já observou que há problemas com o desempenho da nova solução, bem como várias perguntas sem resposta sobre a migração de serviços existentes e aponta que interrupções ou mesmo interrupções no sistema de formulários dentro de um processo complexo de produção e logística podem facilmente levar a danos na casa dos milhões. O DSAG, portanto, publicou uma declaração detalhada. 
 
https://dsag.de/leistungen/wissen/sap-leitfaeden/

Fontes  
https://www.clavis.biz/en/news-detail-en/sap-ads-maintenance-end-2027  
https://me.sap.com/notes/1648480  