Core Data Services View ou CDS View, são Views criadas na camada ABAP para modelagem de dados.

## Consulta simples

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

## Consulta com join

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

## Consulta com associação

Uma associação é nada mais do que uma forma de deixar "avisado" de que quem consumir a CDS View, pode navegar e acessar
campos de outras tabelas.

```sql
@AbapCatalog.sqlViewName: 'ZV_MEUS_VOOS'
@AbapCatalog.compiler.compareFilter: true
@AbapCatalog.preserveKey: true
@AccessControl.authorizationCheck: #CHECK
@EndUserText.label: 'Exibe informações dos voos de um cliente'
define view ZCDS_MEUS_VOOS as select from sbook 
join sflight on sflight.carrid = sbook.carrid and sflight.connid = sbook.connid
join scustom on scustom.id = sbook.customid
association [1..1] to scustom as Customer on $projection.customid = Customer.id
{
    sbook.carrid as Companhia_ID,
    sbook.connid as Conexao_ID,
    sbook.fldate as Data_Voo,
    sbook.customid as Cliente_ID,
    scustom.name as Cliente_Nome,
    sflight.price as Preco_Voo,
    Customer
}
```