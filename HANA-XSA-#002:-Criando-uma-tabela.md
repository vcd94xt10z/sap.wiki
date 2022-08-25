## Criando uma tabela

Crie um arquivo dentro da pasta

```
/Workspace/app1/db/src/
```

Nome do arquivo: customer.hdbtable
```sql
COLUMN TABLE customer (
	ID integer,
	NAME nvarchar(180),
	PRIMARY KEY ("ID")
)
```

Após salvar, clique com o direito na pasta 
```
/Workspace/app1/db/
```

E selecione "Build" > "Build"

![image](https://user-images.githubusercontent.com/1169971/186559934-781cb172-6309-47dd-9c7d-86e0564545eb.png)


A IDE vai executar alguns scripts, aguarde.

Após receber a mensagem que a build foi concluída, 

![image](https://user-images.githubusercontent.com/1169971/186560022-477dabe6-b77f-47e0-b50a-e5724d33c392.png)

Clique no segundo ícone para abrir o "Database Explorer"

![image](https://user-images.githubusercontent.com/1169971/186560124-cac0a8eb-f378-4182-a8cd-206f295a8d90.png)

Ou clique com o direito no diretório "db" e selecione "Open HDI Container"

![image](https://user-images.githubusercontent.com/1169971/186560240-7c6b081b-8f7c-4acb-bab2-e48090842243.png)

Um schema será criado com o nome do usuário, o nome do projeto e alguns caracteres aleatórios

![image](https://user-images.githubusercontent.com/1169971/186560450-79a0d2cf-b672-441d-9afb-237d1833944d.png)

Selecione "Tables" e serão carregadas as tabelas na parte de baixo, clique na tabela para visualizar os detalhes

![image](https://user-images.githubusercontent.com/1169971/186560626-1c55f1cd-ebea-40de-9086-0b2c202fc537.png)

É possível visualizar o conteúdo da tabela

![image](https://user-images.githubusercontent.com/1169971/186560778-efb7cbd2-3694-42f6-8031-e7ce88f8f9e5.png)

No momento a tabela não tem dados

![image](https://user-images.githubusercontent.com/1169971/186560849-f0404d9e-d828-4c1c-adea-5846c5ebe6d9.png)

Clique com o direito na tabela e veja as opções

![image](https://user-images.githubusercontent.com/1169971/186561098-655a2e3e-f6e9-434e-a817-10cec296495e.png)

Vamos inserir dois clientes, selecionando para gerar INSERTs

```sql
INSERT INTO "APP1_APP1_DB_HDI_CONTAINER_1"."CUSTOMER" VALUES(1,'Fulano');
INSERT INTO "APP1_APP1_DB_HDI_CONTAINER_1"."CUSTOMER" VALUES(2,'Ciclano');
```

Visualize os dados após inserir

![image](https://user-images.githubusercontent.com/1169971/186561427-4b230b84-97c2-4d2a-952e-4ef7eaccb4e3.png)

Resumindo, sempre que precisar criar objetos no banco, é possível fazendo um arquivo para cada (tabela, view, procedure, etc) e após executar o build novamente, os objetos serão criados ou atualizados no container HDI.

O Database Explorer você pode executar qualquer comando SQL, visualizar dados, importar/exportar dados etc, é uma ferramenta de administração muito útil.