# Parte SAP

Crie uma função de acordo com a sua necessidade e habilite as chamadas remotas

Na SE80, clique com o direito na função -> Criar -> Enterprise Service

![image](https://github.com/vcd94xt10z/sap/assets/1169971/4da3c460-361b-4814-aad8-f5c636d68d6e)

![image](https://github.com/vcd94xt10z/sap/assets/1169971/c1d6fa95-4edd-408e-bfe5-1d3dd4928ed5)

![image](https://github.com/vcd94xt10z/sap/assets/1169971/9f2e8b39-990e-4f83-8f6a-fc93d2324652)

![image](https://github.com/vcd94xt10z/sap/assets/1169971/b7b70511-9094-4235-b482-16c3c0ab577f)

![image](https://github.com/vcd94xt10z/sap/assets/1169971/de009c35-f18a-44a7-8abb-7a97ef678d76)

![image](https://github.com/vcd94xt10z/sap/assets/1169971/0f3b6d7a-ccc3-4f76-ba3c-404d00882304)

Ative o objeto

![image](https://github.com/vcd94xt10z/sap/assets/1169971/8642149e-3fdb-49c5-82a7-a16ea10ed8b7)

Entre na transação SOAMANAGER (será aberto no navegador)

Efetue o login

![image](https://github.com/vcd94xt10z/sap/assets/1169971/68d7b1e6-24d5-40b2-b1ea-75894f0bd157)

![image](https://github.com/vcd94xt10z/sap/assets/1169971/6568923d-5fdf-4fda-a8ac-dd84a134d0c1)

![image](https://github.com/vcd94xt10z/sap/assets/1169971/ebc1e823-03ba-42f5-8d62-69475307ebbb)

Marque o checkbox e salve

![image](https://github.com/vcd94xt10z/sap/assets/1169971/c4f2d3df-5706-4d12-a5ea-9e41f346e39d)

Após salvar, marque a linha e clique em "Exibir detalhes" para ver a URL do serviço

![image](https://github.com/vcd94xt10z/sap/assets/1169971/f0f61dd7-d52d-4bb5-9cfd-c260c1ccd39d)

# Parte CPI

Entre no BTP, na sub conta, confirme que ela esta conectada no cloud conector

![image](https://github.com/vcd94xt10z/sap/assets/1169971/d7e5a494-72e4-4b62-9315-ebb9ddd99523)

Informe os dados:
* URL do serviço trocando o hostname/ip pelo hostname/ip virtual do cloud connector
* ProxyType: On Premise
* Location ID: Campo informado no cloud connector

![image](https://github.com/vcd94xt10z/sap/assets/1169971/f8091b08-44e2-4036-8bab-a0a4d067af73)

Informe aqui o tipo de autenticação e usuário (que deve ser cadastrado no "Manage Security Material")

Pronto! Basta salvar e publicar que quando o CPI precisar se conectar no ambiente SAP, vai fazer isso usando o cloud connector.


![image](https://github.com/vcd94xt10z/sap/assets/1169971/ad7090f2-0e59-48cf-a565-036fe346c809)


 