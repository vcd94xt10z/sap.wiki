```abap
data: lv_vakey          type vakey_long,
      lo_cond_vakey_srv type ref to cl_cond_vakey_srv.

SELECT SINGLE * FROM KONH WHERE KNUMH = CONDITION_NUMBER.
if sy-subrc = 0.
  try.
    lv_vakey = lo_cond_vakey_srv->determine_vakey_from_db( 
      iv_usage   = konh-kvewe
      iv_knumh   = konh-knumh
      iv_kotabnr = konh-kotabnr 
    ).
  catch cx_root.
  endtry.
endif.
```

Fonte: https://me.sap.com/notes/2220005