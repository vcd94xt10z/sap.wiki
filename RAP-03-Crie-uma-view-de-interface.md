Crie uma Entity Root View

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Interface de Cliente'
define root view entity Z003_ZI_CLIENTE as 
select from z003_zcliente
{
    key clienteid as Clienteid,
    nome as Nome,
    birth_date as BirthDate,
    zipcode as Zipcode,
    street as Street,
    house_num as HouseNum,
    latitude as Latitude,
    longitude as Longitude
}
```

Salve e ative