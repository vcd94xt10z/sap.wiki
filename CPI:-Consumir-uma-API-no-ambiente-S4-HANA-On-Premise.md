Acesse o endereço da APIs do SAP e procure a API que deseja consumir
https://api.sap.com/

Clique em S4/HANA Cloud Private Edition para ambientes S4 On Premise
  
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


