* Entre na transação **BOBX**
* Clique em Criar Business Object (Papel em branco ou F5)
* Informe o nome, descrição e salve, exemplo **ZBO_SO**
* Informe no campo Interface Constant o nome de uma interface **ZIF_ZBO_SO_C**
* Salve
* Na árvore, selecione "Node Structure" e "ROOT"
* Informe a descrição
* No campo "Data Structure" informe o nome da estrutura do DDIC que contém os campos do objeto, exemplo: ZBO_SOHEADER_S
* No campo "Combined Structure" informe o nome da estrutura (será gerada automaticamente depois), exemplo: ZBO_SOHEADER_CS
* No campo "Combined Table Type" informe o nome do tipo de tabela (será gerada automaticamente depois), exemplo: ZBO_SOHEADER_CTT
* No campo "Database Table" informe o nome da tabela no banco (será gerada automaticamente depois), exemplo: ZBO_SOHEADER
* Salve

Business Object  
![image](https://github.com/vcd94xt10z/sap/assets/1169971/d10a42e6-233a-4e59-bd8b-6fa7bd84efae)  

Estrutura ZBO_SOHEADER_S   
![image](https://github.com/vcd94xt10z/sap/assets/1169971/d068e6cf-c252-4c1e-a40a-0a822e1d8f3e)  

* Vá no menu "Extras" > "Generate Dictionary Elements"
* Vá no menu "Extras" > "Generate Constant Interface"
* Vá no menu "Business Object" > "Check" > "Check & Correct"
* Vá no menu "Business Object" > "Check & Generate"
* Teste na transação BOBT
* Coloque o nome seu seu BO, insira os dados e salve
* Confira se os dados foram cadastrados na tabela de banco