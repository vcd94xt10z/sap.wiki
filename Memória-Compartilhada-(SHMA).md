Para utilizar a memória compartilhada no SAP, siga os passos.

**Criação da classe ROOT**
1) Entre na transação "SE24" e crie a classe "ZCL_SHMA_PO_ROOT1".
2) Marque o flag "Shared-Memory-Enabled"
3) Implemente a interface "IF_SHM_BUILD_INSTANCE"
4) Crie um atributo "md_name" de instância e publico
5) Crie métodos set e get para este atributo (é obrigatório)
6) Entre na implementação do método "IF_SHM_BUILD_INSTANCE~BUILD" e coloque um comentário qualquer dentro
7) Ative a classe inteira
8) Segue abaixo o código fonte da classe caso queira copiar e colar

```abap
class ZCL_SHMA_PO_ROOT1 definition
  public
  final
  create public
  shared memory enabled .

public section.

  interfaces IF_SHM_BUILD_INSTANCE .

  data MD_NAME type STRING .

  methods SET_NAME
    importing
      !ID_NAME type STRING .
  methods GET_NAME
    returning
      value(RD_NAME) type STRING .
protected section.
private section.
ENDCLASS.



CLASS ZCL_SHMA_PO_ROOT1 IMPLEMENTATION.


* <SIGNATURE>---------------------------------------------------------------------------------------+
* | Instance Public Method ZCL_SHMA_PO_ROOT1->GET_NAME
* +-------------------------------------------------------------------------------------------------+
* | [<-()] RD_NAME                        TYPE        STRING
* +--------------------------------------------------------------------------------------</SIGNATURE>
method GET_NAME.
  rd_name = me->md_name.
endmethod.


* <SIGNATURE>---------------------------------------------------------------------------------------+
* | Static Public Method ZCL_SHMA_PO_ROOT1=>IF_SHM_BUILD_INSTANCE~BUILD
* +-------------------------------------------------------------------------------------------------+
* | [--->] INST_NAME                      TYPE        SHM_INST_NAME (default =CL_SHM_AREA=>DEFAULT_INSTANCE)
* | [--->] INVOCATION_MODE                TYPE        SHM_CONSTR_INVOCATION_MODE (default =CL_SHM_AREA=>INVOCATION_MODE_EXPLICIT)
* +--------------------------------------------------------------------------------------</SIGNATURE>
method IF_SHM_BUILD_INSTANCE~BUILD.
endmethod.


* <SIGNATURE>---------------------------------------------------------------------------------------+
* | Instance Public Method ZCL_SHMA_PO_ROOT1->SET_NAME
* +-------------------------------------------------------------------------------------------------+
* | [--->] ID_NAME                        TYPE        STRING
* +--------------------------------------------------------------------------------------</SIGNATURE>
method SET_NAME.
  md_name = id_name.
endmethod.
ENDCLASS.
```

**Criação da área de memória**
1) Entre na transação "SHMA"
2) Crie a área de memória com o nome "ZCL_SHMA_PO_AREA1"
3) Informe a root class "ZCL_SHMA_PO_ROOT1"
4) Marque o flag "Auto Area Build"
5) No campo "Constructor class" informe "ZCL_SHMA_PO_ROOT1"
6) No campo "Area Structure" informe "Auto Start for Read Request and Every Invalidation"
7) Salve

![image](https://user-images.githubusercontent.com/1169971/154479256-d45ae5d5-e785-4b8a-8a3b-37e9da5f6553.png)

**Ler / gravar na memória compartilhada**
1) Entre na transação "SE38"
2) Crie o report "ZTEST_SHMA"
3) Copie e cole o código fonte abaixo

```abap
REPORT ZTEST_SHMA.

SELECTION-SCREEN BEGIN OF BLOCK main WITH FRAME.
  PARAMETERS: p_name TYPE string.
SELECTION-SCREEN END OF BLOCK main.

START-OF-SELECTION.
  PERFORM read.
  PERFORM write.
  PERFORM read.

FORM read.
  DATA: lo_area TYPE REF TO zcl_shma_po_area1,
        lo_root TYPE REF TO zcl_shma_po_root1.

  TRY.
    zcl_shma_po_area1=>build( ).
  CATCH cx_shma_not_configured.
    RETURN.
  CATCH cx_shm_inconsistent.
    RETURN.
  CATCH cx_shm_build_failed.
    RETURN.
  ENDTRY.

  TRY.
    lo_area = zcl_shma_po_area1=>attach_for_read( ).
  CATCH cx_shm_pending_lock_removed.
    RETURN.
  CATCH cx_shm_change_lock_active.
    RETURN.
  CATCH cx_shm_version_limit_exceeded.
    RETURN.
  CATCH cx_shm_exclusive_lock_active.
    RETURN.
  CATCH cx_shm_inconsistent.
    RETURN.
  CATCH cx_shm_no_active_version.
    RETURN.
  ENDTRY.

  lo_root ?= lo_area->get_root( ).
  IF lo_root IS  INITIAL.
    CREATE OBJECT lo_root AREA HANDLE lo_area.
  ENDIF.

  DATA: ld_name TYPE string.
  ld_name = lo_root->get_name( ).
  WRITE ld_name.

  lo_area->detach( ).
ENDFORM.

FORM write.
  DATA: lo_area TYPE REF TO zcl_shma_po_area1,
        lo_root TYPE REF TO zcl_shma_po_root1.

  TRY.
    zcl_shma_po_area1=>build( ).
  CATCH cx_shma_not_configured.
    RETURN.
  CATCH cx_shm_inconsistent.
    RETURN.
  CATCH cx_shm_build_failed.
    RETURN.
  ENDTRY.

  TRY.
    lo_area = zcl_shma_po_area1=>attach_for_update( ).
  CATCH cx_shm_pending_lock_removed.
    RETURN.
  CATCH cx_shm_change_lock_active.
    RETURN.
  CATCH cx_shm_version_limit_exceeded.
    RETURN.
  CATCH cx_shm_exclusive_lock_active.
    RETURN.
  CATCH cx_shm_inconsistent.
    RETURN.
  CATCH cx_shm_no_active_version.
    RETURN.
  ENDTRY.

  lo_root ?= lo_area->get_root( ).
  IF lo_root IS  INITIAL.
    CREATE OBJECT lo_root AREA HANDLE lo_area.
  ENDIF.

  CALL METHOD lo_root->set_name( p_name ).

  lo_area->set_root( lo_root ).
  lo_area->detach_commit( ).
endform.
```

Testes
Para ver tudo funcionando, siga os passos:
1) Execute o report "ZTEST_SHMA"
2) Informe um nome qualquer
3) Execute (F8)
4) Veja que o report imprime o nome gravado anteriormente, grava o novo nome e depois imprime o nome novamente

Fique a vontade para ver o código fonte, debugar, compartilhar etc. 
Este é apenas uma simplificação do tutorial abaixo para testes mais rápidos.
Se você for usar esse recurso de memória compartilhada, claro que você terá outros nomes de classes, área de memória, atributos etc.

Tutorial resumido, adaptado e traduzido do post abaixo
https://blogs.sap.com/2020/04/28/shared-memory-objects-transfer-data-between-abap-programs/

Palavras chave: SAP, ABAP, SHMA, Memória Compartilhada
