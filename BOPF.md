# BOPF

BOPF - sigla para Business Object Processing Framework, algo como “estrutura para processamento de objeto de negócio” ­- é um framework ABAP orientado a objetos que permite abstrair e manipular entidades que representam regras de negócio, por exemplo, um BOPF pode ser modelado para representar Ordens de Frete, Ordens de Venda, Pedidos de Compra etc.  

Uma instância no BOPF seria equivalente a um registro em uma tabela de banco.

Limitado a ambientes on-premisse

![image](https://github.com/vcd94xt10z/sap/assets/1169971/d4a4d224-8134-45dc-bb2f-16f1150a5612)

## Transações
/n/BOBF/CONF_UI - Cockpit  
BOBF - Cockpit  
BOB - Criar  
BOBT - Testar BO  
BOBX - Design BO

## Criar BO
* Entre na transação BOBX
* Clique em Criar Business Object (Papel em branco ou F5)
* Informe o nome, descrição e salve, exemplo ZBO_ORDEM
* Informe no campo Interface Constant o nome de uma interface ZIF_BO_ORDEM
* Salve
* Na árvore, selecione "Node Structure" e "ROOT"
* Informe a descrição
* No campo "Data Structure" informe o nome da estrutura do DDIC que contém os campos do objeto
* No campo "Combined Structure" informe o nome da estrutura (será gerada automaticamente depois)
* No campo "Combined Table Type" informe o nome do tipo de tabela (será gerada automaticamente depois)
* No campo "Database Table" informe o nome da tabela no banco (será gerada automaticamente depois)
* Salve
* Vá no menu "Extras" > "Generate Dictionary Elements"
* Vá no menu "Extras" > "Generate Constant Interface"
* Vá no menu "Business Object" > "Check" > "Check & Correct"
* Vá no menu "Business Object" > "Check & Generate"
* Teste na transação BOBT
* Coloque o nome seu seu BO, insira os dados e salve
* Confira se os dados foram cadastrados na tabela de banco

## Criar sub Node
* Entre na transação BOBX
* Procure na árvore seu objeto
* Abra Node Structure > ROOT, clique com o direito do mouse > Create SubNode > Standard Node
* Node Name ITEM, description Item
* Node Type: Standard Node
* No campo "Data Structure" informe o nome da estrutura do DDIC que contém os campos do objeto
* No campo "Combined Structure" informe o nome da estrutura (será gerada automaticamente depois)
* No campo "Combined Table Type" informe o nome do tipo de tabela (será gerada automaticamente depois)
* No campo "Database Table" informe o nome da tabela no banco (será gerada automaticamente depois)
* Salve
* Vá no menu "Extras" > "Generate Dictionary Elements"
* Vá no menu "Extras" > "Generate Constant Interface"
* Vá no menu "Business Object" > "Check" > "Check & Correct"
* Vá no menu "Business Object" > "Check & Generate"
* Teste na transação BOBT
* Coloque o nome seu seu BO, insira os dados da ordem e na barra do ALV, tem um botão para acessar o subnode
* Cadastre os campos no subnó ITEM, cadastre duas linhas
* Salve
* Confira se os dados foram cadastrados na tabela de banco

# Como consultar um nó específico
* Entre na transação BOBT
* Informe seu BO
* Copie a chave primária do objeto na tabela de banco
* Clique na pastinha > "By key", escolha no nó desejado
* Clique em Novo, cole a chave do nó e dê OK
* Dessa forma, o sistema vai carregar os dados do nó e sub-nós

# Como criar uma Query
* Entre na transação BOBX
* Localize seu nó
* Ao expandir o nó, selecione a pasta Queries e clique com o direito "Create Query"
* Query name: select_all
* Salve
* Selecione o nó, menu Business Object > Check > Check & Correct
* Depois Business Object > Check > Check
* Clique no botão para gerar os objetos
* Entre na transação BOBT
* Selecione o nó
* Clique na pasta > By Query > SELECT_ALL
* Clique em OK no popup
* Os dados serão carregados, cada nó tem seus dados e os dados dos sub nodes

# Como criar uma Query por elemento
* Entre na transação BOBX
* Expanda Node elements > SEU_NO > Queries, clique com o direito "Create Query"
* Query name: select_by_element
* No campo Filter Strucutre, informe a mesma estrutura de dados do seu nó "Data Structure"
* Salve
* Selecione o nó, menu Business Object > Check > Check & Correct
* Depois Business Object > Check > Check
* Clique no botão para gerar os objetos
* Entre na transação BOBT
* Selecione o nó
* Clique na pasta > By Query > SELECT_BY_ELEMENT
* Preencha os campos desejados para filtrar
* Clique em OK no popup
* Os dados serão carregados, cada nó tem seus dados e os dados dos sub nodes

# Chaves alternativas
* Entre na transação BOBX
* Expanda Node elements > SEU_NO
* Pasta Alternative Keys > Create
* Alternative key name: OVID
* Alternative key unique: unique
* Data type: Informe o nome do elemento de dados desse campo
* Data table type: Informe o nome de um tipo de tabela que tem esse campo
* Salve
* Menu Business Object > Check > Check & Correct
* Menu Business Object > Check > Check
* Clique no botão para gerar os objetos
* Para melhora a performance das consultas, crie um indice na tabela de banco
* Entre na transação BOBT
* Selecione o nó
* Clique na pasta > By Alternative Key > Selecione a chave
* Informe o valor do campo e OK
* Os dados serão apresentados

# Validação da chave alternativa
* Entre na transação BOBX
* Expanda Node elements > SEU_NO
* Pasta Validations > Create > Action
* Validation Name: Exemplo val_ovid
* Class / interface: /BOBF/CL_LIB_V_ALT_KEY
* Salve
* Entre na aba "Target Actions"
* Marque todos os flags
* Salve
* Menu Business Object > Check > Check & Correct
* Menu Business Object > Check > Check
* Clique no botão para gerar os objetos
* Entre na transação BOBT
* Selecione o nó
* Clique na pasta > By Query > SELECT_ALL
* Clique OK no popup
* Insira um novo registro com a mesma chave do ovid, aperte ENTER
* O sistema vai informar que já existe um registro com a mesma chave

# Determination
* Vamos criar a determinação para setar o OVID!
* Entre na transação BOBX
* Expanda Node elements > SEU_NO
* Pasta Determinations > Create
* Determination Name: Exemplo SET_OVID
* Determination Cat.: Persistent
* Class/interface: ZCL_BO_OVID_ROOT
* De duplo clique no nome da classe para criar
* Salve o que esta sendo feito
* Você será encaminhado para a SE24, onde a classe será criada já herdando de outra classe
* Modifique o método EXECUTE

```abap
CLEAR et_failed_key.
CLEAR eo_message.
```
* Save e ative a classe
* Voltando a BOBX, entre na abap Trigger Conditions
* Expanda a arvore e marque o nó ROOT e o flag Create, que contém o OVID que será determinado
* No nó Attribute Assigment, marque OVID
* Na aba Evalutation Timepoints, marque o flag Before Save
* Salve
* Menu Business Object > Check > Check & Correct
* Menu Business Object > Check > Check
* Clique no botão para gerar os objetos

* Modifique a classe na SE24

```abap
METHOD execute.
CLEAR et_failed_key.
CLEAR eo_message.

DATA: lt_soheader TYPE ZBO_SOHEADER_T.
DATA: lv_nextid_n  TYPE n LENGHT 6.
DATA: lv_nextid    TYPE char6.

io_read->retrive(
EXPORTING
iv_node = is_ctx-node_key
it_key = it_key
IMPORTING
et_data = lt_soheader
).

SELECT MAX(soid)
FROM zbo_soheader
INTO @DATA(lv_orderid).

IF sy-subrc = 0.
lv_nextid_n = lv_nextid_n + 1.
ELSE.
lv_nextid = lv_orderid_n + 4.
lv_nextid = lv_nextid + 1.
CONDENSE lv_nextid.

CALL FUNCTION 'CONVERSION_EXIT_ALPHA_INPUT'
EXPORTING
input = lv_nextid
IMPORTING
output = lv_nextid_n.
ENDIF.

LOOP AT lt_soheader REFERENCE INTO DATA(lr_soheader) WHERE soid IS INITIAL.
lr_soheader->soid = lv_nextid_n.

TRY.
CALL METHOD io_modify->update
EXPORTING
iv_node = is_ctx-node_key
iv_key = lr_soheader->key
is_data = lr_soheader
it_changed_fields = VALUE #( ( zif_soheader_c=>sc_node_attribute-root-soid ) )
ENDLOOP.
CATCH /bobf/CX_FRW_CONTRCT_VIOLATION.
ENTRY.

lv_nextid_n = lv_nextid_n + 1.
ENDLOOP.
ENDMETHOD.
```

* Salve, ative e teste o cadastro, deixando o campo ovid vazio, pois ele será gerado

# Static Property
* Permite que você desabilite campos, deixe como obrigatório, somente leitura etc
* Acesse BOBX
* Selecione o objeto > Node Elements > ROOT > Static Properties > ROOT
* Na aba Attribute Properties
* Enable: Não exibe o campo nas telas, você pode desabilitar os campos de chaves do BO como KEY, PARENT_KEY, ROOT_KEY
* Read-Only: Não permite modificações, você pode marcas os campos gerados ou calculados pela classe
* Final: O campo não pode ser modificado após receber um valor
* Mandatory: Indica se o campo é obrigatório
* Salve
* Menu Business Object > Check > Check & Correct
* Menu Business Object > Check > Check
* Clique no botão para gerar os objetos
* Teste e verifique como fica no cadastro da BOBT

# Criar log de modificação
* Acesse BOBX
* Escolha seu nó
* Na sua estrutura, inclua a estrutura /BOBF/S_ADMIN para receber mais campos
* Salve e ative
* Menu Business Object > Check > Check & Correct
* Menu Business Object > Check > Check
* Clique no botão para gerar os objetos
* No seu nó, acesse Node Elements > ROOT > Determinations > Create
* Determination Name: SET_ADMIN
* Determination Cat.: Persistent
* Class/Interface: /BOBF/CL_D_ADMIN_DATA
* Aba Trigger Conditions,  marque ROOT e os flags Create e Update. 
* No nó Attribute Assigment, marque os campos que serão afetados, data e hora criação, usuário etc
* Na aba Evaluation Timepoints, marque Before Save (finalize)
* Salve 
* Menu Business Object > Check > Check & Correct
* Menu Business Object > Check > Check
* Clique no botão para gerar os objetos
* Teste e verifique como fica no cadastro/atualização na BOBT

# Mensagem na Determination
* Acesse BOBX
* Escolha seu nó
* Abra a classe que determina o SOID
* Modifique o método execute

```abap
DATA: ls_message TYPE symsg.

CLEAR ls_message.
ls_message-msgid = 'RSIWS'.
ls_message-msgno = '112'.
ls_message-msgty = 'S'.
ls_message-msgv1 = 'SO ID:'.
ls_message-msgv2 = '123'.

eo_message->add_message(
  is_msg = ls_message
  iv_node = is_ctx-node_key
  iv_key = lr_soheader_root->key
  iv_attribute = zif_soheader_c=>sc_node_attribute-root-soid
).
```

# Modelagem de ação
* Acesse a BOBX e carregue seu nó
* Crie uma nova ação no nó ROOT
* Action name: set_status_liberado
* Action cardinaliry: Multiple Node Instances
* Implementing Class: ZCL_A_LC_STATUS_SET_LIBERADO
* Exporting parameter: No exporting parameter
* Salve
* Dê duplo clique na classe para criar
* Modifique o método Execute

```abap
DATA: lt_req_attribute TYPE /bobf/t_frw_name.
DATA: lt_soheader_root TYPE zsoheader_t_root.

CLEAR et_failed_key.
CLEAR eo_message.
CLEAR et_data.
CLEAR et_data_link.
CLEAR ev_static_action_failed.

INSERT VALUE #( zif_soheader_c-sc_node_attribute-root-status ) 
  INTO TABLE lt_req_attribute.

io_read->retrive(
  EXPORTING
    iv_node = ZIF_SOHEADER_C=>sc_node-root 
    it_key = it_key
    iv_fill_data = abap_true
    it_requested_attributes = lt_req_attribute
  IMPORTING
    et_data = lt_soheader_root
).


LOOP AT lt_soheader_root REFERENCE INTO DATA(lr_soheader_roo) WHERE status IS NOT INITIAL.
  lr_order_root->status = 'A'.

  lo_modify->update(
    iv_node = is_ctx-node_key
    iv_key  = lr_soheader_root->key
    is_data = lr_soheader_root
    it_changed_fields = lt_req_attribute
).
ENDLOOP.
```
* Salve e ative

* Salve e ative tudo
* Volte na BOBX, selecione seu nó
* Menu Business Object > Check > Check & Correct
* Menu Business Object > Check > Check
* Clique no botão para gerar os objetos

# Tutoriais
https://www.youtube.com/watch?v=nLEMAGLYtCw&list=PLkAGR2L-Uc1bm9LnJp3x_im4qiqDKnNa0&index=4
https://gocoding.org/pt/estrutura-de-processamento-de-objetos-de-neg%C3%B3cios-sap-bopf/  
https://community.sap.com/topics/abap/bopf  
https://www.youtube.com/watch?v=Ji3iooGW7ZQ&ab_channel=PankajKumar-SAPTechTrainer  
https://abap-blog.ru/wp-content/uploads/2020/04/07-BOPF-Validations.pdf  