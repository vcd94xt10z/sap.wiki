Notas principais
* 2227014 - S/4 HANA: Modificações de administração de crédito em FI
* 2706489 - Substituição de campos de dados mestre de crédito (tabela KNKK, KNKA, T024B, T024P e T691B) no SAP Credit Management (FSCM) - Parte 1
* 3028011 - Substituição de campos de dados mestre de crédito (tabela KNKK, campos REVDB, DTREV, SBGRP, DBEKR) no SAP Credit Management (FSCM) - Parte 2
* 3236588 - Substituição de campos de dados mestre de crédito (tabela KNKK) no SAP Credit Management (FSCM) – Parte 3

CDS para substituir KNKK

```abap
@AbapCatalog.sqlViewName: 'ZV_KNKK'
@AbapCatalog.compiler.compareFilter: true
@AbapCatalog.preserveKey: true
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Campos da KNKK no S4/HANA'
define view ZV_KNKK_CDS 
as select from ukmbp_cms as t1
left outer join ukmbp_cms_sgm as t2 on t1.partner = t2.partner
left outer join knb1 as t3 on t1.partner = t3.kunnr
left outer join t001 as t4 on t3.bukrs = t4.bukrs
{
    key t1.partner as kunnr,
    key t2.credit_sgmnt,
    t1.risk_class as ctlpc,  // Nota 2706489
    t1.partner    as knkli,  // Nota 2706489
    
    t2.credit_limit as klimk, // Nota 2706489
    
    cast('00000000' as abap.dats ) as dtrev, // Nota 3028011 - Sem substituto
    cast('' as abap.char(8) )      as kdgrp,  // Nota 3236588 - Tipo não usado mais, obsoleto
    t4.kkber
}
```