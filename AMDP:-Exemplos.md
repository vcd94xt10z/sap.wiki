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
          value(et_data) TYPE ZDDIC_DATA_T.

  PROTECTED SECTION.
  PRIVATE SECTION.
ENDCLASS.

CLASS zcl_amdp_test IMPLEMENTATION.
  METHOD get_data  BY DATABASE PROCEDURE
                              FOR HDB
                             LANGUAGE SQLSCRIPT.
    et_data = SELECT * FROM "MY_SCHEMA"."MY_TABLE";
  ENDMETHOD.
```

## Consumindo dados
```abap
```