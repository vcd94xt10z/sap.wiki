Após criar sua conta no BTP

- Adicione o Integration Suite no meu "Instances and Subscriptions"
- Tente acessar o Integration Suite pelo link, caso apareça uma página em branco na URL "/manageTenant/is-landing/v1.0/unauthorized", aguarde pelo menos 1 hora e tente novamente, limpe o cache, atualize a página.

Após entrar no Integration Suite
- Clique em "Add Capabilities"
- Marque "Build Integration Scenarios"
- Next, Next, Activate

Após concluir o processo anterior, o tile "Build Integration Scenarios" não tem ação. Para ajustar, 

Crie uma role collection "CPI" e adicione:
- Todas que começam com "AuthGroup_", exceto AuthGroup_ReadOnly.
- MessagingSend
- Salve

Vincule a Role Collection "CPI" a seu usuário e todas que comecem com "PI_"
Salve

Instances and Subscriptions
Crie uma instância "Process Integration Runtime"
Depois entre e cadastre uma Service Key, para gerar clientid e clientsecret

Quando for fazer deploy, na primeira vez, pode ser que dê erros, aguarde pelo menos umas 3 horas e tente novamente.

Transações uteis no SOAMANAGER: 
- SRT_ELOG: Log de erros
- srt_util: Monitor
