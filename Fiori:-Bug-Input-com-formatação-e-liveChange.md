Quando é utilizada formatação com o evento liveChange, o framework não esta atualizando o model

Exemplo

```html
<Input value="{path: '/TotalFrete', formatter: '.formatter.formatPrice'}" liveChange="liveChangePrice"/>
```

```javascript
sap.ui.define([
],function(){
    "use strict";

    return {
        formatPrice: function(sValue){
            var oFormatOptions = {
                groupingEnabled : true,
                groupingSeparator: '.',
                decimalSeparator: ',',
                decimals: 2
            };
            var oFloatFormat = sap.ui.core.format.NumberFormat.getFloatInstance(oFormatOptions);
            return oFloatFormat.format(parseFloat(sValue));
        },
```

```javascript
liveChangePrice: function(oEvent){
                var _oInput = oEvent.getSource();
                var val = _oInput.getValue();
                val = val.replace(/[^\d]/g, '');

                if(val == ""){
                    _oInput.setValue(val);
                    return;
                }

                // removendo zero a esquerda
                val = val.replace(/^0+/, '');

                var length = val.length;
                if(length == 1){
                    val = "0.0"+val;
                }else if(length == 2){
                    val = "0."+val;
                }else if(length > 2){
                    val = val.slice(0,length-2)+"."+val.slice(-2);
                }else{
                    val = "";
                }

                // GAMBIARRA para atualizar o model usando formatação e liveUpdate ao mesmo tempo
                // caso encontre uma solução melhor, faço o ajuste no futuro
                
                //_oInput.setValue(val);

                var oView      = this.getView();
                var oModel     = oView.getModel();
                var oData      = oModel.getData();
                var oContext   = _oInput.getBindingContext();
                var sInputPath = _oInput.mBindingInfos.value.binding.sPath;
                //debugger;
                
                if(sInputPath == "/TotalFrete"){
                    // TotalFrete
                    oData.TotalFrete = parseFloat(val);
                }else{
                    //var oObject = oContext.getObject();
                    var sPath  = oContext.getPath();
                    var aPath  = sPath.split("/");
                    var iIndex = [];

                    // PrecoUni
                    if(sInputPath == "PrecoUni"){
                        iIndex = parseInt(aPath[2]);
                        oData.toOVItem[iIndex].PrecoUni = parseFloat(val);
                    }
                }

                this.recalcOrder();
            },
```

