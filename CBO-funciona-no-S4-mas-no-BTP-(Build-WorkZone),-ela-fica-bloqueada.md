Se você publicou um App SAP Fiori mas ao testar no BWZ, o mouse fica com o ícone de bloqueio e nada funciona, clique, selecionar etc, a interface esta totalmente bloqueada.   

<img width="955" height="396" alt="image" src="https://github.com/user-attachments/assets/408c200d-945d-43a3-bb90-ba1fe6b3eae4" />


A causa raiz desse problema é um bloqueio da URL do BTP no S4, conforme evidência abaixo, o parâmetro "framing" deve ser "true" para funcioanar.   

<img width="957" height="347" alt="image" src="https://github.com/user-attachments/assets/11d004a3-bd28-41a4-a59a-684d87dfc3c9" />

Mas onde isso é liberado no S4? Siga o procedimento:

1) Logue no SAPGUI  
2) Acesse a transação UCONCOCKPIT e selecione o cenário "C Cenário lista permits.HTTP"   
<img width="676" height="287" alt="image" src="https://github.com/user-attachments/assets/e2a4df7f-8638-43b2-95ee-3c8846875baf" />

Duplo clique na linha 2  

<img width="606" height="335" alt="image" src="https://github.com/user-attachments/assets/fa9361e1-3926-43da-a912-fbaa04576f3f" />  

Alterne para o modo Edição e insira um novo registro   
<img width="743" height="280" alt="image" src="https://github.com/user-attachments/assets/f760b998-9249-4c52-a513-86dfe4a76759" />   

Insira a URL ou o prefixo da URL com asterisco para permitir, coloque a porta 443 e dê OK.   
<img width="453" height="258" alt="image" src="https://github.com/user-attachments/assets/3fe7a971-5369-46be-9875-b69112249980" />

Salve e teste novamente a aplicação no BTP, recomendo que faça um refresh da aplicação, limpe o cache para garantir que o JSON atualizado seja requisitado do servidor.

Preste atenção no mandante que esta sendo solicitado, essa configuração é por mandante, verifique se esta mexendo no mesmo mandante que o BTP esta acessando. Na dúvida, libere em todos.



 





