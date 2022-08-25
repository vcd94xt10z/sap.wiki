Clique com o direito do mouse no projeto **app1** e crie um novo módulo **Node.js**

![image](https://user-images.githubusercontent.com/1169971/186565139-6db3a82b-6363-4e16-9cac-dd9332190895.png)

Caracteristicas:
* nome **xsjs**
* Enable XSJS support
* Finish

Crie um arquivo dentro da pasta lib com o nome **srv.xsodata**

![image](https://user-images.githubusercontent.com/1169971/186565524-1e064619-20c1-4ce1-85d2-54f9734a72de.png)

Conteúdo do arquivo (Ignore o erro da IDE, a sintaxe esta correta)

```sql
service {
"CUSTOMER" as "Customer1";
}
```

Rode a aplicação como Node.js

![image](https://user-images.githubusercontent.com/1169971/186566029-86e1b7c9-6a45-4c64-b8db-5023e5766eaa.png)

Ao acessar a URL, um Hello World será exibido

![image](https://user-images.githubusercontent.com/1169971/186566438-6fe2ebe1-f036-4b88-a9d2-fececaec3ed3.png)

Ao tentar acessar o serviço oData, uma mensagem de erro será exibida conforme figura abaixo

![image](https://user-images.githubusercontent.com/1169971/186566579-59b0331d-6b75-4565-821d-eee70f6ae8c4.png)

Esse erro ocorre pois não foi configurado o arquivo **mta.yaml**

![image](https://user-images.githubusercontent.com/1169971/186567020-cfd03f68-eb3d-491b-a7f0-6f77e6522233.png)

Na sessão "Requires", adicione a opção que tem o "HDI Container" e salve o arquivo

![image](https://user-images.githubusercontent.com/1169971/186567204-03f166e7-e563-43ba-870e-f7057d16975d.png)

Após fazer isso, roda a aplicação novamente. Dessa vez o resultado será

![image](https://user-images.githubusercontent.com/1169971/186567329-734bcb6f-8f0a-4ed6-a9e7-d5c824001964.png)

Basta mudar o sufixo para indicar o formato json, que é o único suportado

![image](https://user-images.githubusercontent.com/1169971/186567466-dd76e814-c019-4193-afe7-c4f34f435f5e.png)

Para ver os dados, use o exemplo 

![image](https://user-images.githubusercontent.com/1169971/186567669-a9fe7bcb-50e0-4c85-ac6a-0f78912a4958.png)



