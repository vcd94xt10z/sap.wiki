## Tela de Seleção
A parte de filtros será usado SmartFilterBar pois cria filtros complexos usando range de forma simples
* operações igual, diferente, maior que etc
* operações de dois campos como between
* suporte a mais de uma condição ao mesmo tempo
* suporte a inclusão/exclusão de condições 

## Tabela
A tabela pode ser a que você acha melhor, os dados serão carregados para o model no controller, deixando fácil mudar a tabela se precisar.

Inicialmente, tentei usar SmartTable porém, tive diversos problemas como:
* labels não usavam o arquivo i18n, usavam anotações que nem sempre funcionavam
* duplicação de linhas na exibição, no serviço oData esta correto mas ao renderizar na view, duplicava a última linha nas demais
* falta de flexibilidade, você não tem controle das colunas que serão exibidas, tem alguns atributos pra isso mas na pratica, é literalmente um inferno fazer as coisas funcionarem

## View

```xml
<mvc:View
    controllerName="zns.zmeuapp.controller.Main"
    xmlns:mvc="sap.ui.core.mvc"
    xmlns="sap.m"
    xmlns:smartFilterBar="sap.ui.comp.smartfilterbar"
    xmlns:core="sap.ui.core"
    displayBlock="true"
>
    <Page title="" enableScrolling="true" class="sapUiResponsiveContentPadding">
        <content>
            <smartFilterBar:SmartFilterBar
                id="smartFilterBar"
                entitySet="ZI_CUSTOMER"
                persistencyKey="SmartFilterPKey"
                useDateRangeType="true"
                considerSelectionVariants="true"
                search="onSearch"
            >
                <smartFilterBar:controlConfiguration>
                    <smartFilterBar:ControlConfiguration
                        key="ssCompanyCode"
                        label="{i18n>filterCompanyCode}"
                        visibleInAdvancedArea="true"
                    />
                    <smartFilterBar:ControlConfiguration
                        key="ssPlant"
                        label="{i18n>filterPlant}"
                        visibleInAdvancedArea="true"
                    />
                </smartFilterBar:controlConfiguration>
            </smartFilterBar:SmartFilterBar>

            <Table id="tbProcessos" items="{jmodel>/Processos}">
                <headerToolbar>
                    <OverflowToolbar>
                        <Title text="Processos" level="H2"/>
                        <ToolbarSpacer />
                        <Button text="Novo" type="Emphasized" press="onNovo" />
                    </OverflowToolbar>
                </headerToolbar>
                <columns>
                    <Column id="colProcesso">
                        <Text text="{i18n>lblProcesso}" />
                    </Column>

                    <Column id="colFornecedor">
                        <Text text="{i18n>lblFornecedor}" tooltip="{i18n>lblFornecedor}" />
                    </Column>
                </columns>
                <items>
                    <ColumnListItem>
                        <cells>
                            <Text text="{jmodel>Processo}" />
                            <Text text="{jmodel>Fornecedor}" />
                        </cells>
                    </ColumnListItem>
                </items>
            </Table>
        </content>
    </Page>
</mvc:View>
```

