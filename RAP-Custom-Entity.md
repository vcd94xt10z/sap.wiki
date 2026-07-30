Criando uma CDS View com base na lógica de um método ABAP

https://community.sap.com/t5/technology-blogs-by-members/how-to-use-a-rfc-function-module-using-restful-abap-programming/ba-p/13520657

### Criar custom entity pelo Eclipse
```abap
@EndUserText.label: 'Dados do cliente'
@ObjectModel.query.implementedBy: 'ABAP:ZCL_CLIENTE_CE'
define custom entity ZI_CLIENTE_CE
{
  key kunnr               : kunnr;
      nome                : char100;
}
```

### Criar classe ZCL_CLIENTE_CE
- Crie a classe
- Coloque a interface IF_RAP_QUERY_PROVIDER
- Implemente o método IF_RAP_QUERY_PROVIDER~SELECT

```abap
method IF_RAP_QUERY_PROVIDER~SELECT.
  DATA: ls_data        TYPE zi_cliente_ce.
  DATA: lt_data        TYPE STANDARD TABLE OF zi_cliente_ce.

  DATA(lo_paging)    = io_request->get_paging( ).
  DATA(ld_page_size) = lo_paging->get_page_size( ).
  DATA(ld_offset)    = lo_paging->get_offset( ).

  DATA(lt_parameters) = io_request->get_parameters( ).
  DATA(lo_elements)   = io_request->get_requested_elements( ).
  DATA(ld_search)     = io_request->get_search_expression( ).
  DATA(lo_filter)     = io_request->get_filter( ).
  DATA(lt_sort_elements) = io_request->get_sort_elements( ).

  DATA(ld_filter)        = lo_filter->get_as_sql_string( ).
  DATA(lt_filter_ranges) = lo_filter->get_as_ranges( ).
  DATA(lt_aggregation)   = io_request->get_aggregation( )->get_aggregated_elements( ).

  SELECT *
  INTO TABLE lt_data
  FROM zcliente.

  " monte o SELECT dinâmico com a paginação, filtros e ordenação

  io_response->set_data( it_data = lt_data ).
  io_response->set_total_number_of_records( iv_total_number_of_records = lines( lt_data ) ).
ENDMETHOD.
```

### Crie o Service Definition
```abap
@EndUserText.label: 'Service Definition para ZI_CLIENTE_CE'
define service ZI_CLIENTE_CE_SD {
  expose ZI_CLIENTE_CE as ZI_CLIENTE_CE;
}
```

## Crie o Service Binding
- Crie e publique pela transação /IWFND/MAINT_SERVICE para que fique transportável, se fizer pelo Eclipse, será somente local!
- Teste o serviço oData pelo SAP Gateway Client

## Tratamento de erros

Crie a classe de exceção Z
Exemplo: ZCX_RAP_QUERY_ERROR
Classe Pai: CX_RAP_QUERY_PROVIDER

Implemente o método de SELECT e lance a exceção quando precisar
```abap
method IF_RAP_QUERY_PROVIDER~SELECT.
  " tratamento de erros
  RAISE EXCEPTION TYPE zcx_rap_query_error
      EXPORTING
        textid = VALUE scx_t100key(
          msgid = 'ZFI001'
          msgno = '000'
          attr1 = 'Minha exceção'
    ).
endmethod.
```

## Observações
* Ao clicar no botão "Go" para fazer uma requisição no backend, pode ser que o sistema passe duas vezes no backend, você vai perceber se colocar um breakpoint. Na primeira vez, os campos de ordenação por exemplo, vem vazios, na segunda vem preenchidos.  
* Se você esta convertendo um programa ABAP em Fiori, dependendo da complexidade das consultas, você não vai conseguir usar uma CDS View comum, será obrigado a implementar uma CustomEntity para fazer essa lógica no ABAP, não há nenhum problema nisso pois o Aplicativo não foi criado pensando na arquitetura do Fiori/RAP e sim de um Report ABAP por exemplo. Por esse motivo, não há necessidade de ficar se matando para não usar CustomEntity.