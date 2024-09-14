O módulo HR (Human Resources) cuida da parte de gestão de pessoas.

## InfoSet
Um infoset é um conjunto de informações usado no módulo, por exemplo:
- 0001: Dados organizacionais
- 0002: Dados pessoais
- 0006: Dados de endereço
- 0009: Dados bancários
- 0105: Comunicação (e-mail)
etc.

## Tabelas
As tabelas seguem o padrão "PA<4 digitos>"
- Prefixo: PA é fixo
- InfoSet: 4 digitos

## Transações
PA30: Cria, atualiza, deleta, copia etc qualquer infoset

![image](https://github.com/user-attachments/assets/14b4c1fe-1a95-4bac-8ae6-7042cfda6fa0)

Legenda:
1) Selecione o infoset
2) Selecione o sub tipo
3) Selecione o que você quer fazer: crie, modifique, delete etc
Após preencher os campos na próxima tela, salve

## BAPI
Não existe uma "BAPI" disponibilizada pela SAP. Porém, nos fóruns, a comunidade esta usando a função HR_INFOTYPE_OPERATION.

A função HR_INFOTYPE_OPERATION serve para as seguintes operações:
- COP: Cópia
- DEL: Deletar
- DIS: Exibir
- EDQ: Bloquear/Liberar
- INS: Criar
- LIS9: Delimitar
- MOD: Modificar
- INSS: Criar para ações não é convertido para mudar

Exemplos de criação / modificação. Serve para qualquer infoset, basta trocar as variáveis e os campos específicos de cada um.
```abap
DATA: ls_p0105     TYPE p0105.
DATA: ls_pa0105    TYPE pa0105.
DATA: ld_operation TYPE actio.
DATA: ls_return    TYPE bapireturn1.

CLEAR: ls_p0105.

SELECT *
  FROM ls_p0105 UP TO 1 ROWS
 WHERE pernr = ld_pernr
   AND subty = '0010'
   AND endda = '99991231'
ORDER BY begda DESCENDING seqnr DESCENDING.
ENDSELECT.

IF sy-subrc = 0.
  ld_operation = 'MOD'.
  MOVE-CORRESPONDING ls_pa0105 TO ls_p0105.
ELSE.
  ld_operation = 'INS'.
  
  ls_pa0105-subty = '0010'.
  ls_pa0105-endda = '99991231'.
  ls_pa0105-bedda = sy-datum.
ENDIF.

ls_p0105-pernr      = ld_pernr.
ls_p0105-infty      = '0105'.
ls_p0105-usrid      = 'email@teste.com'.
ls_p0105-usrid_long = 'email@teste.com'.

CALL FUNCTION 'HR_INFOTYPE_OPERATION'
  EXPORTING
    infty         = '0105'
    number        = ls_pa0105-pernr
    subtype       = ls_pa0105-subty
    validityend   = ls_pa0105-endda
    validitybegin = ls_pa0105-begda
    record        = ls_p0105
    operation     = ld_operation
  IMPORTING
    return        = ls_return.

```

## Bloqueio / Desbloqueio do Employee
- BAPI_EMPLOYEE_ENQUEUE
- BAPI_EMPLOYEE_DEQUEUE