## Controller
```javascript
sap.ui.define([
    "sap/ui/core/mvc/Controller",
    "sap/ui/model/odata/v2/ODataModel",
    "sap/m/MessageBox",
    "sap/ui/model/json/JSONModel",
    "sap/m/MessageToast"
], function (Controller, ODataModel, MessageBox,JSONModel, MessageToast) {
    "use strict";

    return Controller.extend("zns.zmeuapp.controller.Main", {

        onInit: function () {
            var oModel = this.getOwnerComponent().getModel();

            // Adiciona o listener para falhas nas requisições OData
            if (oModel) {
                oModel.attachRequestFailed(this._handleRequestFailed, this);
            }

            // Inicializa um JSONModel vazio na View
            var oLocalModel = new JSONModel({ Processos: [] });
            this.getView().setModel(oLocalModel, "jmodel");

            this.loadAllMessages();

            //console.clear();
        },

        onSearch: function (oEvent) {
            var oSmartFilterBar = this.byId("smartFilterBar");
            
            // 1. Extrai a lista de Filtros gerados pelo SmartFilterBar
            var aFilters = oSmartFilterBar.getFilters();
            
            // 2. Extrai Parâmetros da Entidade (se o CDS RAP possuir parâmetros)
            var mParameters = oSmartFilterBar.getFilterData();

            var oTable = this.byId("tbProcessos");
            oTable.setBusy(true);

            // 3. Obtém o modelo OData do manifest / view
            var oODataModel = this.getView().getModel();

            // 4. Executa a requisição manual ao OData
            oODataModel.read("/ZI_CUSTOMER", {
                filters: aFilters,
                success: function (oData) {
                    oTable.setBusy(false);
                    
                    // 5. Jogamos os dados retornados no nosso JSONModel local!
                    var aResults = oData.results || [];
                    this.getView().getModel("jmodel").setProperty("/Processos", aResults);

                    MessageToast.show(aResults.length + " registro(s) encontrado(s).");
                }.bind(this),
                error: function (oError) {
                    oTable.setBusy(false);
                    MessageToast.show("Erro ao buscar dados do servidor.");
                }
            });
        },

        _handleRequestFailed: function (oEvent) {
            // Extrai a resposta de erro retornada pelo RAP
            var oParameters = oEvent.getParameters();
            var sResponseText = oParameters.responseText;
            var sCustomMessage = "Ocorreu um erro ao carregar os dados.";

            var oMsg = this.getMessageObjectFromResponse(oParameters.response);
            if(oMsg){
                MessageBox.error(
                    oMsg.text+"\n\nMensagem: "+oMsg.class+" "+oMsg.number+" ["+oMsg.type+"]", {
                        title: "Erro de Processamento" 
                    }
                );
                return;
            }
            
            if (sResponseText) {
                try {
                    // O SAP costuma retornar um JSON no formato OData Standard Error
                    var oErrorObj = JSON.parse(sResponseText);
                    
                    // Estrutura padrão OData V2/V4 para extrair a mensagem do backend
                    if (oErrorObj.error && oErrorObj.error.message) {
                        sCustomMessage = oErrorObj.error.message.value || oErrorObj.error.message;
                    }
                } catch (e) {
                    // Fallback caso a resposta seja texto puro ou XML
                    sCustomMessage = sResponseText;
                }
            }

            // Exibe o erro para o usuário através de um MessageBox
            MessageBox.error(sCustomMessage, {
                title: "Erro de Processamento"
            });
        },
    
        getMessageObjectFromResponse: function(oError) {
          try {
		    var oResponse = JSON.parse(oError.responseText);
            var sMsg      = oResponse.error.message.value;
            var aPart     = sMsg.split(":");
            var oObj = {
                type: aPart[0].trim(),
                class: aPart[1].trim(), 
                number: aPart[2].trim(),
                text: ""
            };

            var aAllMessages = this.getView().getModel("allMessages").getData();
            for(var i = 0; i < aAllMessages.length; i++){
                if(aAllMessages[i].MessageClass == oObj.class && aAllMessages[i].MessageNumber == oObj.number){
                    oObj.text = aAllMessages[i].Text;
                    break;
                }
            }
            return oObj;
          }catch(e){
            return null;
          }
        },

        loadAllMessages: function () {
            var that = this;
            var oModel = this.getOwnerComponent().getModel();

            // Filtro para a classe de mensagens ZMM026A
            var aFilters = [
                new sap.ui.model.Filter("MessageClass", sap.ui.model.FilterOperator.EQ, "ZMESSAGES")
            ];

            var oPromise = new Promise(function (resolve, reject) {
                oModel.read("/ZC_MESSAGE", {
                    filters: aFilters, // Aplica o filtro na requisição OData
                    success: function (oData) {
                        var aAllMessages = oData.results || [];
                        resolve(aAllMessages);
                    },
                    error: function (oError) {
                        sap.m.MessageBox.error("Erro ao carregar as mensagens do sistema.");
                        reject(oError);
                    }
                });
            });

            oPromise.then(function (aAllMessages) {
                //console.log("Mensagens carregadas:", aAllMessages);
                
                // Atribui o array retornado ao JSONModel
                var oJsonModel = new sap.ui.model.json.JSONModel(aAllMessages);
                that.getView().setModel(oJsonModel, "allMessages");
            }).catch(function (oError) {
                console.error("Erro ao processar as mensagens:", oError);
            });
        }
    });
});
```

## i18n
```text
filterCompanyCode=Empresa
filterPlant=Centro

lblProcesso=Processo
lblFornecedor=Fornecedor
```

## CDS View
```abap
@EndUserText.label: 'Gestão de Clientes'
@ObjectModel.query.implementedBy: 'ABAP:ZCL_CE_CUSTOMER'
define custom entity ZI_CUSTOMER
{
   // ==========================================
      // --- CAMPOS DA TELA DE SELEÇÃO (Filtros) ---
      // ==========================================
      @UI.selectionField: [{ position: 10 }]
      @EndUserText.label: 'Empresa'
  key ssCompanyCode       : bukrs;           // CHAR 4

      @UI.selectionField: [{ position: 20 }]
      @EndUserText.label: 'Centro'
  key ssPlant             : werks_d;         // CHAR 4

      @UI.selectionField: [{ position: 30 }]
      @EndUserText.label: 'Número Processo'
  key ssProcesso          : abap.numc( 6 ); //zel_imp_numpro;   // NUMC 6

      // ==========================================
      // --- CAMPOS DO RESULTADO (ALV / Table) ---
      // ==========================================
      @UI.lineItem: [{ position: 10, label: 'Processo' }]
      @EndUserText.label: 'Processo'
      @ObjectModel.sort.enabled: true
      Processo            : abap.numc( 6 ); //zel_imp_numpro;

      @UI.lineItem: [{ position: 20, label: 'Fornecedor' }]
      @EndUserText.label: 'Fornecedor'
      @EndUserText.quickInfo: 'Fornecedor'
      @ObjectModel.sort.enabled: true
      Fornecedor          : zvendor_name_e; //name1_gp;
}
```

## CDS View Mensagens
```abap
@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Mensagens'
@Metadata.ignorePropagatedAnnotations: true
define view entity ZI_MESSAGE 
as select from t100
{
    key sprsl as Language,
    key arbgb as MessageClass,
    key msgnr as MessageNumber,
    text as Text
}
```