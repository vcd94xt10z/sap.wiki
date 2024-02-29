Permite definir se uma entidade pode ser lida, atualizada, removida etc


Modifique sua Behavior Definition

```abap
authorization master ( global, instance );
```

Clique no aviso para criar um método get_global_authorizations
```abap
if requested_authorizations-%update = if_abap_behv=>mk-on OR
requested_authorizations-%action-Edit = if_abap_behv=>mk-on.
  " verificar aqui se tem permissão para atualizar
  IF 1 = 1. 
    result-%update = if_abap_behv=>auth-allowed.
    result-%action-Edit = if_abap_behv=>auth-allowed.
  ELSE.
    result-%update = if_abap_behv=>auth-unauthorized.
    result-%action-Edit = if_abap_behv=>auth-unauthorized.
  ENDIF.
endif.
```

