
## O que é uma Attribute View?

Attribute Views ou Views de Atributos são views onde você pode:
* Fazer joins em outras tabelas
* Definir quais campos irão aparecer na saída
* Definir a chave da view
* Definir Hierarquias

Outras características
* É uma Information View
* São dimensões reusáveis
* São executadas no motor join
* Só podem conter campos do tipo atributo, campos mensuráveis são proibidos
* Você pode incluir campos numéricos ou decimais para funcionarem como atributos por exemplo mas agregações são proibidas, você não
pode por exemplo, tentar usar a função SUM, MAX etc nesses campos

Seu objetivo é exibir dados mestres de uma ou mais tabelas.

Elas são artefatos reusáveis e podem ser usadas em outras views como Analytic View.

Prefixo padrão AT_`<nome da view>`

Para criar, clique com o direito no pacote e selecione **New** > **Attribute View**

![image](https://user-images.githubusercontent.com/1169971/180839476-f5ef6d59-b835-4245-b5aa-d48c7f49649e.png)

Preencha os campos e salve

![image](https://user-images.githubusercontent.com/1169971/180851976-19e55df3-4787-4ee4-bdb6-de64ff992928.png)

Na parte de Data Foundation, você pode adicionar as tabelas com Drag and Drop, fazer joins, definir a cardinalidade dos relacionamentos e
definir quais campos irão aparecer na saída da view

![image](https://user-images.githubusercontent.com/1169971/180853137-3ebf7dde-5e09-4a27-a690-bde76542af9b.png)

Na parte de Semantics, você pode definir quais colunas são chave

![image](https://user-images.githubusercontent.com/1169971/180853219-79fac884-51e0-49cb-b4b2-a9393b46e40f.png)

Ao salvar e ativar, consulte os dados da view, clicando com o direito do mouse e selecionando **Data Preview**

![image](https://user-images.githubusercontent.com/1169971/180853351-6a973588-cc8d-42b2-8465-2a8f9cecd637.png)




