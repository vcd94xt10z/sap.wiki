O SAP possibilita que o usuário crie relatórios sem a necessidade de um ABAP, para criar uma transação que chame uma SAP Query usando InfoSet,
siga os passos.

1) Localize seu grupo de usuários e seu infoset, essa informação pode ser obtida na transação SQ02.
2) Teste e certifique-se que seu infoset esta funcionando
3) Crie uma transação de parâmetros na transação SE93

![image](https://user-images.githubusercontent.com/1169971/208743453-7aac85fc-1c89-4257-924a-bb92429998b3.png)

![image](https://user-images.githubusercontent.com/1169971/208743793-f3a87542-0821-4f10-b5a3-056aead5fed4.png)

![image](https://user-images.githubusercontent.com/1169971/208743816-4dbc7315-0f1d-40bc-bf5c-098766c2716d.png)

![image](https://user-images.githubusercontent.com/1169971/208743849-723c795a-0ba1-44ab-920e-6378a49760d6.png)

```
D_SREPOVARI-REPORTTYPE	AQ
D_SREPOVARI-REPORT	ZMM         G
D_SREPOVARI-EXTDREPORT	ZMM_MEU_INFOSET
```

Ao salvar a transação, atribua uma request. Lembrando que o InfoSet também deve ir para a request.

Esse procedimento garante que a sua transação vai funcionar em qualquer ambiente que for transportada, pois o programa será gerado no ambiente.

Alguns clientes colocam na transação o report gerado "AQZZZMM=========ZMM_MEU_INFOSET" mas isso é errado pois cada ambiente pode gerar o report com nome diferente. 

## Exemplo

Função para separar as informações: RSAQ_DECODE_REPORT_NAME

<img width="1007" height="680" alt="image" src="https://github.com/user-attachments/assets/4697e1bd-8f1d-4a83-ba0d-6782c8687143" />
