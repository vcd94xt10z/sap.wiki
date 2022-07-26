View utilizada para modelar dados transacionais (pedidos, notas fiscais etc), sempre com ao menos uma figura chave (key figure).

Um key figure é simplesmente um campo que pode ser mensurado, calculado, ou seja, números!

Existem dois tipos de campos em uma Analytic View: atributos e campos mensuráveis.

Se uma analytic view é usada em uma instrução SQL, é obrigatório o uso de uma função de agregação.

Características
* É uma information view
* Tem que ter ao menos 1 campo do tipo atributo e 1 campo do tipo mensurável

Padrão de nomenclatura, prefixo AN_'<nome>'.

Para criar, clique com o direito no pacote **New** > **Analytic View**

![image](https://user-images.githubusercontent.com/1169971/180873286-ccdd18b8-9dea-45c2-a3a9-1c584c48be34.png)

No nó **Data Foundation** você deve inserir as tabelas envolvidas e configurar os joins

![image](https://user-images.githubusercontent.com/1169971/180873378-a456c4e8-0e88-4a9a-853d-7e4b8ec0af81.png)

No nó **Star join** é exibido todos os campos que você habilitou nas tabelas, você também pode adicionar attribuite views e fazer joins

![image](https://user-images.githubusercontent.com/1169971/180874123-ec9f2461-2c2d-4524-bdb0-3e92439a7c46.png)

No nó **Semantics** você define o tipo do campo (se é um atributo ou mensurável), os campos chave e a agregação dos campos mensuráveis

![image](https://user-images.githubusercontent.com/1169971/180873884-6d40c68a-1b15-4b89-8a2e-5475bcad4f2c.png)

Para visualizar os dados por meio de um SELECT, é obrigatório especificar ao menos 1 campo mensurável com a função de agregação e um group by

![image](https://user-images.githubusercontent.com/1169971/180874170-e6a47c47-3702-4ba8-8c36-33fbd1c461a2.png)



