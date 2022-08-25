Modifique o controller conforme figura

![image](https://user-images.githubusercontent.com/1169971/186569180-4e199ce6-fa3a-4b34-b1d9-35ff978849a3.png)

O serviço oData esta no módulo **xsjs** e a aplicação esta rodando no módulo **web**. Como eles estão rodando em portas diferentes, se fosse colocada a URL completa do serviço oData, um erro de **CORS** iria ocorrer. Como não encontrei o procedimento para liberação do CORS, vamos usar outro método que é um proxy.

No arquivo xs-app.json

![image](https://user-images.githubusercontent.com/1169971/186569591-7ec9a6ab-f7fc-4d30-8585-997f4b70b5c7.png)

Crie uma rota para que ao encontrar na URL o conteúdo ".xsodata" ele encaminhe a requisição para o outro módulo, no caso xsjs_api. O sufixo "_api" é necessário.

![image](https://user-images.githubusercontent.com/1169971/186569733-00cd0526-820a-4b7d-99db-e7a438ee03c3.png)

Modifique o arquivo mta.yaml

![image](https://user-images.githubusercontent.com/1169971/186570354-5a6d64dd-3bc8-4a88-b66f-de746ff74682.png)

Rode novamente o módulo e veja o resultado

![image](https://user-images.githubusercontent.com/1169971/186570634-085c35b0-a057-4dc6-86aa-2d9326cb4ead.png)

