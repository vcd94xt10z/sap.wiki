```abap
class ZCL_MIGRATION_UTILS definition
  public
  create public .

public section.

  class-methods CALL_TRANSACTION_BP
    importing
      value(ID_KUNNR) type KUNNR optional
      value(ID_LIFNR) type LIFNR optional
      value(ID_MODE) type CHAR1 .
  class-methods GET_BPID_BY_KUNNR
    importing
      value(ID_KUNNR) type ANY
    returning
      value(RD_PARTNER) type BU_PARTNER .
  class-methods GET_BPID_BY_LIFNR
    importing
      value(ID_LIFNR) type ANY
    returning
      value(RD_PARTNER) type BU_PARTNER .
protected section.
private section.
ENDCLASS.



CLASS ZCL_MIGRATION_UTILS IMPLEMENTATION.


* <SIGNATURE>---------------------------------------------------------------------------------------+
* | Static Public Method ZCL_MIGRATION_UTILS=>CALL_TRANSACTION_BP
* +-------------------------------------------------------------------------------------------------+
* | [--->] ID_KUNNR                       TYPE        KUNNR(optional)
* | [--->] ID_LIFNR                       TYPE        LIFNR(optional)
* | [--->] ID_MODE                        TYPE        CHAR1
* +--------------------------------------------------------------------------------------</SIGNATURE>
method CALL_TRANSACTION_BP.
  DATA ld_kunnr        TYPE kunnr.
  DATA ld_lifnr        TYPE lifnr.

  DATA ld_partner      TYPE but000-partner.
  DATA ld_partner_guid TYPE bus_partner-guid.
  DATA ld_activity     TYPE bu_aktyp.

  DATA lo_request      TYPE REF TO cl_bupa_navigation_request.
  DATA lo_options      TYPE REF TO cl_bupa_dialog_joel_options.
  DATA ld_new_mode     TYPE bapibus1006_head-newinternalmode.

  " trocando código antigo pelo do BP
  IF id_lifnr IS NOT INITIAL.
    ld_lifnr = id_lifnr.

    CALL FUNCTION 'CONVERSION_EXIT_ALPHA_INPUT'
      EXPORTING
        input  = ld_lifnr
      IMPORTING
        output = ld_lifnr.

    SELECT SINGLE t2~partner, t2~partner_guid
      INTO (@ld_partner,@ld_partner_guid)
      FROM cvi_vend_link AS t1
     INNER JOIN but000   AS t2 ON t1~partner_guid = t2~partner_guid
     WHERE t1~vendor = @ld_lifnr.
  ELSEIF id_kunnr IS NOT INITIAL.
    ld_kunnr = id_kunnr.

    CALL FUNCTION 'CONVERSION_EXIT_ALPHA_INPUT'
      EXPORTING
        input  = ld_kunnr
      IMPORTING
        output = ld_kunnr.

    SELECT SINGLE t2~partner, t2~partner_guid
      INTO (@ld_partner,@ld_partner_guid)
      FROM cvi_cust_link AS t1
     INNER JOIN but000   AS t2 ON t1~partner_guid = t2~partner_guid
     WHERE t1~customer = @ld_kunnr.
  ENDIF.

  IF ld_partner_guid IS NOT INITIAL.
    CREATE OBJECT lo_request.
    CALL METHOD lo_request->set_partner_guid( ld_partner_guid ).

    CALL METHOD lo_request->set_maintenance_id
      EXPORTING
        iv_value = lo_request->gc_maintenance_id_partner.

    " atividade
    ld_activity = lo_request->gc_activity_display.

    CASE id_mode.
    WHEN 'C'. ld_activity = lo_request->gc_activity_create.
    WHEN 'M'. ld_activity = lo_request->gc_activity_change.
    WHEN 'D'. ld_activity = lo_request->gc_activity_display.
    ENDCASE.

    CALL METHOD lo_request->set_bupa_activity
      EXPORTING
        iv_value = ld_activity.

    CREATE OBJECT lo_options.

    CALL METHOD lo_options->set_locator_visible( space ).

    ld_new_mode = 'X'.

    CALL METHOD cl_bupa_dialog_joel=>start_with_navigation
      EXPORTING
        iv_request = lo_request
        iv_options = lo_options
        iv_in_new_internal_mode = ld_new_mode.
  ENDIF.
endmethod.


* <SIGNATURE>---------------------------------------------------------------------------------------+
* | Static Public Method ZCL_MIGRATION_UTILS=>GET_BPID_BY_KUNNR
* +-------------------------------------------------------------------------------------------------+
* | [--->] ID_KUNNR                       TYPE        ANY
* | [<-()] RD_PARTNER                     TYPE        BU_PARTNER
* +--------------------------------------------------------------------------------------</SIGNATURE>
method GET_BPID_BY_KUNNR.
  DATA ld_kunnr TYPE kunnr.

  ld_kunnr = id_kunnr.

  CALL FUNCTION 'CONVERSION_EXIT_ALPHA_INPUT'
    EXPORTING
      input  = ld_kunnr
    IMPORTING
      output = ld_kunnr.

  SELECT SINGLE t2~partner
    INTO rd_partner
    FROM cvi_cust_link AS t1
   INNER JOIN but000   AS t2 ON t1~partner_guid = t2~partner_guid
   WHERE t1~customer = ld_kunnr.
endmethod.


* <SIGNATURE>---------------------------------------------------------------------------------------+
* | Static Public Method ZCL_MIGRATION_UTILS=>GET_BPID_BY_LIFNR
* +-------------------------------------------------------------------------------------------------+
* | [--->] ID_LIFNR                       TYPE        ANY
* | [<-()] RD_PARTNER                     TYPE        BU_PARTNER
* +--------------------------------------------------------------------------------------</SIGNATURE>
method GET_BPID_BY_LIFNR.
  DATA ld_lifnr TYPE lifnr.

  ld_lifnr = id_lifnr.

  CALL FUNCTION 'CONVERSION_EXIT_ALPHA_INPUT'
    EXPORTING
      input  = ld_lifnr
    IMPORTING
      output = ld_lifnr.

  SELECT SINGLE t2~partner
    INTO rd_partner
    FROM cvi_vend_link AS t1
   INNER JOIN but000   AS t2 ON t1~partner_guid = t2~partner_guid
   WHERE t1~vendor = ld_lifnr.
endmethod.
ENDCLASS.
```