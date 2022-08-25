## Criando o projeto

**ATENÇÃO** Utilize o usuário XSA_ADMIN ou um usuário com as permissões para desenvolver as aplicações! Caso o usuário não tenha as permissões adequadas, algumas opções podem não aparecer ou não funcionar.

Abra a Web IDE do SAP HANA XSA

![image](https://user-images.githubusercontent.com/1169971/186558217-85740645-3eb2-48e4-b457-ceaf2f6fa1c7.png)

Crie um projeto dentro do seu workspace com as seguintes caracteristicas:
* Template "SAP Cloud Platform Business Application"
* Nome "app1"
* Space "development"
* Service: Node.js
* Finish

Após a criação, seu projeto terá a seguinte estrutura

![image](https://user-images.githubusercontent.com/1169971/186558635-a679e3d1-329e-463d-9edc-a150b05cc183.png)

No primeiro nível, cada pasta basicamente é um micro serviço ou módulo responsável por uma tarefa especifica. Esses módulos compartilham o mesmo projeto e são chamados de MTA (Multi Target Application). Os módulos principais são:
* db: Responsável por criar os objetos no banco de dados dentro do HDI (Container) onde é "virtualizado" um schema isolado dentro do HANA especifico para a aplicação
* srv: No momento da criação, foi solicitada qual linguagem backend seria usada para os serviços, foi escolhido Node.js. Nessa pasta poderão ser criados serviços oData para serem consumidos.

Foram criados dois módulos mas podem ser criados quantos módulos foram necessário de qualquer tipo, bastando clicar com o direito do mouse e selecionar "New" e o módulo desejado.


