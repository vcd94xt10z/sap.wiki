Se você precisa pegar o valor de uma determinada coluna da linha anterior, seja esse exemplo abaixo

![image](https://user-images.githubusercontent.com/1169971/194948214-321bd8e8-f61f-4ce0-9d49-49a5b5b8fb4c.png)

A função LAG faz exatamente isso, bastando você informar qual campo você quer agrupar esse valor, para ele ser resetado. 
Nesse exemplo, o campo da linha anterior é o "VALOR_TOT", agrupado pelo campo "VBELN". Quando o campo não tem linha anterior,
seu valor é null.

```sql
select vbeln, posnr, matnr, valor_tot, 
(LAG(valor_tot) OVER (PARTITION BY "VBELN" ORDER BY "POSNR")) AS saldo
from "SYSTEM"."ITEM"
order by VBELN, POSNR ASC
```

A função IFNULL pode ser util caso deseje exibir zero ao invés de null

![image](https://user-images.githubusercontent.com/1169971/194948588-dc6d7a83-c5ad-426b-b440-c48afad7f1d6.png)

