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