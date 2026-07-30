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

Capture o erro no frontend
```javascript
oModel.read("/ZI_CUSTOMER", {
  filters: aFilter,
  urlParameters: { "$top": "500" },
  success: function (oData) {
    console.log("Serviço: Sucesso");
    oBusyDialog.close();
                    
    // armazena os dados
    oResultModel.setProperty("/results", oData.results);

    // envia
    var oRouter = that.getOwnerComponent().getRouter();
    oRouter.navTo("RouteResultScreen");
},
error: function (oError) {
  console.log("Serviço: Erro");
  oBusyDialog.close();
  
  var oError2 = that.parseSapError(oError);
  var sMessage = oError2.Texto+" ("+oError2.Classe+"-"+oError2.Numero+")";
                    
  MessageBox.error(sMessage, {
    title: "Erro ao realizar consulta",
    details: oError.responseText || "",
    actions: [MessageBox.Action.CLOSE]
  });
  console.error("Erro OData ZI_CUSTOMER:", oError);
}
// ...
/**
 * Trata o erro do SAP Gateway e extrai as informações da mensagem
 * @param {object} oError - O objeto de erro retornado pela requisição OData
 * @returns {object|null} Objeto formatado { Tipo, Classe, Numero, Texto } ou null se não encontrar
 */
parseSapError: function(oError) {
	try {
		// 1. Faz o parse do responseText que veio como string JSON do backend
		var oResponse = JSON.parse(oError.responseText);
		
		// 2. Captura a string da mensagem (ex: "I:ZFI064:000 &Nenhuma Regra Cadastrada&")
		var sRawMessage = oResponse.error.message.value;
		
		// 3. Expressão regular para capturar os 4 grupos:
		// Group 1: Tipo (I)
		// Group 2: Classe (ZFI064)
		// Group 3: Número (000)
		// Group 4: Texto (Nenhuma Regra Cadastrada)
		var oRegex = /^([A-Z]):([A-Z0-9_]+):(\d{3})\s*&?([^&]+)&?$/;
		var aMatch = sRawMessage.match(oRegex);
		
		if (aMatch) {
			return {
				"Tipo":   aMatch[1],
				"Classe": aMatch[2],
				"Numero": aMatch[3],
				"Texto":  aMatch[4].trim()
			};
		}
		
		// Caso a mensagem não venha no padrão esperado, retorna o texto bruto amigável
		return {
			"Tipo": "E",
			"Classe": "",
			"Numero": "",
			"Texto": sRawMessage
		};

	} catch (e) {
		console.error("Erro ao processar mensagem do SAP:", e);
		return null;
	}
},    
```

## Classe utilitária
```abap
class ZCL_RAP_UTILS definition
  public
  create public .

public section.

  class-methods BUILD_CE_SORT_STRING
    importing
      value(IT_SORT_ELEMENTS) type IF_RAP_QUERY_REQUEST=>TT_SORT_ELEMENTS
    exporting
      value(ED_OPENSQL_STRING) type STRING .
protected section.
private section.
ENDCLASS.



CLASS ZCL_RAP_UTILS IMPLEMENTATION.


* <SIGNATURE>---------------------------------------------------------------------------------------+
* | Static Public Method ZCL_RAP_UTILS=>BUILD_CE_SORT_STRING
* +-------------------------------------------------------------------------------------------------+
* | [--->] IT_SORT_ELEMENTS               TYPE        IF_RAP_QUERY_REQUEST=>TT_SORT_ELEMENTS
* | [<---] ED_OPENSQL_STRING              TYPE        STRING
* +--------------------------------------------------------------------------------------</SIGNATURE>
method BUILD_CE_SORT_STRING.
  DATA: lt_orderby   TYPE STANDARD TABLE OF string.
  DATA: ld_sortorder TYPE string.

  CLEAR lt_orderby.

  LOOP AT it_sort_elements INTO DATA(ls_order).
    IF ls_order-element_name = ''.
      CONTINUE.
    ENDIF.

    TRANSLATE ls_order-element_name TO UPPER CASE.

    ld_sortorder = ''.
    IF ls_order-descending = 'X'.
      ld_sortorder = 'DESCENDING'.
    ELSE.
      ld_sortorder = 'ASCENDING'.
    ENDIF.
    APPEND |{ ls_order-element_name } { ld_sortorder }|
        TO lt_orderby.
  ENDLOOP.

  CONCATENATE LINES OF lt_orderby
         INTO ed_opensql_string
 SEPARATED BY ', '.
endmethod.
ENDCLASS.
```

## Observações
* Ao clicar no botão "Go" para fazer uma requisição no backend, pode ser que o sistema passe duas vezes no backend, você vai perceber se colocar um breakpoint. Na primeira vez, os campos de ordenação por exemplo, vem vazios, na segunda vem preenchidos.  
* Se você esta convertendo um programa ABAP em Fiori, dependendo da complexidade das consultas, você não vai conseguir usar uma CDS View comum, será obrigado a implementar uma CustomEntity para fazer essa lógica no ABAP, não há nenhum problema nisso pois o Aplicativo não foi criado pensando na arquitetura do Fiori/RAP e sim de um Report ABAP por exemplo. Por esse motivo, não há necessidade de ficar se matando para não usar CustomEntity.