Campos do framework
```abap
%CID = Content ID é a chave primária temporária da sua instância, é usada quando a chave primária ainda não foi gerada
%CID_REF = Content ID de referência, é usado nas composições, quando é necessário referenciar o %CID do parent
%PID = 
%DATA = Estrutura com os campos da sua entidade (sem os campos do framework)
%CONTROL = Permite que você ligue / desligue os campos para criar, atualizar, remover e consultar dados
%TKY = Contém os campos da sua chave primária
```

Operação de leitura (1 entidade)
```abap
DATA: lt_tab TYPE TABLE FOR READ IMPORT zi_zso_header_001.
DATA: ls_tab LIKE LINE OF lt_tab.

CLEAR ls_tab.

" chave primária
ls_tab-%tky-Soid = 1.

" campos que você quer retornar
ls_tab-%control-Customerid   = if_abap_behv=>mk-on.
ls_tab-%control-Customername = if_abap_behv=>mk-on.

APPEND ls_tab TO lt_tab.

READ ENTITY zi_zso_header_001
FROM lt_tab
RESULT DATA(lt_dados)
FAILED DATA(ls_failed)
REPORTED DATA(ls_reported).

CALL METHOD lo_out->write
	EXPORTING
	  data = lt_dados
	  name = 'Dados'.
```

Operação de leitura (entidade root e composição)
```abap
READ ENTITIES OF zi_zso_header_001

ENTITY Header
ALL FIELDS WITH VALUE #( ( %tky-Soid = 1 ) )
RESULT DATA(lt_dados1)

ENTITY Header
BY \_item
ALL FIELDS WITH VALUE #( ( %tky-Soid = 1 ) )
RESULT DATA(lt_dados2)

FAILED DATA(ls_failed)
REPORTED DATA(ls_reported).

CALL METHOD lo_out->write
  EXPORTING
	data = lt_dados1
	name = 'Dados1'.

CALL METHOD lo_out->write
  EXPORTING
	data = lt_dados2
	name = 'Dados2'.
```

Operação de Criação
```abap
" Cria uma tabela interna com os campos de dados e os campos do framework
" que iniciam com %
DATA: lt_header TYPE TABLE FOR CREATE zi_zso_header_001.

DATA: ls_header LIKE LINE OF lt_header.

CLEAR ls_header.

" passar o CID (obrigatório para funcionar)
ls_header-%cid = '3'.

" preencha os dados
ls_header-Erdat        = sy-datum.
ls_header-Customerid   = 1.
ls_header-Customername = 'TESTE'.

" habilitar os campos para funcionar (obrigatório para funcionar)
ls_header-%control-Erdat        = if_abap_behv=>mk-on.
ls_header-%control-Customerid   = if_abap_behv=>mk-on.
ls_header-%control-Customername = if_abap_behv=>mk-on.

APPEND ls_header TO lt_header.

MODIFY ENTITIES OF zi_zso_header_001 " CDS Root Entity de Interface
ENTITY Header               " Apelido
CREATE FROM lt_header       " Dados + campos %
MAPPED DATA(ls_mapped)      " Mapeamento de chaves (table key value)
FAILED DATA(ls_failed)      " Detalhes da operação que não deu certo
REPORTED DATA(ls_reported). " Mensagens de erro

IF ls_failed IS NOT INITIAL.
  CALL METHOD lo_out->write
	EXPORTING
	  data = ls_failed
	  name = 'Failed'.
ELSE.
  COMMIT ENTITIES.

  CALL METHOD lo_out->write
	EXPORTING
	  data = lt_header
	  name = 'Dados'.
ENDIF.
```

