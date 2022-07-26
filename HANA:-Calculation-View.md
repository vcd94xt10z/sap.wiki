View utilizada para modelar tanto dados mestres como dados transacionais, basicamente podendo fazer tudo que uma attribute view e uma analytic view faz.

Prefixo CA_`<nome>`

Para criar, clique com o direito no pacote **New** > **Calculation View**

![image](https://user-images.githubusercontent.com/1169971/180888691-1b114d44-0b4c-442c-8fbd-928221cdf785.png)

Dependendo da configuração inicial da Calculation View, essa view pode funcionar como uma Attribute View ou como uma Analytic View
* Data Category: Cube (Precisa de agregação, como uma Analytic View) e pode habilitar o Star Join
* Data Category: Dimension (Agregações são proibidas, como uma Attribute View)

É possível fazer joins, unions, projections, agregations ou seja, tudo que uma attribute view e uma analytic view fazem.

![image](https://user-images.githubusercontent.com/1169971/180889263-0382c379-1209-4f25-a7f2-36aa5b20415b.png)





