Tabela item

![image](https://user-images.githubusercontent.com/1169971/194946846-b1075333-1c03-4e98-9764-e9350abe9cf0.png)

Utilizando SUM(valor_tot) OVER (PARTITION BY "VBELN" ORDER BY "POSNR") é possível acumular o valor do campo VALOT_TOT 
agrupando pelo campo VBELN e ordenando pelo campo POSNR, veja o resultado abaixo na ordem (VBELN) 3 e 6.

![image](https://user-images.githubusercontent.com/1169971/194946934-0ab10496-5049-4c3a-a03d-462c274e5bd7.png)


Código
```sql
select vbeln, posnr, matnr, valor_tot, 
(SUM(valor_tot) OVER (PARTITION BY "VBELN" ORDER BY "POSNR")) AS saldo
from "SYSTEM"."ITEM"
order by VBELN, POSNR ASC
```