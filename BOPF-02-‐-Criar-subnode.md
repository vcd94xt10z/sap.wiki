# Criar
* Entre na transação BOBX
* Procure na árvore seu objeto
* Abra Node Structure > ROOT, clique com o direito do mouse > Create SubNode > Standard Node
* Node Name ITEM, description Item
* Node Type: Standard Node
* No campo "Data Structure" informe o nome da estrutura do DDIC que contém os campos do objeto, exemplo ZBO_SOITEM_S
* No campo "Combined Structure" informe o nome da estrutura (será gerada automaticamente depois), exemplo ZBO_SOITEM_CS
* No campo "Combined Table Type" informe o nome do tipo de tabela (será gerada automaticamente depois), exemplo ZBO_SOITEM_CTT
* No campo "Database Table" informe o nome da tabela no banco (será gerada automaticamente depois), exemplo ZBO_SOITEM
* Salve

Item  
![image](https://github.com/vcd94xt10z/sap/assets/1169971/2f0afd43-b61d-4ceb-8349-58cc51d1dd63)

Estrutura  
![image](https://github.com/vcd94xt10z/sap/assets/1169971/b7ae1b07-70bb-483d-9b5c-8901f0050050)

* Vá no menu "Extras" > "Generate Dictionary Elements"
* Vá no menu "Extras" > "Generate Constant Interface"
* Vá no menu "Business Object" > "Check" > "Check & Correct"
* Vá no menu "Business Object" > "Check & Generate"

# Teste
* Teste na transação BOBT
* Coloque o nome seu seu BO, insira os dados da ordem e na barra do ALV, tem um botão para acessar o subnode
* Cadastre os campos no subnó ITEM, cadastre duas linhas
* Salve
* Confira se os dados foram cadastrados na tabela de banco

1 Novo cabeçalho  
2 Listar sub nodes  
3 Selecionar node  

![image](https://github.com/vcd94xt10z/sap/assets/1169971/1cc4af18-9335-446c-bf52-7e79f375cba2)   


Cadastre os itens   
![image](https://github.com/vcd94xt10z/sap/assets/1169971/70c6d2fe-c7a9-4c65-b70d-a8d608144a6d)

