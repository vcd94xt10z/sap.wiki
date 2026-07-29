Quando quiser fazer filtros mais complexos num App Fiori Freestyle, você pode usar os controles SmartFilterBar e SmartTable.

Ao usar esses controles, o próprio framework coleta os filtros, ordenação e paginação automaticamente, faz a requisição oData no backend e preenche a tabela automaticamente para você.

Tem várias formas de implementar, segue exemplo de implementação mais fácil e com mais controle da aplicação.

## CDS View
```abap
@EndUserText.label: 'Dados de clientes'
@ObjectModel.query.implementedBy: 'ABAP:ZCL_CE_CUSTOMER'
define custom entity ZI_CUSTOMER
{
   // ==========================================
      // --- CAMPOS DA TELA DE SELEÇÃO (Filtros) ---
      // ==========================================
      @UI.selectionField: [{ position: 10 }]
      @EndUserText.label: 'Empresa'
  key ssCompanyCode       : bukrs;           // CHAR 4

      @UI.selectionField: [{ position: 20 }]
      @EndUserText.label: 'Centro'
  key ssPlant             : werks_d;         // CHAR 4

      @UI.selectionField: [{ position: 30 }]
      @EndUserText.label: 'Número Processo'
  key ssProcesso          : abap.numc( 6 ); //zel_imp_numpro;   // NUMC 6

@UI.lineItem: [{ position: 10, label: 'Processo' }]
      @EndUserText.label: 'Processo'
      @ObjectModel.sort.enabled: true
      Processo            : abap.numc( 6 ); //zel_imp_numpro;

      @UI.lineItem: [{ position: 20, label: 'Fornecedor' }]
      @EndUserText.label: 'Fornecedor'
      @EndUserText.quickInfo: 'Fornecedor'
      @ObjectModel.sort.enabled: true
      Fornecedor          : zvendor_name_e; //name1_gp;
}
```

## Classe
```abap
CLASS zcl_ce_customer DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC .

  PUBLIC SECTION.

    INTERFACES if_rap_query_provider .
  PROTECTED SECTION.
  PRIVATE SECTION.
ENDCLASS.



CLASS zcl_ce_customer IMPLEMENTATION.


  METHOD if_rap_query_provider~select.
    DATA: lt_result TYPE TABLE OF zi_zmm026a.

    DATA(lo_paging)    = io_request->get_paging( ).
    DATA(ld_page_size) = lo_paging->get_page_size( ).
    DATA(ld_offset)    = lo_paging->get_offset( ).

    DATA(lt_parameters) = io_request->get_parameters( ).
    DATA(lo_elements)   = io_request->get_requested_elements( ).
    DATA(ld_search)     = io_request->get_search_expression( ).
    DATA(lo_filter)     = io_request->get_filter( ).

    DATA(ld_filter)        = lo_filter->get_as_sql_string( ).
    DATA(lt_filter_ranges) = lo_filter->get_as_ranges( ).
    DATA(lt_sort_elements) = io_request->get_sort_elements( ).

    " 1. TRATAMENTO DOS FILTROS
    TRY.
        DATA(lt_filter_cond) = io_request->get_filter( )->get_as_ranges( ).
      CATCH cx_rap_query_filter_no_range.
        " Tratar exceção caso ocorra
    ENDTRY.

    " Leitura segura dos filtros
    READ TABLE lt_filter_cond WITH KEY name = 'SSCOMPANYCODE' INTO DATA(ls_filter_bukrs).
    DATA(lr_bukrs) = ls_filter_bukrs-range.

    READ TABLE lt_filter_cond WITH KEY name = 'SSPLANT' INTO DATA(ls_filter_werks).
    DATA(lr_werks) = ls_filter_werks-range.

    

    " 2. SELEÇÃO / PROCESSAMENTO DOS DADOS
    APPEND INITIAL LINE TO lt_result ASSIGNING FIELD-SYMBOL(<ls_result>).

    <ls_result>-Processo       = '000001'.
    <ls_result>-Fornecedor     = 'FORNECEDOR INTERNACIONAL S/A'.
    

    " 3. RETORNO DO TOTAL DE REGISTROS (Obrigatório se solicitado)
    IF io_request->is_total_numb_of_rec_requested( ).
      io_response->set_total_number_of_records( lines( lt_result ) ).
    ENDIF.

    " 4. RETORNO DOS DADOS (Obrigatório se solicitado)
    IF io_request->is_data_requested( ).
      io_response->set_data( lt_result ).
    ENDIF.
  ENDMETHOD.
ENDCLASS.
```

## View
```xml
<mvc:View
    controllerName="zns.zmeuapp.controller.Main"
    xmlns:mvc="sap.ui.core.mvc"
    xmlns="sap.m"
    xmlns:smartFilterBar="sap.ui.comp.smartfilterbar"
    xmlns:smartTable="sap.ui.comp.smarttable"
    xmlns:core="sap.ui.core"
    displayBlock="true"
    xmlns:customData="http://schemas.sap.com/sapui5/extension/sap.ui.core.CustomData/1"
>
    <Page title="" enableScrolling="true" class="sapUiResponsiveContentPadding">
        <content>
            <smartFilterBar:SmartFilterBar
                id="smartFilterBar"
                entitySet="ZI_CUSTOMER"
                persistencyKey="SmartFilterPKey"
                useDateRangeType="true"
                considerSelectionVariants="true"
            >
                <smartFilterBar:controlConfiguration>
                    <smartFilterBar:ControlConfiguration
                        key="ssCompanyCode"
                        label="{i18n>filterCompanyCode}"
                        visibleInAdvancedArea="true"
                    />
                    <smartFilterBar:ControlConfiguration
                        key="ssPlant"
                        label="{i18n>filterPlant}"
                        visibleInAdvancedArea="true"
                    />
				</smartFilterBar:controlConfiguration>
            </smartFilterBar:SmartFilterBar>
			
			<smartTable:SmartTable
				id="mySmartTable"
				smartFilterId="smartFilterBar"
				entitySet="ZI_CUSTOMER"
				tableType="ResponsiveTable"
				useExportToExcel="true"
				useVariantManagement="true"
				useTablePersonalisation="true"
				showRowCount="true"
				enableAutoBinding="true">
				
				<Table id="innerTableProcessos">
					<columns>
						<Column id="colProcesso">
							<customData>
								<core:CustomData key="p13nData" value='\{"columnKey": "Processo", "leadingProperty": "Processo", "sortProperty": "Processo", "filterProperty": "Processo", "columnIndex": 0\}' />
							</customData>
							<Text text="{i18n>lblProcesso}" />
						</Column>

						<Column id="colFornecedor">
							<customData>
								<core:CustomData key="p13nData" value='\{"columnKey": "Fornecedor", "leadingProperty": "Fornecedor", "sortProperty": "Fornecedor", "filterProperty": "Fornecedor", "columnIndex": 1\}' />
							</customData>
							<Text text="{i18n>lblFornecedor}" tooltip="{i18n>lblFornecedor}" />
						</Column>
					</columns>

					<items>
						<ColumnListItem>
							<cells>
								<Text text="{Processo}" />
								<Text text="{Fornecedor}" />
							</cells>
						</ColumnListItem>
					</items>
				</Table>
			</smartTable:SmartTable>
        </content>
    </Page>
</mvc:View>
```

## Controller
Nenhum código é necessário

## i18n.properties
```text
# Filter Bar (Selection Fields)
filterCompanyCode=Empresa
filterPlant=Centro

# Processos Table Headers
lblProcesso=Processo
lblFornecedor=Fornecedor
```