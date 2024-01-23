## Criar BO
* Entre na transação BOBX
* Clique em Criar Business Object (Papel em branco ou F5)
* Informe o nome, descrição e salve, exemplo ZBO_ORDEM
* Informe no campo Interface Constant o nome de uma interface ZIF_BO_ORDEM
* Salve
* Na árvore, selecione "Node Structure" e "ROOT"
* Informe a descrição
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
* Coloque o nome seu seu BO, insira os dados e salve
* Confira se os dados foram cadastrados na tabela de banco