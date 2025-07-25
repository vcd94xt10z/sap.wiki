Esse APP provavelmente só esta disponível no S4/HANA. No ECC, você provavelmente vai ter que ver se tem algum projeto de extensão na CMOD ou criar um append manualmente na tabela standard, tudo depende do que você precisa fazer.

## Libere os Apps

Você precisa dos seguintes apps:
* Campos personalizados (F1481)
* Configurar pacotes de software (F1590)
* Registrar ampliações para transporte (F1589)

## Crie o campo e publique

Procure o App "Campos personalizados", se não estiver aparecendo, solicite permissão ao seu usuário 

Objeto Semântico / Ação: CustomField-manage
 
<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/5a60b9f8-928e-43f3-b50f-a0f16470f77f" />

Clique no "+"  

<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/0f6369a6-a2b3-4cda-a081-8d8cd34bec78" />  

Informe os dados do campo

No contexto comercial, procure o que mais se enquadra. Escolhi "Suprimento: documento de compra (MM_PURDOC_HEADER)" porque quero cria-lo na tabela EKKO e usar na API api_purchaseorder_2  

<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/ffeaff51-430f-4765-bd76-566b2fde3aef" />


Na documentação da API, na parte de extensibilidade, também diz que esse é o contexto correto  
https://api.sap.com/api/OP_PURCHASEORDER_0001/overview  

<img width="600" height="auto" alt="image" src="https://github.com/user-attachments/assets/aada23c8-061c-419f-b7d4-4d72e19b93df" />

Ative nos pontos onde deseja  

<img width="1004" height="412" alt="image" src="https://github.com/user-attachments/assets/01de379b-7b3d-4c57-a427-a7c116f04e16" />

<img width="1004" height="203" alt="image" src="https://github.com/user-attachments/assets/613e5d58-d4b4-4237-9bac-1220a76b7017" />

Clique no botão "Publicar". Durante a publicação, DUMPs podem ocorrer no sistema pois o aplicativo esta modificando uma série de objetos como tabelas, programas, views etc, aguarde a conclusão.

Após publicar, o status do campo ficará assim   
<img width="484" height="224" alt="Print1" src="https://github.com/user-attachments/assets/06ec19cd-5b2b-40c3-8785-e673b549c4ad" />

A partir desse momento, o campo já foi inserido no sistema porém em um pacote local temporário, você pode conferir por exemplo:

Tabela Transparente EKKO   
<img width="664" height="162" alt="Print3" src="https://github.com/user-attachments/assets/1ebd72c5-af3c-4e64-a9e8-f4b91188301c" />

API  
<img width="450" height="320" alt="Print2" src="https://github.com/user-attachments/assets/e089bb2e-d077-46a0-94fc-2ad83b104f69" />

Transação ME21N/ME22N/ME23N  
<img width="622" height="166" alt="image" src="https://github.com/user-attachments/assets/57dd3209-69a9-411f-99b1-19f42f721126" />

Entre outros objetos. Dessa forma, você já consegue usar o campo pra tudo, já esta funcionando. Você pode passar esse campo na API e já vai inserir na EKKO ou passar algum valor pela ME21N ou ME22N, não precisa de nenhuma ação adicional.

## Crie um pacote e request

* Crie uma request de workbench
* Crie um pacote e coloque na request
* Entre no App Configurar pacotes de software
* Clique no botão "Adicionar registro"
* Procure seu pacote e selecione
* Após aparecer a linha do pacote, use o match code para procurar a request

## Mova as alterações para uma request transportável

* Entre no App "Registrar ampliações para transporte"
* Selecione a sua ampliação e clique no botão "Reatribuir a pacote"
* Selecione o pacote destino
* Pronto, as alterações já estão em uma request transportável

Para mais informações, você pode acessar o artigo que me baseei abaixo   

https://community.sap.com/t5/enterprise-resource-planning-blog-posts-by-members/sap-s-4hana-create-custom-field-and-logic-transporting-and-delete-process/ba-p/13684532
