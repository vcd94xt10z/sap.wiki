Método JSON_TO_DATA_INTERN

Para resolver o problema de ler json string e mover os campos sem espaços entre as palavras

Linha 106
```abap
"CONCATENATE <fk> lv_char INTO <fk>.
CONCATENATE <fk> lv_char INTO <fk> RESPECTING BLANKS. " Fix
```

Linha 140
```abap
"CONCATENATE <fk> lv_char INTO <fk>.
CONCATENATE <fk> lv_char INTO <fk> RESPECTING BLANKS. " Fix
```