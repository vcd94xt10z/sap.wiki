Amostra de dados que vamos utilizar para pesquisar

![image](https://user-images.githubusercontent.com/1169971/180328080-14498743-ca79-40fa-bf92-cb5454c0c7b2.png)



Crie o índice fulltext

```sql
CREATE FULLTEXT INDEX zmaraname ON zmara (MAKTX);
```

Faça o SELECT pesquisando errado de propósito

```sql
select  *
 from "SYSTEM"."ZMARA"
 WHERE CONTAINS( MAKTX, 'tECRADO', FUZZY(0.8) )
```

O sistema retorna o teclado mesmo escrito de forma incorreta

![image](https://user-images.githubusercontent.com/1169971/180328206-7eb2bfa0-86b5-4ff1-8731-46190f88abe8.png)

Use várias colunas ao mesmo tempo

```sql
select  *
 from "SYSTEM"."ZMARA"
 WHERE CONTAINS( (MAKTX,DESCRIPTION), 'tECRADO', FUZZY(0.8) )
```

Use todas as colunas que suportam a busca

```sql
select  *
 from "SYSTEM"."ZMARA"
 WHERE CONTAINS( *, 'tECRADO', FUZZY(0.8) )
```

Use a função score para ordenar pela pontuação

```sql
select  *
 from "SYSTEM"."ZMARA"
 WHERE CONTAINS( MAKTX, 'tECRADO', FUZZY(0.8) )
ORDER BY score() DESC;
```

Exemplo com as funções score, highlighted e snippets

```sql
select  matnr AS material, maktx AS titulo, score() AS pontuacao, highlighted(maktx) AS destaque1, snippets(maktx) AS destaque2
 from "SYSTEM"."ZMARA"
 where CONTAINS( MAKTX, 'tECRADO', FUZZY(0.8) )
```

![image](https://user-images.githubusercontent.com/1169971/180443252-786c1330-6797-438b-914f-41b7b07dc6cb.png)
