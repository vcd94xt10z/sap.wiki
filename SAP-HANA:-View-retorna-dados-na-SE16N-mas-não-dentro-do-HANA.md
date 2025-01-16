Se você esta executando uma consulta na SE16N que retorna dados mas no HANA o seguinte comportamento ocorre:
* A consulta não retorna linhas
* A consulta retorna linhas mas com os valores nulos

Em resumo, algumas views não retornam dados corretamente dentro do HANA. Para ter certeza, faça a mesma consulta na SE16N e dentro do banco HANA, se der alguma diferença, verifique se a view tem alguma CDS View por trâs, talvez você tenha que trocar as views usadas por outras views/tabelas para que funcione.

Exemplo:  
![image](https://github.com/user-attachments/assets/91783b19-0728-4d83-b87b-02c9f9711ca6)

![image](https://github.com/user-attachments/assets/57792616-e394-40fe-8a61-ba8cefbe2ccf)

Isso acontece pois você deve setar uma variável antes de executar a consulta no HANA, dessa forma:

Considerando que seu mandante é 100, o seguinte comando deve ser executado antes do seu SELECT  
```sql
SET 'CDS_CLIENT' = '100';
SELECT * FROM SAPPRD.MBVMBEW LIMIT 10;
```

Resultado  
![image](https://github.com/user-attachments/assets/d0153aff-22b1-4dfb-9c2b-b9d1d4d46289)

Mais informações, consulte a nota https://me.sap.com/notes/0002558231

![image](https://github.com/user-attachments/assets/ad096581-bc79-491e-aa36-39111780f45f)

Outras nota sobre o tema https://me.sap.com/notes/0003550636

![image](https://github.com/user-attachments/assets/52756b02-a351-4db4-a5c1-7b9e735e071f)
