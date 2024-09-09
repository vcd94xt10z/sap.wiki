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
	s.addRoute({name:"RouteOrdemDetail",pattern:"ordem/{OrdemId}/detalhes",target:"TargetOrdemDetail"});
	s.getTargets().addTarget("TargetOrdemDetail",{
		viewName: "OrdemDetail",
		viewPath:"zov.ZOVExtension.view",
		viewLevel: 1,
		controlId: "__xmlview0--container-component---App--app",
		parent: "base"
	});
	
	s.initialize();
},

onDetail: function(oEvent){
	var oSource  = oEvent.getSource();
	var sOrdemId = oSource.data("OrdemId");
	
	var oRouter = sap.ui.core.UIComponent.getRouterFor(this);
	oRouter.navTo("RouteOrdemDetail",{OrdemId:sOrdemId});
}
```

## Crie a view adicional
- Clique com o direito no diretório webapp e crie uma nova SAPUI5 View com o nome "OrdemDetail"





