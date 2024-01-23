Na ordem de venda, para criar uma validação ao clicar em salvar, coloque o código abaixo.

Dessa forma, após dar a mensagem, o usuário volta a poder editar a ordem e corrigir o preenchimento.

![image](https://github.com/vcd94xt10z/sap/assets/1169971/19295eee-9aa3-4c75-9622-6810079edef7)



```abap
FORM USEREXIT_SAVE_DOCUMENT_PREPARE.
  IF sy-ucomm = 'SICH'.
    IF VBKD-BSTKD = 'ERRO'.
      MESSAGE 'Data de remessa não pode ser maior a data atual' TYPE 'S' DISPLAY LIKE 'E'.
      PERFORM FOLGE_GLEICHSETZEN(SAPLV00F).
      FCODE = 'ENT1'.
      SET SCREEN SYST-DYNNR.
      LEAVE SCREEN.
    ENDIF.
  ENDIF.
ENDFORM.
```