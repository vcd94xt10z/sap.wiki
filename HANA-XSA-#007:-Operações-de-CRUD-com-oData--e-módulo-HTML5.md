## Consultar

```js
var sURL = "/srv.xsodata";
var oModel = new sap.ui.model.odata.v2.ODataModel(sURL);
oModel.setUseBatch(false);

console.log("Lendo dados")
oModel.read("/Customer1",{
	success: function(oData,oResponse){
		console.log("Sucesso");
		console.log(oData);
		console.log(oResponse);
	},
	error: function(oError){
		console.log("Erro");
		console.log(oError);
	}
});
```

## Inserir 

```js
var sURL = "/srv.xsodata";
var oModel = new sap.ui.model.odata.v2.ODataModel(sURL);
oModel.setUseBatch(false);

var oData = {
	ID: 999,
	NAME: 'Zoro'
};

console.log("Criando");
oModel.create("/Customer1",oData,{
	success: function(oData,oResponse){
		console.log("Sucesso");
		console.log(oData);
		console.log(oResponse);
	},
	error: function(oError){
		console.log("Erro");
		console.log(oError);
	}
});
```

## Atualizar

```js
var sURL = "/srv.xsodata";
var oModel = new sap.ui.model.odata.v2.ODataModel(sURL,{
	defaultUpdateMethod: "PUT"
});
oModel.setUseBatch(false);

var oData = {
	ID: 999,
	NAME: 'Zoro Atualizado'
};

console.log("Atualizando");
oModel.update("/Customer1(999)",oData,{
	success: function(oData,oResponse){
		console.log("Sucesso");
		console.log(oData);
		console.log(oResponse);
	},
	error: function(oError){
		console.log("Erro");
		console.log(oError);
	}
});
```


## Remover

```js
var sURL = "/srv.xsodata";
var oModel = new sap.ui.model.odata.v2.ODataModel(sURL);
oModel.setUseBatch(false);

var oData = {
	ID: 999,
	NAME: 'Zoro Atualizado'
};

console.log("Deletando");
oModel.remove("/Customer1(999)",{
	success: function(oData,oResponse){
		console.log("Sucesso");
		console.log(oData);
		console.log(oResponse);
	},
	error: function(oError){
		console.log("Erro");
		console.log(oError);
	}
});
```