# 401 Unauthorized quando chama o endpoint do CPI

Crie uma instância no BTP  
Service: SAP Process Integration Runtime  
Plan: integration-flow  
Runtime Environment: Cloud Foundry  
Space: dev  
Instance Name: pi-runtime-trial  

<img width="640" height="auto" alt="image" src="https://github.com/user-attachments/assets/df419f41-4584-4509-be9f-4bca0ed0bb34" />

Após criar a instância, crie uma Service Key, só é obrigatório o nome da chave.
Após gerar a chave, visualize. O usuário é o clientid e a senha é o clientsecret.
Para chamar o endpoint, basta informado como Basic Authentication.


# 403 Unauthorized quando chama o endpoint do CPI

Desmarcar o flag "CSRF Protected" nas conexões dentro do iFlow

## Como saber a URL da integração?
- Faça o deploy do iflow
- Acesse o monitor de integrações
- Acesse o App "Manage Integration Content - All"
- O endpoint vai aparecer automaticamente, se não aparecer na hora, aguarde um pouco

![image](https://github.com/user-attachments/assets/347d1ad3-a196-4e94-8e98-b3d45442cc35)


# Ao configurar uma porta lógica no SOAMANAGER e testar, você recebe o erro ICM_HTTP_HOST_UNKNOW

Solução: Em pesquisa

