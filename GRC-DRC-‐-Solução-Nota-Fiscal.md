## Tabelas GRC
- /xnfe/innfehd: Cabeçalho
- /xnfe/innfeit: Itens
- /xnfe/innfenfe: Chaves de acesso
- /xnfe/nfedistxml: Contém o XML
- /xnfe/inctehd: Cabeçalho
- /xnfe/inctenfe: Chaves de acesso
- /xnfe/inctexml: Contém o XML
- /xnfe/events: Eventos
- /xnfe/inxml: Contém o XML
- /xnfe/tstatt: Status de Processamento

## Tabelas DRC
- edocument: Documento
- edobrincoming: Cabeçalho de NFe
- edobrevent: Eventos
- edobrcteincoming: Cabeçalho de CTe
- edobrrefdoc: Referências
  
## Transações
- edoc_cockpit

## Views para converter tabelas do GRC para DRC

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'View /xnfe/events'
@Metadata.ignorePropagatedAnnotations: true
define root view entity zi_xnfe_events 
--as select from zxnfe_events
as select from edobrevent as t1
{
    //key mandt as Mandt,
    key hextobin( t1.edoc_guid ) as guid, // GUID
    
    t1.accesskey as chnfe,
    cast(t1.event_type as zxnfe_ev_tpevento) as tpevento,
    cast('' as zxnfe_ev_nseqevento) as nseqevento_int,
    cast(t1.event_sequence as zxnfe_ev_nseqevento) as nseqevento,
    
    cast(t1.region_uf as zxnfe_cuf) as cuf,
    cast('' as zxnfe_tpemis) as tpemis,
    cast('' as zxnfe_tpamb) as tpamb,
    cast('' as zxnfe_cnpj_emit) as cnpj,
    cast('' as zxnfe_cpf_emit) as cpf,
    cast(t1.status_code as zxnfe_statuscode) as cstat,
    cast(t1.status_code_desc as zxnfe_xmotivo) as xmotivo,
    cast(concat(t1.issuing_date,t1.issuing_time) as zxnfe_ev_dhevento) as dhevento,
    cast('' as zxnfe_ev_dhregevento) as dhregevento,
    cast('' as zxnfe_nprot) as nprot,
    cast('' as zxnfe_ev_actstat) as current_status,
    cast('' as zxnfe_is_current) as is_current,
    
    --'' as createtime,
    cast( '000000000000000' as timestampl) as createtime,
    
    cast(t1.event_type as zxnfe_proctyp) as proctyp,
    cast('' as zxnfe_proc_step) as last_step,
    cast('' as zxnfe_stepstat) as last_step_status,
    
    --'' as batch_guid,
    hextobin('00') as batch_guid,
    
    cast('' as zxnfe_batchid) as batchid,
    
    --'' as dh_evento_int,
    cast( '000000000000000' as timestampl) as dh_evento_int,
    
    --'' as dh_regevento_int,
    cast( '000000000000000' as timestampl) as dh_regevento_int,
    
    cast('' as zxnfe_digval) as digval,
    cast('' as zxnfe_xml_version) as xmlversion,
    cast('' as znfe_xml_version) as xmlversion_det,
    cast('' as znfe_xml_version) as xmlversion_rdoc,
    cast('' as znfe_proctyp) as b2b_proctyp,
    cast('' as znfe_actstat) as b2b_actstat,
    cast('' as znfe_proc_step) as b2b_last_step,
    cast('' as zxnfe_stepstat) as b2b_last_step_st
}
```

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'View /xnfe/inctehd'
@Metadata.ignorePropagatedAnnotations: true
define root view entity zi_xnfe_inctehd 
as select from edobrcteincoming as t1
{
    --key mandt,
    key hextobin( t1.edoc_guid ) as guid, // GUID
    t1.accesskey as cteid,
    cast('' as zxnfe_cte_tpcte) as tpcte,
    cast('' as zxnfe_cte_cuf) as cuf,
    t1.series as serie,
    cast(t1.cte_number as zxnfe_cte_nct ) as nct,
    cast(concat(t1.issue_date,t1.issue_time) as zxnfe_dhemi_utc) as dhemi,
    cast(t1.issuing_type as zxnfe_cte_tpemis) as tpemis,
    cast(t1.auth_system_env as zxnfe_tpamb) as tpamb,
    t1.modal as modal,
    cast(t1.tp_serv as zxnfe_cte_tpserv) as tpserv,
    t1.toma as toma,
    cast(t1.toma_name as zxnfe_cte_xnome_toma04) as xnome_toma04,
    cast(t1.toma_cnpj as zxnfe_cte_cnpj_toma04) as cnpj_toma04,
    t1.emit_name as xnome_emit,
    t1.emit_cnpj as cnpj_emit,
    cast('' as zxnfe_cpf_emit) as cpf_emit,
    t1.rem_name as xnome_rem,
    t1.rem_cnpj as cnpj_rem,
    cast('' as zxnfe_cte_xnome_exped) as xnome_exped,
    cast('' as zxnfe_cte_cnpj_exped) as cnpj_exped,
    cast('' as zxnfe_cte_xnome_receb) as xnome_receb,
    cast('' as zxnfe_cte_cnpj_receb) as cnpj_receb,
    t1.dest_name as xnome_dest,
    t1.dest_cnpj as cnpj_dest,
    cast('' as zxnfe_uf_emit) as uf_emit,
    
    @Semantics.amount.currencyCode: 'waers'
    t1.service_value as vtprest,
    
    cast('' as zxnfe_cte_cst) as cst,
    
    @Semantics.amount.currencyCode: 'waers'
    cast(0 as zxnfe_cte_vbc) as vbc,
    
    t1.icms_tax_rate as picms,
    
    @Semantics.amount.currencyCode: 'waers'
    t1.icms_value as vicms,
    
    @Semantics.amount.currencyCode: 'waers'
    t1.goods_value as vmerc,
    
    cast(t1.toma_cnpj as zxnfe_cte_cnpj_tomador) as cnpj_derived_tom,
    cast(t1.model as zxnfe_cte_mod) as mod,
    cast('' as zxnfe_cte_type) as type,
    cast('' as zxnfe_baseproctyp) as baseproctyp,
    t1.currency as waers,
    cast(substring(cast(t1.xml_version as abap.char(10)),1,5) as zxnfe_xml_version_cte) as version,
    cast('' as zxnfe_cte_intctr) as intctr,
    cast('' as zxnfe_proctyp) as proctyp,
    cast('' as zxnfe_actstat) as actstat,
    cast('' as zxnfe_infotext) as infotext,
    
    --'' as createtime,
    cast( concat( t1.issue_date, t1.issue_time ) as timestampl ) as createtime,
    
    cast('' as zxnfe_statuscode) as statcod,
    cast('' as zxnfe_nprot) as nprot,
    cast('' as zxnfe_digval) as digval,
    cast('' as zxnfe_cte_not_code) as not_code,
    cast('' as zxnfe_cte_notctr) as notctr,
    cast('' as zxnfe_arch) as arch,
    cast('' as logsys) as logsys,
    cast('' as zxnfe_proc_step) as last_step,
    cast('' as zxnfe_stepstat) as last_step_status
}
```

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'View /xnfe/inctenfe'
@Metadata.ignorePropagatedAnnotations: true
define root view entity zi_xnfe_inctenfe 
--as select from zxnfe_inctenfe
as select from edobrrefdoc as t1
{
    --key mandt,
    key hextobin( t1.edoc_guid ) as guid,
    key cast(t1.refdoc_id as zxnfe_cte_counter) as counter,
    key cast(1 as zxnfe_cte_counter_new) as ounter_new,
    cast('' as zxnfe_id) as access_key
}
```

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'View /xnfe/inctexml'
@Metadata.ignorePropagatedAnnotations: true
define root view entity zi_xnfe_inctexml 
as select from edobrcteincoming as t1
{
    --key mandt,
    key hextobin( t1.edoc_guid ) as guid,
    cast('' as zxnfe_cte_type) as type,
    cast('' as sdok_docid) as docid,
    hextobin('00') as xmlstring,
    
    --'' as INCOMINGTIME
    cast( '000000000000000' as timestampl ) as INCOMINGTIME
}
```

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'View /XNFE/INNFEHD'
@Metadata.ignorePropagatedAnnotations: true
define root view entity ZI_XNFE_INNFEHD 
as select from edobrincoming as t1
left outer join edocument as t2 on t1.edoc_guid = t2.edoc_guid
--as select from zxnfe_innfehd
{
    //key t1.mandt, // dando erro
    key hextobin( t1.edoc_guid ) as guid_header, // GUID
    
    t1.accesskey as nfeid,           // Chave de acesso
    
    t1.issuing_type as type,         // Tipo NF-e
    
    cast('' as zxnfe_finnfe) as finnfe,                    // Finalidade emissão
    
    cast('' as zxnfe_govvers) as version,          // Vr.Procmto.NF-e
    cast('' as zxnfe_intctr) as intctr,                    // Código interno
    cast('' as zxnfe_baseproctyp) as baseproctyp,               // Processo orig.
    cast(t2.edoc_type as zxnfe_proctyp) as proctyp,                   // Processo
    cast('' as logsys) as logsys,                    // Sistema lógico
    
    //t1.md_final_status as actstat,   // Status global
    t2.metastatus as actstat,   // Status global
    
    cast('' as zxnfe_infotext) as infotext,                  // Texto de informação
    t1.rejection_code as not_code,   // Motivo rejeição
    cast('' as zxnfe_notctr) as notctr,                    // Código interno
    
    //t1.issue_date as createtime,     // Registro hora
    cast( concat( t1.issue_date, t1.issue_time ) as timestampl ) as createtime,
    
    cast('' as zxnfe_statuscode) as statcod,                   // Código status
    cast('' as zxnfe_nprot) as nprot,                    // Nº protocolo
    
    cast('' as zxnfe_digval) as digval, // Díg.ctrl.
    
    cast('00000000' as abap.dats ) as dsaient, // Data de saída
    cast('' as zxnfe_contingency) as conting, // Lanç.SitExcep.
    cast(t1.issuing_type as zxnfe_nfe_tpemis) as tpemis, // Tipo de emissão
    cast(t1.auth_system_env as zxnfe_tpamb) as tpamb, // Amb.autorids.(cód.)
    
    // CNPJ_EMIT (CNPJ do emissor)
    //cast(t1.supplier_cnpj_cpf as zxnfe_cnpj_emit) as cnpj_emit, // CNPJ do emissor
    cast(
    case length(t1.supplier_cnpj_cpf)
    when 14 then t1.supplier_cnpj_cpf
    else ''
    end
    as zxnfe_cnpj_emit) as cnpj_emit,
    
    // CPF_EMIT (CPF emissor)
    //cast(t1.supplier_cnpj_cpf as zxnfe_cpf_emit) as cpf_emit, 
    cast(
    case length(t1.supplier_cnpj_cpf)
    when 11 then t1.supplier_cnpj_cpf
    else ''
    end
    as zxnfe_cpf_emit) as cpf_emit,
    
    t1.avulsa_cnpj as cnpj_avulsa, // CNPJ Avulsa
    cast('' as zxnfe_xnome_emit) as c_xnome, // Nome emissor
    cast('' as zxnfe_cnpj_dest) as cnpj_dest, // CNPJ dest.
    cast('' as zxnfe_xnome_dest) as e_xnome, // Nome destinat.
    cast('' as zxnfe_cfop) as cfop, // CFOP
    
    @Semantics.amount.currencyCode: 'waers'
    t1.total_value as s1_vnf, // Valor total
    
    @Semantics.amount.currencyCode: 'waers'
    t1.icms_value as s1_vicms, // Vl.fiscal ICMS
    
    @Semantics.amount.currencyCode: 'waers'
    t1.ipi_value as s1_vipi, // Val.fiscal IPI
    
    @Semantics.amount.currencyCode: 'waers'
    t1.pis_value as s1_vpis, // Val.fiscal PIS
    
    @Semantics.amount.currencyCode: 'waers'
    t1.cofins_value as s1_vcofins, // Val.fisc.COFINS
    
    t1.carrier_cnpj as t1_cnpj, // CNPJ transport. 
    cast(t1.supplier_cuf as zxnfe_cuf) as cuf, // Código UF
    t1.series as serie, // Série
    t1.nfenum as nnf, // Nº NF-e
    cast(t1.supplier_cuf as zxnfe_uf_emit) as uf_emit, // UF emissor
    cast(t1.plant_cuf as zxnfe_uf_dest) as uf_dest, // UF destinatário
    t1.model as mod, // Modelo
    
    cast(t1.issue_date as abap.dats) as demi, // Dt.hora emissão
    
    cast('' as zxnfe_natop) as natop, // Descrição oper.
    
    t1.currency as waers, // Moeda
    
    cast('' as zxnfe_dhcont) as dhcont, // Hora conting.
    cast('' as zxnfe_xjust) as xjust, // Motivo conting.
    cast('' as zxnfe_arch) as arch, // Reg.no file arquivo
    cast('' as zxnfe_proc_step) as last_step, // Etapa processo
    cast('' as zxnfe_stepstat) as last_step_status, // Status etapa
    cast('' as zxnfe_log_workplace) as log_workplace, // Workplace log.
    cast('0' as zxnfe_sitopprg ) as sitopprg, // Eventos manifestação
    cast(t1.xml_version as abap.char(6) ) as xmlversion, // Versão XML
    cast('' as zxnfe_timestamp) as steptimestamp, // Registro da hora
    cast('' as zxnfe_actstat_sitopprg) as sitopprg_status, // Status evento
    cast('' as zxnfe_timestamp_denial_utc) as dtd_timestamp, // Prazo even.Desconh.
    cast('' as zxnfe_timestamp_final_utc) as dtf_timestamp, // Prazo evento final
    cast('' as zxnfe_sitopprg_iddest) as sitopprg_id_dest, // Proc.transfer.
    
    cast(concat(t1.issue_date,t1.issue_time) as abap.char(14)) as dhemi, // Dt.hora emissão
    
    cast(concat(t1.issue_date,t1.issue_time) as zxnfe_dhrecbto_utc) as dhrecbto // Data procmto.
}
```

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'View /xnfe/innfeit'
@Metadata.ignorePropagatedAnnotations: true
define root view entity zi_xnfe_innfeit 
as select from edobrincoming as t1
{
    --key mandt as Mandt,
    key hextobin( t1.edoc_guid ) as guid_header, // GUID
    key cast('001' as abap.numc(3))  as nitem,
    cast('' as zxnfe_itemtype) as itemtype,
    cast('' as zxnfe_matnr) as cprod,
    cast('' as zxnfe_xprod) as xprod,
    cast('' as zxnfe_ncm) as ncm,
    cast('' as zxnfe_genero) as genero,
    cast('' as zxnfe_cfop) as cfop,
    cast('' as zxnfe_ucom_3) as ucom,
    cast(0 as zxnfe_qcom_v20 ) as qcom,
    
    @Semantics.amount.currencyCode: 'WAERS'
    cast(0 as zxnfe_nftot ) as vprod,
    
    cast('' as ean11) as cean,
    cast('' as zxnfe_ponum) as ponumber,
    cast('' as zxnfe_poitem) as poitem,
    
    cast('BRL' as currency ) as WAERS
}
```

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'View /xnfe/innfenfe'
@Metadata.ignorePropagatedAnnotations: true
define root view entity ZI_xnfe_innfenfe 
--as select from zxnfe_innfenfe
as select from edobrrefdoc as t1
{
    --key mandt,
    key hextobin( t1.edoc_guid ) as guid_header,      // GUID
    key cast('001' as zxnfe_nfe_counter) as counter,  // Contador
    cast(t1.refdoc_id as zxnfe_id) as access_key      // Chave de acesso
}
```

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'View /xnfe/inxml'
@Metadata.ignorePropagatedAnnotations: true
define root view entity zi_xnfe_inxml 
--as select from zxnfe_inxml
as select from edobrincoming as t1
{
    --key mandt,
    key hextobin( t1.edoc_guid ) as guid_header, // GUID
    key cast('1' as zxnfe_type) as type,
    cast('' as sdok_docid) as docid,
    hextobin('00') as xmlstring,
    
    --'' as incomingtime,
    cast( '000000000000000' as timestampl ) as incomingtime,
    
    cast(' ' as flag) as zzflag,
    
    --'' as zztspro
    cast( '000000000000000' as timestampl ) as zztspro
}
```

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'View /xnfe/nfedistxml'
@Metadata.ignorePropagatedAnnotations: true
define root view entity zi_xnfe_nfedistxml 
--as select from zxnfe_nfedistxml
as select from edobrincoming as t1
left outer join edocument as t2 on t1.edoc_guid = t2.edoc_guid
left outer join edobrevent as t3 on t1.edoc_guid = t3.edoc_guid
{
    --key mandt as Mandt,
    key hextobin( t1.edoc_guid ) as guid_diststa, // GUID
    key cast('000000000000000' as zxnfe_nsu ) as nsu,
    
    t1.accesskey as id,           // Chave de acesso
    cast(t1.auth_system_env as zxnfe_tpamb ) as tpamb,
    cast('' as zxnfe_cnpj_own) as cnpj_req,
    cast('' as zxnfe_cnpj_emit) as cnpj_emit,
    cast('' as zxnfe_cnpj_dest) as cnpj_dest,
    cast('' as zxnfe_cte_cnpj_tomador) as cnpj_derived_tom,
    cast('' as zxnfe_nfedist_type) as type,
    cast('0' as zxnfe_csitnfe) as csitnfe,
    cast(t3.event_type as zxnfe_ev_tpevento) as tpevento,
    cast(t3.event_sequence as zxnfe_ev_nseqevento) as nseqevento,
    hextobin('00') as xmlstring,
    cast('' as zxnfe_xml_version ) as version,
    cast('' as zxnfe_nfedistxml_process) as to_process
}
```

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'View /xnfe/tstatt'
@Metadata.ignorePropagatedAnnotations: true
define root view entity zi_xnfe_tstatt 
as select from zxnfe_tstatt
{
    key langu,
    key statcode,
    description
}
```

