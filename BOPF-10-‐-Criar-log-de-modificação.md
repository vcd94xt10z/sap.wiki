Obs.: estrutura /BOBF/S_ADMIN não existe no MiniSAP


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