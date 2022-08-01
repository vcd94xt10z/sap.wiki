Para consumir uma HANA view, existem algumas formas:
* Criar uma view comum no Eclipse do tipo External View, que aponta para a view do HANA. Assim, podendo utiliza-la
dentro do sistema como uma view comum, usando Open SQL, transações como SE16N etc
* Usar SQL Nativo para consumir a HANA View

## Usando External Views

Para criar uma external view, abra o Eclipse e crie uma View no dicionário

![image](https://user-images.githubusercontent.com/1169971/182152240-f9accbe7-d7f8-431d-a2f5-5fe1ada32c45.png)

Vincule sua view para uma HANA View

![image](https://user-images.githubusercontent.com/1169971/182152395-629357bb-ec1c-445e-9725-125004fc812c.png)

Após salvar, a view já estará disponível para consumo

![image](https://user-images.githubusercontent.com/1169971/182152673-eafc04b7-9192-4951-80d7-bc0870156d69.png)


## Usando SQL Nativo

```abap
DATA lt_customer TYPE zcustomer_t.
DATA ls_customer TYPE zcustomer_s.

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
CLEAR lt_customer.

TRY.
  lo_con = cl_sql_connection=>get_connection( c_con ).

  CREATE OBJECT lo_sql
    EXPORTING
      con_ref = lo_con.

* create SQL statement
  lv_sql = |SELECT ID, NAME | &&
           |FROM _SYS_BIC."zmain.test/AT_CUSTOMER" | &&
           |WHERE MANDT = { sy-mandt } | &&
           |ORDER BY MANDT, ID |.

  lo_result = lo_sql->execute_query( lv_sql ).
  GET REFERENCE OF lt_customer INTO lr_data.
  lo_result->set_param_table( lr_data ).
  lo_result->next_package( ).
  lo_result->close( ).

CATCH cx_sql_exception INTO lx_sql_exc. " Exception Class for SQL Error
  lv_text = lx_sql_exc->get_text( ).
  MESSAGE lv_text TYPE 'E'.
ENDTRY.
```

Exemplo com input parâmeter

```abap

...

lv_sql = |SELECT ID, NAME | &&
         |FROM _SYS_BIC."zmain.demo/CA_CUSTOMER" | &&
         |('PLACEHOLDER'=('$$MY_PARAM$$','{ sy-datum }')) | &&
         |WHERE MANDT = { sy-mandt } |.

...

```