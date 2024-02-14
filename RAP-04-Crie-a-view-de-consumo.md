- Crie uma entity root view

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Dados do cliente'
define root view entity Z003_ZC_CLIENTE
as projection on Z003_ZI_CLIENTE as Cliente
{
    @EndUserText.label: 'ID do cliente'
    key Clienteid,
    
    @EndUserText.label: 'Nome'
    Nome,
    
    @EndUserText.label: 'Data do aniversário'
    BirthDate,
    
    @EndUserText.label: 'CEP'
    Zipcode,
    
    @EndUserText.label: 'Rua'
    Street,
    
    @EndUserText.label: 'Número'
    HouseNum,
    
    @EndUserText.label: 'Latitude'
    Latitude,
    
    @EndUserText.label: 'Longitude'
    Longitude
}

```
- Salve e ative