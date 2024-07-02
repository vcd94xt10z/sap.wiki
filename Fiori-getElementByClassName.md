https://www.google.com/search?q=sapui5+getelementsbyclassname  
https://stackoverflow.com/questions/54201060/get-all-elements-of-certain-type-on-a-website

```xml
<mvc:View ...>
  <Input fieldGroupIds="myInputs" />
</mvc:View>
```

```js
// In the Controller
this.getView().getControlsByFieldGroupId("myInputs").filter(c => c.isA("sap.m.Input"));
var aMyGroupControls = sap.ui.getCore().byFieldGroupId("MyGroup");

const allRegisteredControls = sap.ui.getCore().byFieldGroupId(""); // From https://stackoverflow.com/a/54227512/5846045
const inputControls = allRegisteredControls.filter(c => c.isA("sap.m.Input"));
```