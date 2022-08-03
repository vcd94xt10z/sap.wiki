Core Data Services View ou CDS View, são Views criadas na camada ABAP para modelagem de dados.

## Consulta

```sql
@AbapCatalog.sqlViewName: 'ZV_MEUS_VOOS'
@AbapCatalog.compiler.compareFilter: true
@AbapCatalog.preserveKey: true
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Exibe informações dos voos de um cliente'
define view ZCDS_MEUS_VOOS as select from sbook {
    sbook.carrid,
    connid as Connid,
    fldate as Fldate,
    bookid as Bookid,
    customid as Customid,
    custtype as Custtype
}
```

## Joins

```sql
@AbapCatalog.sqlViewName: 'ZV_MEUS_VOOS'
@AbapCatalog.compiler.compareFilter: true
@AbapCatalog.preserveKey: true
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Exibe informações dos voos de um cliente'
define view ZCDS_MEUS_VOOS as select from sbook 
join sflight on sflight.carrid = sbook.carrid and sflight.connid = sbook.connid
{
    sbook.carrid,
    sbook.connid as Connid,
    sbook.fldate as Fldate,
    sbook.customid as Customid,
    sflight.price
}
```

## Associações

Uma associação é nada mais do que um join por demanda. A tabela da associação não será realmente acessada até que algum campo seja necessário.

```sql
@AbapCatalog.sqlViewName: 'ZV_MEUS_VOOS'
@AbapCatalog.compiler.compareFilter: true
@AbapCatalog.preserveKey: true
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Exibe informações dos voos de um cliente'
define view ZCDS_MEUS_VOOS as select from sbook 
association [1] to scustom as Customer on $projection.customid = Customer.id
{
    sbook.carrid as Companhia_ID,
    sbook.connid as Conexao_ID,
    sbook.fldate as Data_Voo,
    sbook.customid as Cliente_ID,
    Customer 
}
```

## Acesso via associação

```sql
@AbapCatalog.sqlViewName: 'ZV_PASS_VOO'
@AbapCatalog.compiler.compareFilter: true
@AbapCatalog.preserveKey: true
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Exibe os passageiros de um voo'
define view ZCDS_PASSAGEIROS_VOO as 
select from ZCDS_MEUS_VOOS
{
    Companhia_ID,
    Conexao_ID,
    Data_Voo,
    Cliente_ID,
    Customer.name
}
```

## Expressões

```sql
@AbapCatalog.sqlViewName: 'ZV_EXPRESSOES'
@AbapCatalog.compiler.compareFilter: true
@AbapCatalog.preserveKey: true
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Expressões'
define view ZCDS_EXPRESSOES as select from sflight {
    key mandt as Mandt,
    key carrid as Carrid,
    key connid as Connid,
    key fldate as Fldate,
    seatsmax as Seatsmax,
    seatsocc as Seatsocc,
    (seatsmax - seatsocc) as Seatsavail
}
```

## Variáveis de Sessão

```sql
@AbapCatalog.sqlViewName: 'ZV_SESSVAR'
@AbapCatalog.compiler.compareFilter: true
@AbapCatalog.preserveKey: true
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Variáveis de Sessão'
define view ZCDS_SESSIONVAR as select from sflight {
    key mandt as Mandt,
    key carrid as Carrid,
    key connid as Connid,
    key fldate as Fldate,
    seatsmax as Seatsmax,
    seatsocc as Seatsocc,
    (seatsmax - seatsocc) as Seatsavail
}
where fldate < $session.system_date
```

## Extensões

```sql
@AbapCatalog.sqlViewAppendName: 'ZV_EXTENSOES'
@EndUserText.label: 'Extensões'
extend view ZCDS_EXPRESSOES with ZCDS_EXTENSOES {
    (sflight.seatsmax_b - sflight.seatsocc_b ) as Seatsocc_B
}
```

## Parâmetros

```sql
@AbapCatalog.sqlViewName: 'ZV_PARAMS'
@AbapCatalog.compiler.compareFilter: true
@AbapCatalog.preserveKey: true
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Parâmetros'
define view ZCDS_PARAMS
    with parameters in_price : abap.dec(18, 2)
as select from sflight {
    key mandt as Mandt,
    key carrid as Carrid,
    key connid as Connid,
    key fldate as Fldate,
    price,
    seatsmax as Seatsmax,
    seatsocc as Seatsocc,
    (seatsmax - seatsocc) as Seatsavail
}
where price <= :in_price
```

## OData

```sql
@AbapCatalog.sqlViewName: 'ZV_SESSVAR'
@AbapCatalog.compiler.compareFilter: true
@AbapCatalog.preserveKey: true
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Variáveis de Sessão'
@OData.publish: true
define view ZCDS_SESSIONVAR as select from sflight {
    key mandt as Mandt,
    key carrid as Carrid,
    key connid as Connid,
    key fldate as Fldate,
    seatsmax as Seatsmax,
    seatsocc as Seatsocc,
    (seatsmax - seatsocc) as Seatsavail
}
where fldate < $session.system_date
```

Siga os passos:
* Transaction /n/IWFND/MAINT_SERVICE
* Add Service
* System Alias: Local
* External Service Name: Cole aqui o nome da sua CDS View + _CDS, exemplo ZCDS_SESSIONVAR_CDS
* Hit Enter
* Add Selected Services
* Salve

Após esses passos, o serviço estará disponível para consumo, exemplo
```
/sap/opu/odata/sap/ZCDS_SESSIONVAR_CDS/ZCDS_SESSIONVAR
```