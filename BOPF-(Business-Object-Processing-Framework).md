Sigla para Business Object Processing Framework, algo como "estrutura para processamento de objeto de negócio" ­- é um framework ABAP orientado a objetos que permite abstrair e manipular entidades que representam regras de negócio, por exemplo, um BOPF pode ser modelado para representar Ordens de Frete, Ordens de Venda, Pedidos de Compra etc.  

Cada BO pode ter um ou mais nós, o nó principal é chamado de ROOT. Os dados dentro do nó são chamados de instâncias, que seriam equivalente a registros de uma tabela de banco de dados.

![image](https://github.com/vcd94xt10z/sap/assets/1169971/d4a4d224-8134-45dc-bb2f-16f1150a5612)

# Transações principais
BOBX - Design BO  
BOBT - Testar BO  

# Tipos de entidades
* Action: Definem uma ação ou comportamento que o BO pode fazer, pode ser chamada de maneira direta
* Determination: Parecido com uma ação, porém é executadas por meio de eventos e não diretamente
* Validation: Utilizada para fazer checagens, podendo cancelar a execução de alguma alteração
* Query: Criação de consultas nas instâncias, permitindo fazer filtros
* Association: Cria uma relação entre dois nós, seja do mesmo BO ou de outro, permitindo também navegação entre objetos

# Tutoriais
https://www.youtube.com/watch?v=nLEMAGLYtCw&list=PLkAGR2L-Uc1bm9LnJp3x_im4qiqDKnNa0&index=4
https://gocoding.org/pt/estrutura-de-processamento-de-objetos-de-neg%C3%B3cios-sap-bopf/  
https://community.sap.com/topics/abap/bopf  
https://www.youtube.com/watch?v=Ji3iooGW7ZQ&ab_channel=PankajKumar-SAPTechTrainer  
https://abap-blog.ru/wp-content/uploads/2020/04/07-BOPF-Validations.pdf  