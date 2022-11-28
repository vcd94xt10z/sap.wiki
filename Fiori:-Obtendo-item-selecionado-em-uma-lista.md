Na sua XML view, indique um evento no tag

```html
<minhalista press="onDetalhes">
```
Na sua classe controller, trate o evento conforme exemplo

```javascript
onDetalhes: function (oEvent) {
  var oSource = oEvent.getSource();
  var oContext = oSource.getBindingContext("meuModel");
  var sId = oContext.getProperty("Id");
  //var sId2 = oSource.data("Id"); // assim também pode funcionar dependendo da situação
 
  this.oRouter.navTo("myRoute", {Id: sId});
}
```

