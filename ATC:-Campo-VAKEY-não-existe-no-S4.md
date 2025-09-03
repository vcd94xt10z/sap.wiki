```abap
data: lv_vakey type vakey_long,
      lo_cond_vakey_srv type ref to cl_cond_vakey_srv,
      o_cx_ref type ref to cx_c.

SELECT SINGLE * FROM KONH WHERE KNUMH = CONDITION_NUMBER.
if sy-subrc = 0.
  try.
    lv_vakey = lo_cond_vakey_srv->determine_vakey_from_db( 
      iv_usage = konh-kvewe
      iv_knumh = konh-knumh
      kotabnr  = konh-kotabnr 
    ).
  catch cx_cond_vakey into o_cx_ref.
    clear lv_vakey.
  endtry.
endif.
```

Fonte: https://me.sap.com/notes/2220005