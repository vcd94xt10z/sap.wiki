## Pré-requisitos obrigatórios
- Adobe LiveCycle Designer (ALD), é o programa onde você cria e modifica seu formulário, fora do SAP GUI

## Pré-requisitos para ambientes on premise sem usar o BTP
- SAP GUI (transação SFP para fazer upload do arquivo)
- Java AS (Application Server)
- ADS (Adobe Document Service) configurado no servidor Java, destinations etc

## Instalação
2187332 - Adobe LiveCycle Designer 11.0 - Instalação/Patch

## Transação SFP
Transação onde você cria as interfaces (parâmetros de entrada, saída, variáveis globais, forms etc), parecido
com o SmartForms.

Você também cria o form de fato. Porém, o design é feito dentro do Adobe LiveCycle Designer, que abre dentro da
transação SFP.

# Tutoriais
https://www.youtube.com/watch?v=9YK8S2xefzU   
https://www.youtube.com/watch?v=vltuq-Zoy-U&list=PLM3lhmHjSeIRGW2wM3DxT82_1kTC7pdSu&index=2    

## Links
Adobe LiveCycle Designer (ALD)  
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

## Problemas conhecidos / Bugs
Quando for criar seus forms, alguns bugs podem ocorrer no processo
- Para inserir uma tabela no formulário a partir de uma tabela interna, simplesmente arraste ela para o formulário, não é necessário mexer em nada para que ela funcione, inclusive, ela vai gerar páginas automaticamente conforme mais linhas a tabela tem! As vezes você arrasta e não funciona. Nesse caso, tente novamente, feche e abre o editor, reinicia o PC etc.
- Quando você alterna em abas, a largura das células de uma tabela simplesmente diminui sem mexer em nada! Nesses casos, basta dar um control Z, evite de ficar mudando de abas dentro do editor sem necessidade.

## Resumo On Premise x Cloud
Para criar um Adobe Forms, você só precisa do editor que é o Adobe LiveCycle Designer, independente se é ambiente on premise com SAP GUI ou Public Cloud, sem SAP GUI. A única coisa que você precisa é do arquivo .xdp gerado, com esse arquivo você tem dois caminhos:
- Fazer upload na transação SFP (quando o SAP GUI esta disponível)
- Fazer upload no App "Maintain Form Templates" no Fiori Launchpad

Para chamar o Adobe Forms, seria via ABAP ou API

```abap
DATA: lv_fm_name   TYPE rs38l_fnam,
      ls_docparams TYPE sfpdocparams,
      ls_formoutput TYPE fpformoutput,
      lv_pdf       TYPE xstring.

* 1. Descobre o Nome da Função gerada pelo Adobe Form criado na transação SFP ou BTP
CALL FUNCTION 'FP_FUNCTION_MODULE_NAME'
  EXPORTING
    i_name     = 'Z_MEU_ADOBE_FORM'
  IMPORTING
    e_funcname = lv_fm_name.

* 2. Abre o Job de Impressão (pedindo para retornar o PDF em XSTRING e não mandar para impressora física)
ls_docparams-getpdf = 'X'.
CALL FUNCTION 'FP_JOB_OPEN'
  CHANGING
    c_outputparams = ls_docparams.

* 3. Chama a Função gerada passando os dados
CALL FUNCTION lv_fm_name
  EXPORTING
    /bobf/s_doc_parameters = ls_docparams
    iv_id                  = iv_sales_order " Seu parâmetro de negócio
  IMPORTING
    e_formoutput           = ls_formoutput.

* 4. Fecha o Job
CALL FUNCTION 'FP_JOB_CLOSE'.

* O binário do PDF está em: ls_formoutput-pdf (tipo xstring)
```

Via Fiori
```xml
<mvc:View
    controllerName="com.minhaempresa.controller.Detail"
    xmlns:mvc="sap.ui.core.mvc"
    xmlns="sap.m">
    <Page title="Detalhes do Pedido">
        <content>
            <!-- Conteúdo da sua tela -->
        </content>
        <footer>
            <Bar>
                <contentRight>
                    <Button text="Imprimir / Visualizar PDF" icon="sap-icon://pdf" press="onPrintPDF"/>
                </contentRight>
            </Bar>
        </footer>
    </Page>
</mvc:View>
```