## Fragmentos de código

Método para pegar o XML (NFe ou CTe)

Observação: Crie o método get_xml na classe CL_EDOC_BR_CTE_ENTITY caso não exista para retornar o XML

```abap
method GET_XML_CONTENT.
  DATA: ls_result       TYPE edoc_br_entities.
  DATA: lo_xml_retriver TYPE REF TO cl_edoc_br_entity_retrieve.

  CLEAR ed_content.
  CLEAR ed_xcontent.

  lo_xml_retriver = new cl_edoc_br_entity_retrieve( ).

  CLEAR ls_result.
  lo_xml_retriver->if_edoc_br_entity_retrieve~retrieve_all_entities_by_ackey(
    EXPORTING
      iv_access_key = id_access_key
    RECEIVING
      result        = ls_result
  ).

  IF id_type = 'CTE'.
    " se a classe do CTE não tiver o método get_xml, crie um método Z
    " dentro da classe standard CL_EDOC_BR_CTE_ENTITY para obter o XML
    ls_result-cte->get_xml(
      RECEIVING
        rv_xml = ed_xcontent
    ).
  ELSE.
    ls_result-nfe->get_xml(
      RECEIVING
        rv_xml = ed_xcontent
    ).
  ENDIF.

  zcl_drc_utils=>convert_xstring_to_string(
    EXPORTING
      inxstring = ed_xcontent
    RECEIVING
      outstring = ed_content
  ).
endmethod.
```