Atualizado 13/03/2024!!

* Entre no BAS
* Logue no Cloud Foundry (A senha do SAP Universal ID e do CloudFoundry podem ser diferentes, caso esteja dando erro ao logar, redefina a senha. Os passo a passo pode ser visto nos links abaixo

https://community.sap.com/t5/customer-relationship-management-blogs-by-sap/how-to-reset-your-s-user-password/ba-p/13465003  
https://accounts.sap.com/ui/createForgottenPasswordMail?spId=55365985e4b07dc3abdfc16c&targetUrl=&sourceUrl=  

* Crie um App na opção "Project from template"
* List Report Page
* Data Source: Connect to a System
* System: Cloud Foundry (tem que ser Cloud Foundry senão o App não é enviado ao repositório HTML5 Apps)
* Escolha sua entidade, etc
* Marque para configurar o launchpad e o deploy 
* Finalize
* Faça sua aplicação
* Para enviar ao cloudfoundry, clique com o direito no arquivo mta.yaml e clique em "Build MTA Project"
* Faça Deploy, ao finalizar seu app estará disponível como HTML5 Apps, ficando visível no SAP Build Work Zone, standard edition

SAP Build Work Zone, standard edition
* Ao entrar, crie um objeto de cada (Grupo, Role etc)
* Atualize o HTML5 Apps e seu app estará disponível no Content Explorer
* Ao configurar tudo, acesse o Launchpad e seu app vai funcionar com as requisições OData e tudo mais