## Classe CRUD
```abap
CLASS zcl_amdp_test DEFINITION
  PUBLIC
  FINAL
  CREATE PUBLIC .

  PUBLIC SECTION.

    INTERFACES if_amdp_marker_hdb .

    CLASS-METHODS get_data
        EXPORTING
          value(et_data) TYPE ZMY_DATA_T.

    CLASS-METHODS insert_data
        IMPORTING
          value(it_data) TYPE ZMY_DATA_T.

    CLASS-METHODS delete_data
      IMPORTING
        value(it_data) TYPE ZMY_DATA_T.

  PROTECTED SECTION.
  PRIVATE SECTION.
ENDCLASS.

CLASS zcl_amdp_test IMPLEMENTATION.
  METHOD get_data  BY DATABASE PROCEDURE
                              FOR HDB
                             LANGUAGE SQLSCRIPT.
    et_data = SELECT * FROM "MY_SCHEMA"."MY_TABLE";
  ENDMETHOD.

METHOD insert_data  BY DATABASE PROCEDURE
                              FOR HDB
                             LANGUAGE SQLSCRIPT.
    INSERT INTO "MY_SCHEMA"."MY_TABLE"
    SELECT * FROM :it_data;
  ENDMETHOD.
METHOD delete_data BY DATABASE PROCEDURE
                              FOR HDB
                             LANGUAGE SQLSCRIPT.
    DELETE FROM "MY_SCHEMA"."MY_TABLE"
    WHERE primary_key in ( SELECT primary_key FROM :it_data );

  ENDMETHOD.
```

## Consumindo dados
```abap
  CALL METHOD zcl_amdp_test=>get_data
    IMPORTING
      et_data = DATA(lt_data).

  CALL METHOD zcl_amdp_test=>insert_data
    EXPORTING
      it_data = lt_data.

  CALL METHOD zcl_amdp_test=>delete_data
    EXPORTING
      it_data = lt_data.
```