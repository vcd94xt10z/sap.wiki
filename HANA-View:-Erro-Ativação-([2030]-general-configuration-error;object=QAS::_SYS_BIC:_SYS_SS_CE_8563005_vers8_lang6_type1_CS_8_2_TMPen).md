Ao tentar ativar uma calculation view, você recebe esse erro genérico

[2030] general configuration error;object=QAS::_SYS_BIC:_SYS_SS_CE_8563005_vers8_lang6_type1_CS_8_2_TMPen


## Solução

Recompilar as Views dependentes (que são usadas dentro da view principal). 

```sql
ALTER PROCEDURE "_SYS_BIC"."SEU_PACOTE/CV_VIEW_DEPENDENTE1/proc\" RECOMPILE;
ALTER PROCEDURE "_SYS_BIC"."SEU_PACOTE/CV_VIEW_DEPENDENTE2/proc\" RECOMPILE;
ALTER PROCEDURE "_SYS_BIC"."SEU_PACOTE/CV_VIEW_DEPENDENTEN/proc\" RECOMPILE;
```

Depois de recompilar, tente ativar a view.

Talvez você precise de permissões de SELECT e ALTER para executar os comandos
```sql
GRANT SELECT ON SCHEMA SAPPRD TO SEU_USUARIO;
GRANT ALTER ON SCHEMA SAPPRD TO SEU_USUARIO;
```

Para mais informações, verifique a nota KBA
[0002717365](https://me.sap.com/notes/0002717365)