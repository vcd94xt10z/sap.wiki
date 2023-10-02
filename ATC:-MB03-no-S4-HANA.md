```abap
*SET PARAMETER ID 'MBN' FIELD ls_liste-belnr.
*SET PARAMETER ID 'MJA' FIELD ls_liste-gjahr.
*SET PARAMETER ID 'POS' FIELD ls_zeile.
*CALL TRANSACTION 'MB03' AND SKIP FIRST SCREEN.

CALL FUNCTION 'MIGO_DIALOG'                     "1810419
  EXPORTING
    i_action            = 'A04'
    i_refdoc            = 'R02'
    i_notree            = 'X'
    i_no_auth_check     = ' '
    i_deadend           = 'X'
    i_skip_first_screen = 'X'
    i_okcode            = 'OK_GO'
    i_mblnr             = ls_liste-belnr
    i_mjahr             = ls_liste-gjahr
    i_zeile             = ls_zeile.
```