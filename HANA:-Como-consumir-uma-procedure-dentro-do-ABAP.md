
## Usando SQL Nativo

Não esqueça do WITH OVERVIEW caso tenha tabelas de saída para consultar com SELECT após chamar a procedure

```abap
* Declarations
****************

* type for result overview
TYPES: BEGIN OF lty_s_overview,
       param TYPE string,
       value TYPE string,
       END OF lty_s_overview.

* Data objects for result overview
DATA: lt_overview TYPE TABLE OF lty_s_overview,
      ls_overview TYPE lty_s_overview.

* help variables
DATA lv_count TYPE i.

* ADBC Objects and variables
DATA: lo_con    TYPE REF TO cl_sql_connection,
      lo_sql    TYPE REF TO cl_sql_statement,
      lo_result TYPE REF TO cl_sql_result_set,
      lv_sql    TYPE string,
      lr_data   TYPE REF TO data.

* Exception handling
DATA: lx_sql_exc TYPE REF TO cx_sql_exception,
      lv_text    TYPE string.

* Processing
********************************

CLEAR: lt_tab1,
       lt_tab2.

TRY.
* Get secondary DB Connection
lo_con = cl_sql_connection=>get_connection( c_con ).

* Create statement
CREATE OBJECT lo_sql
  EXPORTING
    con_ref = lo_con.

* create SQL statement
lv_sql = |CALL _SYS_BIC."zmain.demo/SP_TESTE"( { pv_number }, null, null ) WITH OVERVIEW|.

* Execute Query
lo_result = lo_sql->execute_query( lv_sql ).

* Read result overview into internal Table
GET REFERENCE OF lt_overview INTO lr_data.
lo_result->set_param_table( lr_data ).
lo_result->next_package( ).
lo_result->close( ).

* Retrieve the results

* 1. Parameter
READ TABLE lt_overview INTO ls_overview WITH KEY param = 'ET_TAB1'.
lv_sql = |SELECT * FROM { ls_overview-value } |.
lo_result = lo_sql->execute_query( lv_sql ).
GET REFERENCE OF lt_tab1 INTO lr_data.
lo_result->set_param_table( lr_data ).
lo_result->next_package( ).
lo_result->close( ).

* 2. Parameter
READ TABLE lt_overview INTO ls_overview WITH KEY param = 'ET_TAB2'.
lv_sql = |SELECT * FROM { ls_overview-value } |.
lo_result = lo_sql->execute_query( lv_sql ).
GET REFERENCE OF lt_tab2 INTO lr_data.
lo_result->set_param_table( lr_data ).
lo_result->next_package( ).
lo_result->close( ).

CATCH cx_sql_exception INTO lx_sql_exc. " Exception Class for SQL Error
  lv_text = lx_sql_exc->get_text( ).
  MESSAGE lv_text TYPE 'E'.
ENDTRY.
```