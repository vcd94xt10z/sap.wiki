- Crie uma nova metadata extension (Anotated View)

```abap
@Metadata.layer: #PARTNER

@UI: {
  headerInfo: { 
    typeName: 'Cliente',
    typeNamePlural: 'Students',
    title: { 
        type: #STANDARD,
        label: 'Cliente',
        value: 'Clienteid'
    }
  }   
}
annotate view Z003_ZC_CLIENTE
    with 
{
    @UI.facet: [{ 
        id: 'Cliente',
        purpose: #STANDARD,
        type: #IDENTIFICATION_REFERENCE,
        label: 'Cliente',
        position: 10
    }]

    @UI: {
        lineItem: [ {  position: 10, label: 'ID do cliente' } ],
        identification: [ {  position: 10, label: 'Id do cliente' } ],
        selectionField: [ {position: 10 }]
    }
    Clienteid;
    
    @UI: {
        lineItem: [ {  position: 20, label: 'Nome' } ],
        identification: [ {  position: 20, label: 'Nome' } ],
        selectionField: [ {position: 20 }]
    }
    Nome;
    
    @UI: {
        lineItem: [ {  position: 30, label: 'Data de Nascimento' } ],
        identification: [ {  position: 30, label: 'Data de Nascimento' } ]
    }
    BirthDate;
    
    @UI: {
        lineItem: [ {  position: 40, label: 'CEP' } ],
        identification: [ {  position: 40, label: 'CEP' } ]
    }
    Zipcode;
    
    @UI: {
        lineItem: [ {  position: 50, label: 'Rua' } ],
        identification: [ {  position: 50, label: 'Rua' } ]
    }
    Street;
    
    @UI: {
        lineItem: [ {  position: 60, label: 'Número' } ],
        identification: [ {  position: 60, label: 'Número' } ]
    }
    HouseNum;
    
    @UI: {
        lineItem: [ {  position: 70, label: 'Latitude' } ],
        identification: [ {  position: 70, label: 'Latitude' } ]
    }
    Latitude;
    
    @UI: {
        lineItem: [ {  position: 80, label: 'Longitude' } ],
        identification: [ {  position: 80, label: 'Longitude' } ]
    }
    Longitude;
}
```