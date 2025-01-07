Caso tenha criado uma CDS View e uma Classe para usar AMDP, se ocorrer algum erro na execução, verifique se o SELECT roda direto no HANA. Se estiver com algum erro, ajuste e teste novamente.


## Debug
É possível debugar colocando um breakpoint no Eclipse e executando.

## ERR_SQLSCRIPT_FETCH_MANY_ROWS

Code: 1300  
Type: ERR_SQLSCRIPT_FETCH_MANY_ROWS  
Description: Fetch returns more than requested number of rows  

Esse erro ocorre quando um SELECT INTO retorna mais de uma linha.