## Criar Objeto de Autorização

Para criar, entre na transação SU21

Clique no setinha ao lado papel em branco e clique em Objeto de Autorização

![image](https://user-images.githubusercontent.com/1169971/182633902-d2274935-c36c-4177-bc4d-33c1404f99f4.png)

Preenche as informações e clique em Salvar

![image](https://user-images.githubusercontent.com/1169971/182638390-4fe77090-4e75-4fe1-85a5-fabaca921d3a.png)

A mensagem de resultado será exibida, como inserir o campo Atividade, devemos definir as atividades permitidas

![image](https://user-images.githubusercontent.com/1169971/182638616-fe69e6fa-3012-4305-8735-0c0c7e408653.png)

Após salvar, o botão será habilitado

![image](https://user-images.githubusercontent.com/1169971/182638899-726c478c-328d-47a9-a314-6032178f03cc.png)

Será escolhido apenas a atividade Exportar. Após escolher as atividades, salve

![image](https://user-images.githubusercontent.com/1169971/182639051-b2b371f3-527f-4f6a-9e42-d0e4eae1797e.png)


## Incluir objeto de autorização a uma transação

Entre na transação SU24

![image](https://user-images.githubusercontent.com/1169971/182635627-3ef34a33-26b3-44ff-b622-f5c8597dbeb4.png)

Clique em modificar

![image](https://user-images.githubusercontent.com/1169971/182635835-3e89a049-96a6-4aa9-a6da-c080cf08cb22.png)

Clique em Objeto > Objeto > Incluir Objeto

![image](https://user-images.githubusercontent.com/1169971/182635949-4b769eac-482e-4179-bfe9-4d6062e4a1d4.png)

Informe o objeto

Na parte inferior, clique em Modificar

![image](https://user-images.githubusercontent.com/1169971/182639519-764740fd-96c5-46ef-ba4c-094cddb2cb1d.png)

Marque as atividades e salve

![image](https://user-images.githubusercontent.com/1169971/182639632-29dd3754-4569-4600-9315-16506777cbe4.png)

## Liberar objeto ao usuário

Entre na transação SU01 do usuário que deseja liberar

![image](https://user-images.githubusercontent.com/1169971/182642808-47944a71-72ff-4321-9062-926e5f90fb8b.png)

Na aba "Fnçs" ou "Funções", copie uma função que deseja atribuir o objeto

![image](https://user-images.githubusercontent.com/1169971/182642916-a194e9fd-334e-45c1-a98f-74d22633b35a.png)

Entre na transação PFCG e modifique a função

![image](https://user-images.githubusercontent.com/1169971/182642662-bdd41439-ed20-4862-b24a-f012a2b6d07d.png)

Na aba Autorizações, clique em Modificar dados de autorização

![image](https://user-images.githubusercontent.com/1169971/182643433-278234ed-d50b-40a7-a28b-d459c65af1f9.png)

![image](https://user-images.githubusercontent.com/1169971/182643540-f35d43a8-c0f1-42a6-839e-8f4f8a7e4b3c.png)

Siga os passos

![image](https://user-images.githubusercontent.com/1169971/182643707-1bcd4475-e45b-4a34-96b0-3d1a772c0277.png)

Escolha as atividades permitidas, salve e gere

![image](https://user-images.githubusercontent.com/1169971/182644185-11e85880-af3c-4a73-91e4-bf19c5275cc6.png)

## Como inserir o objeto no código ABAP para validar

```abap
AUTHORITY-CHECK OBJECT 'ZTESTE04'
  ID 'ACTVT' FIELD '61'. " atividade
IF sy-subrc <> 0.
  WRITE |Sem autorização ({ sy-subrc })|.
ENDIF.
```

## Códigos de retorno possíveis

* 0 Authorization successful or no check was carried out. An authorization for the
* authorization object was found in the user master record. Its value sets include the specified values.
* 4 Authorization check not successful. One or more authorizations were found for the authorization
* object in the user master record and they include the value sets, but not the values specified, or
* incorrect authorization fields or too many fields were specified.
* 12 No authorization was found for the authorization object in the user master record.
* 24 This return code is no longer set.
* 40 An invalid user ID was specified in user.