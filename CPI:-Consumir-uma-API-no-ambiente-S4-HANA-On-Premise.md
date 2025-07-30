Acesse o endereço da APIs do SAP e procure a API que deseja consumir
https://api.sap.com/

Clique em S4/HANA Cloud Private Edition para ambientes S4 On Premise

**Atenção! Caso não encontre uma API de acordo com o seu sistema, faça uma busca geral (sem especificar o sistema) pois algumas estão disponíveis apenas de forma genérica e não aparecem!**
  
<img width="640px" height="auto" alt="image" src="https://github.com/user-attachments/assets/4022435a-4342-41b3-8110-5b2c2db506ad" />

Clique em APIs e All  

<img width="640px" height="auto" alt="image" src="https://github.com/user-attachments/assets/d5cadc9d-b6e3-4912-969f-6c7738e5a83b" />

Pesquise qual API deseja consumir  

<img width="640px" height="auto" alt="image" src="https://github.com/user-attachments/assets/9776fc9d-7257-44e4-b9a5-f03e159379ad" />

Para registrar o serviço odata, se for odata v2, você registra na maint service. Se for odata v4, você precisa fazer via Eclipse, criando um service binding, informando a service definition da API.

# IMPORTANTE!  
Verifique se a API realmente esta disponível no ambiente que você esta tentando usar, não adianta tentar usar uma API que só existe no Public Edition, no Private Edition.

Se precisar testar em outro client, use a transação SCC1 para copiar a configuração de publicação para outro client.

# Publicar serviço Odata V2

Use a transação /IWFND/MAINT_SERVICE

# Publicar serviço Odata V4

Use a transação /IWFND/V4_ADMIN

Clique no botão "Publish Service Groups"

<img width="640" height="auto" alt="image" src="https://github.com/user-attachments/assets/ac93ee8f-b1e7-463d-a3be-7afb9e074a0e" />


Procure a API que deseja publicar, conforme exemplo abaixo  

<img width="640" height="auto" alt="image" src="https://github.com/user-attachments/assets/c6f0bf1c-de39-4cbc-90cd-f61484282e43" />

Para consumir, clique no botão "Service Test"

<img width="640" height="auto" alt="image" src="https://github.com/user-attachments/assets/97e1d80c-7de5-4879-bc5e-5f4b036d50d6" />


Escolha a entidade e faça uma consulta

<img width="640" height="auto" alt="image" src="https://github.com/user-attachments/assets/d09128e6-6ab1-4fd2-8404-9ce140ab8b73" />


Para incluir os itens, use o expand exemplo

/sap/opu/odata4/sap/api_purchaseorder_2/srvd_a2x/sap/purchaseorder/0001/PurchaseOrder('4500000037')?$expand=_PurchaseOrderItem

Para ver os valores disponíveis para expandir, consulte a documentação da API

<img width="640" height="auto" alt="image" src="https://github.com/user-attachments/assets/71adf379-7b52-40de-b91d-44bd5cdecafb" />

# O perfil virus scan /IWBEP/V4/ODATA_UPLOAD não está ativo

Se estiver recebendo o erro "O perfil virus scan /IWBEP/V4/ODATA_UPLOAD não está ativo (consultar nota SAP 3027559)", siga o procedimento da nota 3027559

Solução
A solução depende da exceção real e se você deseja que seus dados de solicitação sejam verificados por um scanner de vírus ou não.

Se a mensagem indicar que o perfil /IWBEP/V4/ODATA_UPLOAD ou /IWBEP/CP/ODATA_DOWNLOAD não existe, este perfil não foi encontrado na transação VSCANPROFILE. Uma vez que estes perfis são enviados regularmente pela SAP, você deve verificar com o administrador do sistema o motivo pelo qual o perfil está em falta.

Se a mensagem for sobre um perfil virus scan não ativo /IWBEP/V4/ODATA_UPLOAD, a solução depende de você querer que seus dados de solicitação sejam escaneados por um scanner de vírus.

Se você quiser que ele seja escaneado, certifique-se de que existe um perfil "Padrão" ativo na transação VSCANPROFILE, bem como um perfil ativo /IWBEP/V4/ODATA_UPLOAD.

Se você não quiser que ele seja escaneado, é possível ignorar as exceções sobre perfis virus scan inativos; para isso, utilize a transação /IWFND/VIRUS_SCAN e marque o campo de seleção "Omitir exceções para virus scan" no campo de seleção V4 "Opções virus scan". Por fim, pressione "Executar" (F8).

Considere: no caso do proxy do cliente, um perfil virus scan inativo /IWBEP/CP/ODATA_DOWNLOAD não irá criar uma exceção; em vez disso, a solicitação é simplesmente executada sem escanear vírus.
