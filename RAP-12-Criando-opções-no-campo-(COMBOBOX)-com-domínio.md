Crie um domínio 

![image](https://github.com/vcd94xt10z/sap/assets/1169971/8fbf11ca-680b-487b-b69e-43540bcd3a16)

Crie uma CDS view (Entity View)  

```abap
@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Gênero'
@Metadata.ignorePropagatedAnnotations: true
@ObjectModel.usageType:{
    serviceQuality: #X,
    sizeCategory: #S,
    dataClass: #MIXED
}
define view entity ZI_GENDER_VCD 
as select from DDCDS_CUSTOMER_DOMAIN_VALUE_T( p_domain_name: 'ZRAP_VCD_GENDER_D' )
{
    key domain_name,
    key value_position,
    @Semantics.language: true
    key language,
    value_low as Value,
    @Semantics.text: true
    text as Description
}
```

Adicione uma associação e torne ela pública, coloque a descrição do gênero junto

![image](https://github.com/vcd94xt10z/sap/assets/1169971/ba5ba007-3eb6-4a4a-b070-3b95cfff1dce)

Adicione o campo na view de consumo também

Modifique a view de anotação
```abap
@UI: { 
	lineItem: [{ position: 80, label: 'Gênero' }],
	identification: [{ position: 80, label: 'Gênero' }]
}
@Consumption.valueHelpDefinition: [
	{ 
		entity: { name: 'ZI_GENDER_VCD', element: 'Value' },
		distinctValues: true,
		additionalBinding: [{ 
			localElement: 'GenderText',
			element: 'Description',
			usage: #FILTER_AND_RESULT 
		}] 
	}
]
Genero;

@UI.identification: [{ position: 85, label: '' }]
GenderText;
```

![image](https://github.com/vcd94xt10z/sap/assets/1169971/0c6b9bfe-d1bc-4c0a-ad06-86a73d112808)