```javascript
"sap/ui/core/mvc/Controller",
    "sap/m/MessageToast"
], function (Controller, MessageToast) {
    "use strict";

    return Controller.extend("com.minhaempresa.controller.Detail", {

        onPrintPDF: function () {
            var sSalesOrderId = "0000000022"; // ID obtido dinamicamente da tela

            // Monta a URL do serviço OData que aponta para o GetStream / Media Entity
            // Exemplo para OData V2 On-Premise (SEGW) ou BTP RAP:
            var sServiceUrl = this.getOwnerComponent().getModel().sServiceUrl;
            
            // Caminho para a entidade que retorna o PDF binário
            var sPdfUrl = sServiceUrl + "/SalesOrderSet('" + sSalesOrderId + "')/$value";

            // Opção A: Abrir o PDF direto em uma nova aba do navegador para visualização/impressão
            window.open(sPdfUrl, "_blank");

            /* 
               Opção B: Se estiver usando rotas customizadas ou Action do RAP que retorna a URL 
               do arquivo gerado na BTP Object Store / DMS:
               
               sap.m.URLHelper.redirect(sPdfUrl, true);
            */
        }
    });
});
```

Via API
```abap
CLASS zcl_call_ads_api DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC .

  PUBLIC SECTION
    METHODS generate_pdf_via_rest
      RETURNING VALUE(rv_pdf_xstring) TYPE xstring
      RAISING   cx_static_check.
ENDCLASS.

CLASS zcl_call_ads_api IMPLEMENTATION
  METHOD generate_pdf_via_rest.
    
    DATA(lo_destination) = cl_http_destination_provider=>create_by_cloud_destination(
      i_name       = 'Z_ADOBE_FORMS_BTP_DEST' 
    ).
    
    DATA(lo_web_http_client) = cl_web_http_client_manager=>create_by_http_destination( lo_destination ).
    DATA(lo_request) = lo_web_http_client->get_http_request( ).

    " 1. Define o Header da Requisição REST
    lo_request->set_header_field( i_name = 'Content-Type' i_value = 'application/json' ).
    lo_request->set_header_field( i_name = 'Accept' i_value = 'application/json' ).

    " 2. Monta o Payload JSON (Exemplo simplificado)
    DATA(lv_body_json) = |{|  
                         && |  "template": { "name": "Z_TEMPLATE_VENDA" },|  
                         && |  "data": { "formular": { "pedidoId": "10029384" } }|  
                         && |}|.

    lo_request->set_text( lv_body_json ).

    " 3. Executa a chamada POST para o endpoint de renderização
    DATA(lo_response) = lo_web_http_client->execute( if_web_http_client=>post ).
    DATA(lv_response_json) = lo_response->get_text( ).

    " 4. O resultado vem em JSON contendo o arquivo em Base64. 
    " Aqui você faria o parsing do JSON para extrair a string Base64 e convertê-la para XSTRING:
    " rv_pdf_xstring = cl_web_http_utility=>decode_x_base64( lv_base64_string ).

  ENDMETHOD.
ENDCLASS.
```

## Problemas conhecidos
Para chamar um Adobe Forms dentro do RAP, tive que chamar uma função com destination NONE, não esqueça de habilitar o flag de chamadas remotas, depois criei um report que gera o PDF e coloca o xstring na memória compartilhada, depois na função pega os dados (IMPORT/EXPORT) e retorna pro RAP. Testei várias formas diferentes, a única que funcionou foi essa (RAP -> Função remota com destination NONE -> Submit que joga os dados na memória compartilhada (IMPORT/EXPORT)

Função com DESTINATION NONE e o flag de acesso remoto
```abap
FREE MEMORY ID 'ZMEMORIA1'.

  SUBMIT zreport1
    WITH p_codigo = '123'
    AND RETURN.

  IMPORT ev_xstring ev_filename ev_sucesso et_mensagens
    FROM MEMORY ID 'ZMEMORIA1'.
```

REPORT
```abap
REPORT zreport1.

PARAMETERS p_codigo TYPE zcodigo.

START-OF-SELECTION.

  DATA: ev_xstring   TYPE xstring,
        ev_filename  TYPE string,
        ev_sucesso   TYPE abap_boolean,
        et_mensagens TYPE bapiret2_t.

   " colocar o código do Adobe Forms, gerar o PDF e pegar o xstring

  EXPORT ev_xstring ev_filename ev_sucesso et_mensagens
    TO MEMORY ID 'ZMEMORIA1'.
```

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