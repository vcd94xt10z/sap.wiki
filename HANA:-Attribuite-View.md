
## O que é uma Attribute View?

Attribute Views ou Views de Atributos são views onde você pode:
* Fazer joins em outras tabelas
* Definir quais campos irão aparecer na saída
* Definir a chave da view
* Definir Hierarquias
* São dimensões reusáveis
* São executadas no motor join

Seu objetivo é exibir dados mestres de uma ou mais tabelas.

Elas são artefatos reusáveis e podem ser usadas em outras view como Analytic View.

Prefixo padrão AT_`<nome da view>`

Para criar, clique com o direito no pacote e selecione **New** > **Attribute View**

![image](https://user-images.githubusercontent.com/1169971/180839476-f5ef6d59-b835-4245-b5aa-d48c7f49649e.png)

Preencha os campos e salve

![image](https://user-images.githubusercontent.com/1169971/180841656-b0389b09-b79f-4ab0-9d29-6428cdc89b83.png)

Na parte de Data Foundation, você pode adicionar as tabelas com Drag and Drop, fazer joins, definir a cardinalidade dos relacionamentos e
definir quais campos irão aparecer na saída da view

![image](https://user-images.githubusercontent.com/1169971/180841984-90086ff6-316c-4045-9eaa-28b0fb9fe15e.png)

Na parte de Semantics, você pode definir quais colunas são chave

![image](https://user-images.githubusercontent.com/1169971/180842150-f73ae0e9-260d-4962-97a1-fa85efe02922.png)

Ao salvar e ativar, consulte os dados da view, clicando com o direito do mouse e selecionando **Data Preview**

![image](https://user-images.githubusercontent.com/1169971/180842562-48a90cd0-6bc3-43f5-8076-774e332d01a2.png)

![image](https://user-images.githubusercontent.com/1169971/180842455-9d800c13-47cc-45fe-a530-228a2f371719.png)



