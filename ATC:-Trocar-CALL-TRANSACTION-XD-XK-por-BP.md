No lugar de CALL TRANSACTION XD01, coloque o código abaixo no lugar

```abap
REPORT ZTESTE.

PARAMETERS: p_vend TYPE lfa1-lifnr DEFAULT '0000051010'.
PARAMETERS: p_cust TYPE kna1-kunnr DEFAULT '60429128'.

START-OF-SELECTION.
  DATA ld_partner      TYPE but000-partner.
  DATA ld_partner_guid TYPE bus_partner-guid.

  DATA lo_request      TYPE REF TO cl_bupa_navigation_request.
  DATA lo_options      TYPE REF TO cl_bupa_dialog_joel_options.
  DATA ld_new_mode     LIKE bapibus1006_head-newinternalmode.

  " trocando código antigo pelo do BP
  IF p_vend IS NOT INITIAL.
    SELECT SINGLE t2~partner, t2~partner_guid
      INTO (@ld_partner,@ld_partner_guid)
      FROM cvi_vend_link AS t1
     INNER JOIN but000   AS t2 ON t1~partner_guid = t2~partner_guid
     WHERE t1~vendor = @p_vend.
  ELSEIF p_cust IS NOT INITIAL.
    SELECT SINGLE t2~partner, t2~partner_guid
      INTO (@ld_partner,@ld_partner_guid)
      FROM cvi_cust_link AS t1
     INNER JOIN but000   AS t2 ON t1~partner_guid = t2~partner_guid
     WHERE t1~customer = @p_cust.
  ENDIF.

  IF ld_partner_guid IS NOT INITIAL.
    CREATE OBJECT lo_request.
    CALL METHOD lo_request->set_partner_guid( ld_partner_guid ).

    CALL METHOD lo_request->set_maintenance_id
      EXPORTING
        iv_value = lo_request->gc_maintenance_id_partner.

    CALL METHOD lo_request->set_bupa_activity
      EXPORTING
        "iv_value = lo_request->gc_activity_create.
        "iv_value = lo_request->gc_activity_change.
        iv_value = lo_request->gc_activity_display.

    CREATE OBJECT lo_options.

    CALL METHOD lo_options->set_locator_visible( space ).

    ld_new_mode = 'X'.

    CALL METHOD cl_bupa_dialog_joel=>start_with_navigation
      EXPORTING
        iv_request = lo_request
        iv_options = lo_options
        iv_in_new_internal_mode = ld_new_mode.
  ENDIF.
```
