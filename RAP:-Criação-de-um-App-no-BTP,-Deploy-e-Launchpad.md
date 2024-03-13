* Entre no BAS
* Logue no Cloud Foundry (A senha do SAP Universal ID e do CloudFoundry podem ser diferentes, caso esteja dando erro ao logar, redefina a senha. Os passo a passo pode ser visto nos links abaixo

https://community.sap.com/t5/customer-relationship-management-blogs-by-sap/how-to-reset-your-s-user-password/ba-p/13465003
https://accounts.sap.com/ui/createForgottenPasswordMail?spId=55365985e4b07dc3abdfc16c&targetUrl=&sourceUrl=

* Crie um App na opção "Project from template"
* List Report Page
* Data Source: Connect to a System
* System: ABAP
* Escolha sua entidade e configurações e finalize
* Faça Deploy

SAP Build Work Zone, standard edition
* Ao entrar, crie um objeto de cada (Grupo, Role etc)
* No App

![image](https://github.com/vcd94xt10z/sap/assets/1169971/f6b3ee78-d4e9-44ad-a5ae-94baa18f9198)

![image](https://github.com/vcd94xt10z/sap/assets/1169971/8d6b3a4a-f44e-427a-8c40-5919f4af60ec)

* Ao acessar seu App pelo Launchpad, o erro pode ocorrer "403 Forbidden - The request has been blocked by UCON."
* Algumas páginas de internet dizem que isso é um bug da conta trial e que algumas horas depois, o app ficou acessível sem nenhuma ação, portanto, aguarde e tente acessar mais tarde.