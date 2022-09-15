Se você criou uma view e não consegue ver os dados por falta de permissão, siga os passos.

# Procedimento via comando SQL

O comando abaixo libera SELECT em todos os objetos para o usuário _SYS_REPO

```sql
GRANT SELECT ON SCHEMA "MEU_SCHEMA" TO _SYS_REPO WITH GRANT OPTION;
```

# Procedimento via editor visual

- Com o usuário administrador, edite as permissões do usuário _SYS_REPO
- Na ABA "Object Privileges", adicione as tabelas que a view utiliza
- Em cada tabela adicionada, marque a opção "SELECT" e a opção "Grantable to Others" para "Yes"
- Salve
- Tente executar o SELECT novamente

![image](https://user-images.githubusercontent.com/1169971/178750721-8e3bba28-bea0-49dd-8cec-cf4e53c828ee.png)

Outro ponto que pode ser verificado é o campo "Apply Privileges", deixe ele em branco e tente novamente

![image](https://user-images.githubusercontent.com/1169971/179431612-6f32d7fe-7530-4fca-a0c3-cf38dd14315f.png)

