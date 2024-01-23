* Entre na transação BOBX
* Procure na árvore seu objeto
* Abra Node Structure > ROOT, clique com o direito do mouse > Create SubNode > Standard Node
* Node Name ITEM, description Item
* Node Type: Standard Node
* No campo "Data Structure" informe o nome da estrutura do DDIC que contém os campos do objeto
* No campo "Combined Structure" informe o nome da estrutura (será gerada automaticamente depois)
* No campo "Combined Table Type" informe o nome do tipo de tabela (será gerada automaticamente depois)
* No campo "Database Table" informe o nome da tabela no banco (será gerada automaticamente depois)
* Salve
* Vá no menu "Extras" > "Generate Dictionary Elements"
* Vá no menu "Extras" > "Generate Constant Interface"
* Vá no menu "Business Object" > "Check" > "Check & Correct"
* Vá no menu "Business Object" > "Check & Generate"
* Teste na transação BOBT
* Coloque o nome seu seu BO, insira os dados da ordem e na barra do ALV, tem um botão para acessar o subnode
* Cadastre os campos no subnó ITEM, cadastre duas linhas
* Salve
* Confira se os dados foram cadastrados na tabela de banco