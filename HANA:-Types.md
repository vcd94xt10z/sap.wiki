## Criar um tipo

Um tipo pode ser usado em parâmetros de procedures. Em algumas IDEs, se o tipo não for reconhecido, ele pode ser representado como uma tabela.

```sql
create type zt_zmara as table (
    "MATNR" VARCHAR(18), 
    "MAKTX" VARCHAR(255)
);
```

