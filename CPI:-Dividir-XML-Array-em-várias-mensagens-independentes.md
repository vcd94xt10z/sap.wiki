Você tem o seguinte cenário, o XML com dois ou mais registros para processar, conforme exemplo

```xml
<?xml version='1.0' encoding='UTF-8'?>
<root>
	<dados>
		<ProdutoCod_erp>100</ProdutoCod_erp>
		<SafraCod_erp>123</SafraCod_erp>
	</dados>
	<dados>
		<ProdutoCod_erp>200</ProdutoCod_erp>
		<SafraCod_erp>456</SafraCod_erp>
	</dados>
</root>
```

O tag "dados" repete duas ou mais vezes, você quer fazer uma requisição para cada tag "dados"

Insira um General Spliter e coloque o tag que repete conforme imagem   
<img width="745" height="513" alt="image" src="https://github.com/user-attachments/assets/ebc1b83e-6706-4a99-96c6-f07c17420956" />

A partir desse ponto, para cada tag "dados", uma cópia da mensagem segue um fluxo independente, exemplo

<img width="623" height="290" alt="image" src="https://github.com/user-attachments/assets/c68f3050-c978-4096-9547-bc06957ac4b4" />  

Nesse exemplo, duas requisições foram feitas em um site que permite o teste de APIs  
<img width="578" height="489" alt="image" src="https://github.com/user-attachments/assets/a2cf8d98-2de3-4269-98d0-c760385b9abb" />

