# Upload da imagem

Entre na transação oaer e informe o filtro abaixo. No object key, informe o nome que desejar

![image](https://user-images.githubusercontent.com/1169971/195173459-50b9a967-6be6-4e0c-b4fb-8ca1d9a0ce07.png)

Duplo clique no Screen para enviar a imagem

![image](https://user-images.githubusercontent.com/1169971/195173772-ce5bf898-404b-4837-b072-17e5039a19a2.png)

De OK

![image](https://user-images.githubusercontent.com/1169971/195174043-056b8b2e-833a-4cab-b6ee-deb82f382cb5.png)

Após enviar, a arvore ficará assim

![image](https://user-images.githubusercontent.com/1169971/195174144-262e6454-ae1c-4e89-b43d-e0c3761dd34e.png)

# Criando o ALV

Copie o template e modifique

```abap
REPORT ZTESTE_ALV_LOGO.

DATA: lt_message  TYPE STANDARD TABLE OF saplane.
DATA: ls_message  TYPE saplane.
DATA: ls_fieldcat TYPE slis_fieldcat_alv.
DATA: lt_fieldcat TYPE STANDARD TABLE OF slis_fieldcat_alv.

START-OF-SELECTION.
  CLEAR lt_message.
  CLEAR lt_fieldcat.

  CLEAR ls_message.
  ls_message-planetype = 'A'.
  APPEND ls_message TO lt_message.

  CLEAR ls_message.
  ls_message-planetype = 'B'.
  APPEND ls_message to lt_message.

  CLEAR ls_fieldcat.
  ls_fieldcat-fieldname = 'PLANETYPE'.
  ls_fieldcat-seltext_m = 'Tipo'.
  ls_fieldcat-outputlen = 10.
  APPEND ls_fieldcat TO lt_fieldcat.

  CALL FUNCTION 'REUSE_ALV_GRID_DISPLAY'
    EXPORTING
      i_callback_program     = sy-repid
      i_callback_top_of_page = 'TOP_OF_PAGE'
      i_grid_title           = 'Mensagens'
      it_fieldcat            = lt_fieldcat
      i_save                 = 'X'
    TABLES
      t_outtab               = lt_message
    EXCEPTIONS
      program_error          = 1
      others                 = 2.

FORM TOP_OF_PAGE.
  DATA: lt_listheader TYPE slis_t_listheader.
  DATA: ls_listheader LIKE LINE OF lt_listheader.

  CLEAR ls_listheader.
  ls_listheader-typ  = 'H'.
  ls_listheader-info = 'TESTE'.
  APPEND ls_listheader TO lt_listheader.

  CLEAR ls_listheader.
  ls_listheader-typ  = 'A'.
  ls_listheader-info = 'Testando texto e imagem no alv'.
  APPEND ls_listheader TO lt_listheader.

  CALL FUNCTION 'REUSE_ALV_COMMENTARY_WRITE'
    EXPORTING
      it_list_commentary = lt_listheader
      i_logo             = 'LOGO'.
ENDFORM.
```

# Resultado

![image](https://user-images.githubusercontent.com/1169971/195174475-cd8c61b7-115a-4864-a9df-4c814ec286c6.png)