Operação de criação por associação
```abap
DATA: lt_header TYPE TABLE FOR CREATE zi_zso_header_001.
DATA: ls_header LIKE LINE OF lt_header.
DATA: lt_item TYPE TABLE FOR CREATE zi_zso_header_001\_item.
DATA: ls_item LIKE LINE OF lt_item.

DATA: lt_target LIKE ls_item-%target.
DATA: ls_target LIKE LINE OF lt_target.

" cabeçalho
CLEAR ls_header.
ls_header-%cid         = 'CAB'.
ls_header-Erdat        = sy-datum.
ls_header-Customerid   = 1.
ls_header-Customername = 'JOSÉ'.

ls_header-%control-Erdat        = if_abap_behv=>mk-on.
ls_header-%control-Customerid   = if_abap_behv=>mk-on.
ls_header-%control-Customername = if_abap_behv=>mk-on.

APPEND ls_header TO lt_header.

" item 1
ls_target-%cid  = 'ITEM1'.
ls_target-Matnr = '101'.
ls_target-Maktx = 'PILHA'.

ls_target-%control-Matnr = if_abap_behv=>mk-on.
ls_target-%control-Maktx = if_abap_behv=>mk-on.
APPEND ls_target TO lt_target.

ls_item-%cid_ref = 'CAB'.
ls_item-%target  = lt_target.
APPEND ls_item TO lt_item.

MODIFY ENTITIES OF zi_zso_header_001
ENTITY Header
CREATE FROM lt_header
CREATE BY \_item FROM lt_item
MAPPED DATA(ls_mapped)
FAILED DATA(ls_failed)
REPORTED DATA(ls_reported).

IF ls_failed IS INITIAL.
  COMMIT ENTITIES.
ENDIF.
```

Operação de modificação
```abap
" Cria uma tabela interna com os campos de dados e os campos do framework
" que iniciam com %
DATA: lt_header TYPE TABLE FOR UPDATE zi_zso_header_001.

DATA: ls_header LIKE LINE OF lt_header.

CLEAR ls_header.

" preencha os dados
ls_header-Soid         = 1. " Chave primária
ls_header-Erdat        = sy-datum.
ls_header-Customerid   = 4.
ls_header-Customername = 'TESTE 444444444'.

" habilitar os campos para funcionar (obrigatório para funcionar)
ls_header-%control-Erdat        = if_abap_behv=>mk-on.
ls_header-%control-Customerid   = if_abap_behv=>mk-on.
ls_header-%control-Customername = if_abap_behv=>mk-on.

APPEND ls_header TO lt_header.

MODIFY ENTITIES OF zi_zso_header_001 " CDS Root Entity de Interface
ENTITY Header               " Apelido
UPDATE FROM lt_header       " Dados + campos %
MAPPED DATA(ls_mapped)      " Mapeamento de chaves (table key value)
FAILED DATA(ls_failed)      " Detalhes da operação que não deu certo
REPORTED DATA(ls_reported). " Mensagens de erro

IF ls_failed IS NOT INITIAL.
  CALL METHOD lo_out->write
	EXPORTING
	  data = ls_failed
	  name = 'Failed'.
ELSE.
  COMMIT ENTITIES.

  CALL METHOD lo_out->write
	EXPORTING
	  data = lt_header
	  name = 'Dados'.
ENDIF.
```

Operação de exclusão
```abap
" Cria uma tabela interna com os campos de dados e os campos do framework
" que iniciam com %
DATA: lt_header TYPE TABLE FOR DELETE zi_zso_header_001.

DATA: ls_header LIKE LINE OF lt_header.

CLEAR ls_header.

" preencha os dados
ls_header-Soid = 1. " Chave primária
APPEND ls_header TO lt_header.

MODIFY ENTITIES OF zi_zso_header_001 " CDS Root Entity de Interface
ENTITY Header               " Apelido
DELETE FROM lt_header       " Dados + campos %
MAPPED DATA(ls_mapped)      " Mapeamento de chaves (table key value)
FAILED DATA(ls_failed)      " Detalhes da operação que não deu certo
REPORTED DATA(ls_reported). " Mensagens de erro

IF ls_failed IS NOT INITIAL.
  CALL METHOD lo_out->write
	EXPORTING
	  data = ls_failed
	  name = 'Failed'.
ELSE.
  COMMIT ENTITIES.

  CALL METHOD lo_out->write
	EXPORTING
	  data = lt_header
	  name = 'Dados'.
ENDIF.
```

Temos também a instrução que faz modificações em mais de uma entidade ao mesmo tempo (Cria, atualiza e deleta)
```abap
MODIFY ENTITIES OPERATIONS
```