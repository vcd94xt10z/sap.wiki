Após criar sua conta no BTP

# Instances and Subscriptions
- Adicione o Integration Suite
- Tente acessar o Integration Suite pelo link, caso apareça uma página em branco na URL "/manageTenant/is-landing/v1.0/unauthorized", aguarde pelo menos 1 hora e tente novamente, limpe o cache, atualize a página.

Após conseguir entrar no Integration Suite
- Clique em "Add Capabilities"
- Marque "Build Integration Scenarios"
- Next, Next, Activate

Após concluir o processo anterior, o tile "Build Integration Scenarios" não tem ação. 

Para ajustar, crie uma role collection "CPI" e adicione:
- Todas que começam com "AuthGroup_", exceto AuthGroup_ReadOnly.
- MessagingSend
- Salve

Vincule a Role Collection "CPI" a seu usuário e todas que comecem com "PI_"
Salve

# Instances and Subscriptions
Crie uma instância "Process Integration Runtime"  
Depois entre e cadastre uma Service Key, para gerar clientid e clientsecret

Quando for fazer deploy, na primeira vez, pode ser que dê erros, aguarde pelo menos umas 3 horas e tente novamente.

Transações úteis no SOAMANAGER: 
- SRT_ELOG: Log de erros
- SRT_UTIL: Monitor de mensagens

# Resolver o erro You are not authorized to access the page "shell/design/package" or the page does not exist; contact your application or tenant administrator.

Aguarde e tente novamente mais tarde que vai dar certo. No meu teste (15/07/2025) demorou 1 hora mais ou menos após a configuração (add capabilities e atribuir as roles)