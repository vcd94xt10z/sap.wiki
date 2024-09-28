Modifique a view que vai exibir os dados do serviço

![image](https://github.com/user-attachments/assets/0e007502-8866-48af-bf4a-e690fed82560)

```xml
<mvc:View xmlns:core="sap.ui.core" xmlns:mvc="sap.ui.core.mvc" xmlns="sap.m" controllerName="zov.ZOVExtension1.controller.OrdemView"
	xmlns:html="http://www.w3.org/1999/xhtml">
	<App>
		<pages>
			<Page title="Title">
				<Text text="Olá"/>
				<Button text="Voltar" press="onVoltar"/>
				
				<List
					headerText="Dados"
					headerLevel="H2"
					items="{myModel>/}" >
					<StandardListItem
						title="{myModel>OrderedByName}"
						counter="{myModel>ItemCount}"/>
				</List>
			</Page>
		</pages>
	</App>
</mvc:View>
```

Modifique o controller para carregar os dados

![image](https://github.com/user-attachments/assets/81fda9b0-81ec-4247-95fa-7541743e1197)

```abap
onInit: function() {
  var myModel = new sap.ui.model.json.JSONModel([]);
  this.getView().setModel(myModel,"myModel");

  var sURL = "/sap/opu/odata/sap/SEPMRA_PO_APV";
  var oModel = new sap.ui.model.odata.v2.ODataModel(sURL);
  oModel.read("/PurchaseOrders",{
	success: function(a,b,c){
		myModel.setData(a.results);
		console.log(a);
		console.log(b);
		console.log(c);
	}, 
	error: function(a,b,c){
		console.log(a);
		console.log(b);
		console.log(c);
	}
  });
}
```

Teste

![image](https://github.com/user-attachments/assets/13168faa-5594-46a8-93c1-c318b3487e0d)
