Vamos supor que você deseja cadastrar um produto usando POST mas precisa de um X-CSRF-Token. Primeiro você vai fazer uma requisição GET para pegar o token e depois vai repassar o token na requisição POST.

Siga os passos nessa ordem!  

1 - Configurar seu iFlow HTTP Session Reuse: On Integration Flow  
  
<img width="570" height="266" alt="image" src="https://github.com/user-attachments/assets/1bf69280-84bd-4b1e-aedd-755755fdd641" />

2 - Salvar seu payload atual da mensagem para não perder quando for solicitar o token, você pode salvar nas propriedades usando groovy ou content modifier
  
3 - Criar um cabeçalho na mensagem (Usando Groovy ou Content Modifier)
X-CSRF-Token: Fetch
  
<img width="960" height="230" alt="image" src="https://github.com/user-attachments/assets/1b7cfede-d54b-41eb-baf2-11b0b8e999f2" />
  
4 - Criar uma requisição HTTP (Request Reply com adaptador HTTP) e informar o cabeçalho X-CSRF-Token   
  
<img width="597" height="192" alt="image" src="https://github.com/user-attachments/assets/45ddb117-216d-4454-89f2-222f62b36597" />
  
5 - Setar o content type de acordo com o body que será enviado (antes de fazer a requisição POST, via Groovy ou Content Modifier)

Exemplos:
* Content-Type: application/json
* Content-Type: text/xml

5 - Restaurar payload desejado antes de fazer o post, pode ser feito via groovy ou content modifier

6 - Ao fazer a requisição final POST, informar no adaptador HTTP que serão usados os cabeçalhos "X-CSRF-Token|Content-Type"

<img width="543" height="187" alt="image" src="https://github.com/user-attachments/assets/95dc70c1-45cd-4efd-aca9-f432d2cca2a5" />
