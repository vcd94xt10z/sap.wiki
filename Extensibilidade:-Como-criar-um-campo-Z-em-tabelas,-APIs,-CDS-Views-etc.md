Esse APP provavelmente só esta disponível no S4/HANA. No ECC, você provavelmente vai ter que ver se tem algum projeto de extensão na CMOD ou criar um append manualmente na tabela standard, tudo depende do que você precisa fazer.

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

Publique. Durante a publicação, DUMPs podem ocorrer no sistema pois o aplicativo esta modificando uma série de objetos como tabelas, programas, views etc, aguarde a conclusão.

Após publicar, o status do campo ficará assim:





