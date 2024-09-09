Entre no SAP Web IDE

## Criação do projeto
- Crie um projeto de extensão do app ZOV
- Escolha a versão 1.52.13
- Crie o projeto

## Estenda a view e controller

No painel de extensibilidade
- substitua a view por uma cópia
- substitua o controller por uma cópia
- Na View, adicione um botão para visualizar os detalhes da ordem, que vai pegar o registro selecionado e chamar a rota para a nova view

OrderListCustom.view.xml
```xml
<HBox>
  <Button app:OrdemId="{table>OrdemId}" icon="sap-icon://display" press="onDetail"/>
</HBox>
```

- No controller, descomente o método onInit, crie a rota, target e o método adicional

- Para pegar o ID do app, inspecione a página e navegue até encontrar o ID do App, conforme imagem abaixo

OrderListCustom.controller.js
```javascript
onInit: function () {
	// ... código original ...
	// criando rota e target
        var oRouter = sap.ui.core.UIComponent.getRouterFor(this);
	oRouter.addRoute({
		name:"RouteOrdemDetail",
		pattern:"ordem/{OrdemId}/detalhes",
		target:"TargetOrdemDetail"
	});

	oRouter.getTargets().addTarget("TargetOrdemDetail",{
		viewName: "OrdemDetail",
		viewPath:"zov.ZOVExtension.view",
		viewLevel: 1,
		controlId: "__xmlview0--container-component---App--app",
		parent: "base"
	});

	oRouter.initialize();
},

onDetail: function(oEvent){
	var oSource  = oEvent.getSource();
	var sOrdemId = oSource.data("OrdemId");
	
	var oRouter = sap.ui.core.UIComponent.getRouterFor(this);
	oRouter.navTo("RouteOrdemDetail",{OrdemId:sOrdemId});
}
```

## Crie a view/controller adicional
Clique com o direito no diretório webapp e crie uma nova SAPUI5 View com o nome "OrdemDetail"

OrdemDetail.view.xml
```xml
<mvc:View xmlns:core="sap.ui.core" xmlns:mvc="sap.ui.core.mvc" xmlns="sap.m" controllerName="zov.ZOVExtension.controller.OrdemDetail"
	xmlns:html="http://www.w3.org/1999/xhtml">
	<Page title="Title" width="100%" class="sapUiContentPadding">
		<HBox width="100%">
			<Text text="Ordem: "/>
			<Text text="" id="ordemid"/>
		</HBox>
		
		<VBox width="100%" class="sapUiContentPadding sapUiSmallMarginTop">
			<Text text="/OVCabSet"/>
			<TextArea value="" id="text1" rows="20" width="98%"/>
			<Text text=""/>
			<Text text="/sap/opu/odata/sap/SEPMRA_PO_APV"/>
			<TextArea value="" id="text2" rows="20" width="98%"/>
		</VBox>
	</Page>
</mvc:View>
```

OrdemDetail.controller.js
```javascript
sap.ui.define([
	"sap/ui/core/mvc/Controller"
], function(Controller) {
	"use strict";

	return Controller.extend("zov.ZOVExtension.controller.OrdemDetail", {
		onInit: function () {
			var oRouter = sap.ui.core.UIComponent.getRouterFor(this);
            oRouter.getRoute("RouteOrdemDetail").attachMatched(this._onRouteMatchedDetail,this);
        },
        
        _onRouteMatchedDetail: function(oEvent){
            var oView    = this.getView();
            var oArgs    = oEvent.getParameter("arguments");
            var sOrdemId = oArgs.OrdemId;
            var oModel   = this.getOwnerComponent().getModel();
            
			oView.byId("ordemid").setText(sOrdemId);
            
            oModel.read("/OVCabSet("+sOrdemId+")",{
                success: function(oOrdem, oResponse){
                    oView.byId("text1").setValue(JSON.stringify(oOrdem,null,2));
                },
                error: function(oResponse){
                    var oError = JSON.parse(oResponse.responseText);
                    sap.m.MessageToast.show(oError.error.message.value);
                }
            });
            
            var sURL = "/sap/opu/odata/sap/SEPMRA_PO_APV";
			var oModel2 = new sap.ui.model.odata.v2.ODataModel(sURL);
			oModel2.read("/PurchaseOrders",{
				success: function(a,b,c){
					oView.byId("text2").setValue(JSON.stringify(a,null,2));
				}, 
				error: function(oResponse){
					var oError = JSON.parse(oResponse.responseText);
                    sap.m.MessageToast.show(oError.error.message.value);
				}
			  });
        }
	});
});
```



