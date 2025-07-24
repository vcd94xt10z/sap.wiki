Coloque o código na seta do router, exemplo

![image](https://github.com/user-attachments/assets/da204f9b-ea96-4996-bbcb-bbdbc1a3fbca)


```groovy
${header.CamelHttpResponseCode} = '200'
```

![image](https://github.com/user-attachments/assets/ec33c3ff-e4df-46e7-b9fc-ae021ee3d391)

Se for num Groovy, você pode  
```groovy
if(message.getHeader("CamelHttpResponseCode") == "200"){
// deu certo
}
```