```abap
REPORT  ZTESTE2.

TYPE-pools: stms.

DATA: v_path_server_cofiles TYPE text255,        "Caminho de Download da request na pasta COFILES
      v_request             TYPE trkorr,         "Número da Request
      v_title               TYPE string,         "Título da janela de seleção da pasta
      v_title_up            TYPE string,         "Título da janela de seleção dos arquivos
      v_sysnam              TYPE tmscsys-sysnam, "Nome do sistema para importação
      v_mandt               TYPE stpa-CLIENT.    "Mandante para importação

selection-SCREEN: BEGIN OF BLOCK b3 WITH FRAME TITLE TEXT-004.
*text-004 = Download/Upload de Requests
  PARAMETERS: p_down TYPE C RADIOBUTTON GROUP g1 user-command HIDE DEFAULT 'X',
  p_up   TYPE C RADIOBUTTON GROUP g1.
*p_down = Download
*p_up = Upload e Importação STMS
selection-SCREEN: END OF BLOCK b3.

selection-SCREEN: BEGIN OF BLOCK b1 WITH FRAME TITLE TEXT-002.
*text-002 = Download de Request
  PARAMETERS: p_req  TYPE e070-trkorr modif ID d,
  p_path TYPE string      modif ID d.
*p_req = Ordem/Tarefa
*p_path = Caminho destino do arquivo
selection-SCREEN: END OF BLOCK b1.

selection-SCREEN: BEGIN OF BLOCK b2 WITH FRAME TITLE TEXT-003.
*text-003 = Upload e Importação de Request
  PARAMETERS: p_arq1 TYPE string modif ID u,
  p_arq2 TYPE string modif ID u NO-display.
*p_arq1 = Arquivo K-cofiles ou R-data
selection-SCREEN: END OF BLOCK b2.

AT selection-SCREEN OUTPUT.

PERFORM screen_change.

AT selection-SCREEN ON VALUE-request FOR p_path.

PERFORM open_directory_browser CHANGING p_path.

AT selection-SCREEN ON VALUE-request FOR p_arq1.

PERFORM open_file_browser CHANGING p_arq1 p_arq2.     "#EC PF_ACT_GLO

start-OF-selection.

IF p_down EQ abap_true.
  PERFORM f_download_request.
ENDIF.

IF p_up EQ abap_true AND p_arq1 IS NOT INITIAL.
  PERFORM f_import_queue.
  PERFORM f_import_request.
ENDIF.
*---------------------------------------------------------------------*
INITIALIZATION.

v_mandt = sy-mandt.

v_sysnam = sy-sysid.

CALL FUNCTION 'RSPO_R_SAPGPARAM'
EXPORTING
  name   = 'DIR_TRANS'
IMPORTING
  VALUE  = v_path_server_cofiles
EXCEPTIONS
  error  = 1
  OTHERS = 2.

*&---------------------------------------------------------------------*
*&      Form  OPEN_DIRECTORY_BROWSER
*&---------------------------------------------------------------------*
FORM open_directory_browser  CHANGING pa_path.
*text-001 = Selecione a Pasta
  v_title = TEXT-001.

  CALL METHOD cl_gui_frontend_services=>directory_browse
  EXPORTING
    window_title         = v_title
    initial_folder       = 'C:'
  CHANGING
    selected_folder      = pa_path
  EXCEPTIONS
    cntl_error           = 1
    error_no_gui         = 2
    not_supported_by_gui = 3
    OTHERS               = 4.

ENDFORM.                    " OPEN_DIRECTORY_BROWSER

*&---------------------------------------------------------------------*
*&      Form  SCREEN_CHANGE
*&---------------------------------------------------------------------*
FORM screen_change .

  LOOP AT SCREEN.
    IF SCREEN-group1 = 'D' AND p_down IS INITIAL.
      SCREEN-active = 0. " Omitir Tela
      MODIFY SCREEN.
  ELSEIF SCREEN-group1 = 'U' AND p_up IS INITIAL.
      SCREEN-active = 0. " Omitir Tela
      MODIFY SCREEN.
  ELSEIF SCREEN-group1 = 'D' AND p_down IS NOT INITIAL.
      SCREEN-active = 1. " Exibe Tela
      MODIFY SCREEN.
  ELSEIF SCREEN-group1 = 'U' AND p_up IS NOT INITIAL.
      SCREEN-active = 1. " Exibe Tela
      MODIFY SCREEN.
    ENDIF.
  ENDLOOP.

ENDFORM.                    " SCREEN_CHANGE

*&---------------------------------------------------------------------*
*&      Form  OPEN_FILE_BROWSER
*&---------------------------------------------------------------------*
FORM open_file_browser  CHANGING pa_arq pa_arq2.

  STATICS:  t_file      TYPE filetable,
  wa_file     LIKE LINE OF t_file,
  v_rc        TYPE I,
  vl_filename TYPE char100,
  vl_path     TYPE char100.

  v_title_up = TEXT-005.
*text-005 = Selecione o Arquivo

  CALL METHOD cl_gui_frontend_services=>file_open_dialog
  EXPORTING
    window_title            = v_title_up
    initial_directory       = 'C:'
  CHANGING
    file_table              = t_file
    rc                      = v_rc
  EXCEPTIONS
    file_open_dialog_failed = 1
    cntl_error              = 2
    error_no_gui            = 3
    OTHERS                  = 4.

  READ TABLE t_file INTO wa_file INDEX 1.

  IF sy-subrc         IS INITIAL AND
  wa_file-filename IS NOT INITIAL.

    pa_arq = wa_file-filename.

    CLEAR: vl_filename, vl_path, p_arq2.
    CALL FUNCTION 'SO_SPLIT_FILE_AND_PATH'
    EXPORTING
      full_name     = wa_file-filename
    IMPORTING
      stripped_name = vl_filename
      file_path     = vl_path
    EXCEPTIONS
      x_error       = 1
      OTHERS        = 2.

    IF sy-subrc = 0.

      CASE vl_filename(1).
      WHEN 'K' OR 'k'.
        vl_filename(1) = 'R'.
        CONCATENATE vl_path vl_filename INTO pa_arq2.
      WHEN 'R' OR 'r'.
        vl_filename(1) = 'K'.
        CONCATENATE vl_path vl_filename INTO pa_arq2.
      WHEN OTHERS.
        " nothing to do.
      ENDCASE.

    ENDIF.

  ENDIF.

ENDFORM.                    " OPEN_FILE_BROWSER

*----------------------------------------------------------------------*
*     Form  F_DOWNLOAD_REQUEST
*----------------------------------------------------------------------*
FORM f_download_request.

  STATICS:  lv_file_srv  TYPE sapb-sappfad,
  lv_file_frt  TYPE sapb-sappfad,
  lv_file_name TYPE string,
  lv_file_ext  TYPE string.

  lv_file_name = p_req+4(6).
  CONCATENATE '.' p_req(3)  INTO lv_file_ext.

  DO 2 TIMES.

    CASE sy-INDEX.
    WHEN 1.
      CONCATENATE v_path_server_cofiles '\cofiles\K' lv_file_name lv_file_ext INTO lv_file_srv.
      CONCATENATE p_path '\K' lv_file_name lv_file_ext INTO lv_file_frt.
    WHEN 2.
      CONCATENATE v_path_server_cofiles '\data\R' lv_file_name lv_file_ext INTO lv_file_srv.
      CONCATENATE p_path '\R' lv_file_name lv_file_ext INTO lv_file_frt.
    ENDCASE.

    CONDENSE: lv_file_srv, lv_file_frt.

    IF v_path_server_cofiles(1) = '/'."Check if is Win-NT or Unix
      TRANSLATE lv_file_frt USING '\/'.
      TRANSLATE lv_file_srv USING '\/'.
    ENDIF.

    CALL FUNCTION 'ARCHIVFILE_SERVER_TO_CLIENT'
    EXPORTING
      path       = lv_file_srv
      targetpath = lv_file_frt
    EXCEPTIONS
      error_file = 1
      OTHERS     = 2.

    IF sy-subrc <> 0.
*Implement suitable error handling here
    ELSE.
      WRITE:/ lv_file_srv, '=>  ' , lv_file_frt.
    ENDIF.
  ENDDO.

ENDFORM.                    "F_DOWNLOAD_REQUEST

*&---------------------------------------------------------------------*
*&      Form  F_IMPORT_QUEUE
*&---------------------------------------------------------------------*
*     text
*----------------------------------------------------------------------*
FORM f_import_queue.

  STATICS: lv_file_srv      TYPE sapb-sappfad, "file in SAP server
  lv_file_frt      TYPE sapb-sappfad, "file in frontend client
  lv_file_name     TYPE string,
  lv_file_ext      TYPE string,
  lt_string        TYPE TABLE OF string, "Tabela para SPLIT
  et_request_infos TYPE stms_wbo_requests,
  request_info     TYPE stms_wbo_request,
  lt_tp_maintain   TYPE stms_tp_maintains.         "#EC NEEDED

  CONSTANTS: gc_tp_fillclient LIKE stpa-command VALUE 'FILLCLIENT'.

*--
  SPLIT p_arq1 AT '\' INTO TABLE lt_string.
  DESCRIBE TABLE lt_string LINES sy-tfill.
  READ TABLE lt_string INTO v_request INDEX sy-tfill.

  IF v_request(1) NE 'R' AND v_request(1) NE 'K'.
    MESSAGE 'Erro! Parâmetros de entrada inválidos' TYPE 'S' display LIKE 'E'.
    STOP.
  ENDIF.
*--

  REPLACE ALL OCCURRENCES OF substring v_request IN p_arq1 WITH ''.
  p_path = p_arq1.

  lv_file_name = v_request+1(6).
  CONCATENATE '.' v_request+8(3)  INTO lv_file_ext.

  DO 2 TIMES.

    CASE sy-INDEX.
    WHEN 1.
      CONCATENATE v_path_server_cofiles '\cofiles\K' lv_file_name lv_file_ext INTO lv_file_srv.
      CONCATENATE p_path 'K' lv_file_name lv_file_ext INTO lv_file_frt.
    WHEN 2.
      CONCATENATE v_path_server_cofiles '\data\R' lv_file_name lv_file_ext INTO lv_file_srv.
      CONCATENATE p_path 'R' lv_file_name lv_file_ext INTO lv_file_frt.
    ENDCASE.

    CONDENSE: lv_file_frt, lv_file_srv.

    IF v_path_server_cofiles(1) = '/'.
      TRANSLATE lv_file_frt USING '\/'.
      TRANSLATE lv_file_srv USING '\/'.
    ENDIF.

    CALL FUNCTION 'ARCHIVFILE_CLIENT_TO_SERVER'
    EXPORTING
      path       = lv_file_frt
      targetpath = lv_file_srv
    EXCEPTIONS
      error_file = 1
      OTHERS     = 2.
    IF sy-subrc <> 0.
*Implement suitable error handling here
    ELSE.
      WRITE:/ lv_file_frt, '=>  ' , lv_file_srv.
    ENDIF.
  ENDDO. "DO 2 TIMES.

*Check authority to add request to the import queue
  CALL FUNCTION 'TR_AUTHORITY_CHECK_ADMIN'
  EXPORTING
    iv_adminfunction = 'TADD'
  EXCEPTIONS
    e_no_authority   = 1
    e_invalid_user   = 2
    OTHERS           = 3.

  IF sy-subrc <> 0.
    MESSAGE ID sy-msgid TYPE sy-msgty NUMBER sy-msgno
    WITH sy-msgv1 sy-msgv2 sy-msgv3 sy-msgv4.
    EXIT.
  ENDIF.

  CONCATENATE v_request+8(3) v_request(7) INTO v_request.

  CALL FUNCTION 'TMS_UI_APPEND_TR_REQUEST'
  EXPORTING
    iv_system             = v_sysnam
    iv_request            = v_request
    iv_expert_mode        = 'X'
    iv_ctc_active         = 'X'
  EXCEPTIONS
    cancelled_by_user     = 1
    append_request_failed = 2
    OTHERS                = 3.

  CHECK sy-subrc = 0.

  CALL FUNCTION 'TMS_MGR_READ_TRANSPORT_REQUEST'
  EXPORTING
    iv_request                 = v_request
    iv_target_system           = v_sysnam
  IMPORTING
    et_request_infos           = et_request_infos
  EXCEPTIONS
    read_config_failed         = 1
    table_of_requests_is_empty = 2
    system_not_available       = 3
    OTHERS                     = 4.

  CLEAR request_info.

  READ TABLE et_request_infos INTO request_info INDEX 1.

  IF request_info-e070-korrdev = 'CUST'.

    CALL FUNCTION 'TMS_MGR_MAINTAIN_TR_QUEUE'
    EXPORTING
      iv_command                 = gc_tp_fillclient
      iv_system                  = v_sysnam
      iv_request                 = v_request
      iv_tarcli                  = v_mandt
      iv_monitor                 = 'X'
      iv_verbose                 = 'X'
    IMPORTING
      et_tp_maintains            = lt_tp_maintain
    EXCEPTIONS
      read_config_failed         = 1
      table_of_requests_is_empty = 2
      OTHERS                     = 3.

    IF sy-subrc <> 0.
      MESSAGE ID sy-msgid TYPE sy-msgty NUMBER sy-msgno
      WITH sy-msgv1 sy-msgv2 sy-msgv3 sy-msgv4.
      EXIT.
    ENDIF.

  ENDIF."IF request_info-e070-korrdev = 'CUST'.

ENDFORM.                    " F_IMPORT_QUEUE
*&---------------------------------------------------------------------*
*&      Form  F_IMPORT_REQUEST
*&---------------------------------------------------------------------*
*     text
*----------------------------------------------------------------------*
FORM f_import_request.

*Check authority to start request import
  CALL FUNCTION 'TR_AUTHORITY_CHECK_ADMIN'
  EXPORTING
    iv_adminfunction = 'IMPS'
  EXCEPTIONS
    e_no_authority   = 1
    e_invalid_user   = 2
    OTHERS           = 3.
  IF sy-subrc <> 0.
    MESSAGE ID sy-msgid TYPE sy-msgty NUMBER sy-msgno
    WITH sy-msgv1 sy-msgv2 sy-msgv3 sy-msgv4.
    EXIT.
  ENDIF.

  CALL FUNCTION 'TMS_UI_IMPORT_TR_REQUEST'
  EXPORTING
    iv_system             = v_sysnam
    iv_request            = v_request
    iv_tarcli             = v_mandt
    iv_some_active        = space
  EXCEPTIONS
    cancelled_by_user     = 1
    import_request_denied = 2
    import_request_failed = 3
    OTHERS                = 4.

ENDFORM.                    " F_IMPORT_REQUEST
```