Para obter o X-CSRF-Token, siga os passos nessa ordem!  
  
1 - Criar um cabeçalho na mensagem
X-CSRF-Token: Fetch
  
<img width="960" height="230" alt="image" src="https://github.com/user-attachments/assets/1b7cfede-d54b-41eb-baf2-11b0b8e999f2" />
  
2 - Criar uma requisição HTTP e informar o cabeçalho X-CSRF-Token   
  
<img width="597" height="192" alt="image" src="https://github.com/user-attachments/assets/45ddb117-216d-4454-89f2-222f62b36597" />
  
3 - Configurar seu iFlow HTTP Session Reuse: On Integration Flow  
  
<img width="570" height="266" alt="image" src="https://github.com/user-attachments/assets/1bf69280-84bd-4b1e-aedd-755755fdd641" />

4 - Setar o content type de acordo com o body que será enviado

Exemplos:
* Content-Type: application/json
* Content-Type: text/xml

5 - Após fazer a request para pegar o token, o payload (body) será apagado ou substituído, lembre-se de salvar nas propriedades e depois restaurar

6 - Ao fazer a requisição final POST, informar no adaptador HTTP que serão usados os cabeçalhos "X-CSRF-Token|Content-Type"

<img width="543" height="187" alt="image" src="https://github.com/user-attachments/assets/95dc70c1-45cd-4efd-aca9-f432d2cca2a5" />
