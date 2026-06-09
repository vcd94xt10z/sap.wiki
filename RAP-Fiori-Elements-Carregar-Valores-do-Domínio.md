Primeiro, crie o domínio

<img width="394" height="252" alt="image" src="https://github.com/user-attachments/assets/147840b0-f372-430e-ab49-e2deb47170d8" />

Crie uma CDS View

```abap
@AbapCatalog.viewEnhancementCategory: [#NONE]
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Value Help para Status'
@ObjectModel.resultSet.sizeCategory: #XS
define view entity ZI_ZFI064_STATUS_VH
  as select from dd07l as Domain
    join       dd07t as Text on  Domain.domname  = Text.domname
                             and Domain.as4local = Text.as4local
                             and Domain.valpos   = Text.valpos
{
  key Domain.domname    as DomainName,
  
  @ObjectModel.text.element: ['StatusText']
  key Domain.domvalue_l as StatusId,
      @Semantics.text: true
      Text.ddtext       as StatusText
}
where
      Domain.domname  = 'ZFI064_STATUS_D' // Nome do seu DOMÍNIO da SE11
  and Domain.as4local = 'A'
  //and Text.ddlanguage = $session.system_language
  and Text.ddlanguage = 'P'
```

Quando for inserir o campo na CDS View principal, use as anotações abaixo
```abap
@UI.selectionField: [{ position: 120 }]
@UI.lineItem: [{ position: 120 }]
@EndUserText.label: 'Status do Registro'
@Consumption.valueHelpDefinition: [{ entity: { name: 'ZI_ZFI064_STATUS_VH', element: 'StatusId' } }]
Status            : zfi064_status_e;
```

Resultado

<img width="281" height="196" alt="image" src="https://github.com/user-attachments/assets/e2a5da3c-20ba-4334-9e02-a79564515e13" />
