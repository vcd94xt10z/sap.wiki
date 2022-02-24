Enviar Imagem
1. Entre na transação SMW0
2. Selecione "Bynary data for WebRFC applications" e pressione Enter
3. Na tela de seleção, pressione F8
4. Vá para o Menu "Settings > Define MIME Type"
5. Cadastre o MIME type "image/jpeg" e a extensão "*.jfif". Após alguns testes, outros formatos como JPG e PNG funcionam também
6. Clique em New
7. Informe um nome e uma descrição simples e faça upload a imagem no formato JFIF

Habilitar imagem na SE80
1. Crie um report simples com uma instrução abaixo e execute. Ela vai remover a página HTML da SE80
```abap
DELETE FROM SEWB_SETTINGS WHERE attribute = 'WB_NEWS'.
```
2. Entre na transação SE16
3. Liste o conteúdo da tabela SEWB_SETTINGS
4. Crie um novo registro da seguinte forma:
- Campo ATTRIBUTE "WB_PICTURE"
- Campo VALUE "NOME DA IMAGE CRIADA NA SMW0"
5. Salve
6. Acesse a SE80

Habilitar imagem no SAP Easy Access
1. Acesse a SM30
2. Edite o conteúdo da tabela SSM_CUST
3. Clique em novas entradas
4. Informe o nome START_IMAGE, valor "NOME DA IMAGEM NA SMW0"
5. Salve
6. Acesse a tela inicial e veja o resultado. Caso não tenha efeito imediato, deslogue e logue novamente
