```abap
DATA: ld_sql    TYPE string.
DATA: lo_result TYPE REF TO cl_sql_result_set.
DATA: lt_data   TYPE STANDARD TABLE OF zmaterial.
DATA: ld_error  TYPE string.

CLEAR ed_error.

  TRY.
    ld_sql = |SELECT * | &&
             |FROM "_SYS_BIC"."MEUPACOTE/CV_MATERIAL";|.

    DATA(lo_sql_stmt) = cl_sql_connection=>get_connection( ).

    lo_result = NEW cl_sql_statement( )->execute_query( ld_sql ).

    GET REFERENCE OF lt_data INTO DATA(lr_data).

    lo_result->set_param_table( lr_data ).
    lo_result->next_package( ).
    lo_result->close( ).
  CATCH cx_sql_exception INTO DATA(lx_sql_exc).
    ld_error = lx_sql_exc->get_text( ).
  ENDTRY.
```