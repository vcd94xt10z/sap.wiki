```abap
REPORT ZTESTE2.

DATA: lt_trdir    TYPE STANDARD TABLE OF trdir.
DATA: ls_trdir    TYPE trdir.
DATA: ld_progname TYPE progname.
DATA: lt_lines    TYPE STANDARD TABLE OF string.
DATA: ld_fname    TYPE string.

SELECT-OPTIONS: s_prog FOR ld_progname.
PARAMETERS: p_folder TYPE string.

START-OF-SELECTION.
  SELECT *
    INTO TABLE lt_trdir
    FROM trdir
   WHERE name IN s_prog.

  BREAK-POINT.

  LOOP AT lt_trdir INTO ls_trdir.
    READ REPORT ls_trdir-name INTO lt_lines.

    ld_fname = |{ p_folder }{ ls_trdir-name }.txt|.
    CALL FUNCTION 'GUI_DOWNLOAD'
      EXPORTING
        filename                       = ld_fname
        FILETYPE                       = 'ASC'
      TABLES
        data_tab                       = lt_lines
      EXCEPTIONS
        FILE_WRITE_ERROR                = 1
        NO_BATCH                        = 2
        GUI_REFUSE_FILETRANSFER         = 3
        INVALID_TYPE                    = 4
        NO_AUTHORITY                    = 5
        UNKNOWN_ERROR                   = 6
        HEADER_NOT_ALLOWED              = 7
        SEPARATOR_NOT_ALLOWED           = 8
        FILESIZE_NOT_ALLOWED            = 9
        HEADER_TOO_LONG                 = 10
        DP_ERROR_CREATE                 = 11
        DP_ERROR_SEND                   = 12
        DP_ERROR_WRITE                  = 13
        UNKNOWN_DP_ERROR                = 14
        ACCESS_DENIED                   = 15
        DP_OUT_OF_MEMORY                = 16
        DISK_FULL                       = 17
        DP_TIMEOUT                      = 18
        FILE_NOT_FOUND                  = 19
        DATAPROVIDER_EXCEPTION          = 20
        CONTROL_FLUSH_ERROR             = 21
        OTHERS                          = 22.
  ENDLOOP.

  WRITE 'Processado'.
```