```abap
report ztest_cdsview1.

start-of-selection.
    DATA(lo_alv_display) = cl_salv_gui_table_ida=>create_for_cds_view( 'ZCDS3' ).
    lo_alv_display->fullscreen( )->display( ).
```