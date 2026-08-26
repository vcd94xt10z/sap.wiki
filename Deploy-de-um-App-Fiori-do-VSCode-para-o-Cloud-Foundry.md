## Pré requisitos

### 1) Node
A versão do Node.js deve estar 18 ou 20, recebi erros em versões superiores.   
Recomendo baixar o nvm para poder alternar as vesões no Node com facilidade caso necessário
```shell
https://github.com/coreybutler/nvm-windows/releases
```

Depois do nvm instalado, você pode baixar e usar a versão 20
```shell
nvm install 20
nvm use 20
```

### 2) Cloud Foundry CLI  
Baixe
```shell
https://github.com/cloudfoundry/cli/wiki/V8-CLI-Installation-Guide#installers-and-compressed-binaries  
```

Instale
```shell
cf8_installer.exe
```

Confirme
```shell
cf --help
```

### 3) MultiApps Cloud Foundry CLI Plugin

Baixe e instale
```shell
cf install-plugin multiapps -r CF-Community
```

Verifique
```shell
cf plugins
```

### 4) Cloud MTA Build Tool 
```shell
npm install -g mta
npm install -g mbt
```

Verifique
```shell
mta --version
mbt --version
```

### 5) Make
O Cloud MTA Build Tool exige GNU Make 4.2.1 ou posterior no Windows.   

Para instalar a versão atualizada do Make, só consegui usando o Chocolatey, que é um gerenciador de pacotes
```shell
https://chocolatey.org/install
```

Após instalar, execute
```shell
choco install make
```

Verifique
```shell
make --version 
```

## Gerando o arquivo
Ao criar o projeto no VSCode, escolha deploy no Cloud Foundry e informe o nome da destination, não precisa mexer no Add Router Module.

Caso precise refazer a configuração do deploy, basta deletar o arquivo ui5-deploy.yaml e outros arquivos gerados no deploy antigo.

Para executar o assistente de configuração, execute o comando
```shell
npm run deploy-config
```

O arquivo "mta.yaml" deve estar presente na raiz do projeto para seguir os próximos passos.

## Build
Para gerar o build
```shell
mbt build
```

## Deploy
O build vai gerar um arquivo ".mtar", para fazer o deploy, entre no raiz do projeto e execute. Nos meus testes, entrei no diretório "mta_archives" e executei o comando lá dentro, deu erro. Não tenho certeza se isso pode ter causado o problema mas por via das dúvidas, execute o comando somente na raiz do projeto!

```shell
cf deploy .\mta_archives\seu-arquivo.mtar
```

## App desatualizado mesmo após re-deploy
Se você fez uma alteração no App, fez build e deploy, limpou o cache do navegador e mesmo assim seu App no Build WorkZone aparece desatualizado, faça o procedimento.
No seu arquivo manifest.json, suba uma versão do sap.app.applicationVersion.version, exemplo

Mude disso
```json
{
  "_version": "1.60.0",
  "sap.app": {
    "id": "meuapp",
    "type": "application",
    "i18n": "i18n/i18n.properties",
    "applicationVersion": {
      "version": "0.0.1"
    },
    ...
```

Para isso
```json
{
  "_version": "1.60.0",
  "sap.app": {
    "id": "meuapp",
    "type": "application",
    "i18n": "i18n/i18n.properties",
    "applicationVersion": {
      "version": "0.0.2"
    },
    ...
```

Depois entre no Build WorkZone, entre no "Channel Manager", na linha do "HTML5 Apps" clique no botão "Update Content", aquele com o circulo de setas.

<img width="602" height="259" alt="image" src="https://github.com/user-attachments/assets/340c8c29-6592-468c-ad57-81ec195c4d5f" />  

<img width="139" height="151" alt="image" src="https://github.com/user-attachments/assets/31678903-db22-460e-b173-f142bf1d9b9d" />

Após isso, pode entrar no App novamente que estará atualizado!

## Error parsing xs-security.json data: Inconsistent xs-security.json: Invalid xsappname

Quando você executar o deploy, se ocorrer o erro "Error updating application null (Error parsing xs-security.json data: Inconsistent xs-security.json: Invalid xsappname ABC. May only include characters 'a'-'z', 'A'-'Z', '0'-'9', '_', '-', '', and '/'.)", você deve corrigir o parâmetro "xsappname" no arquivo mta.yaml, exemplo:

mta.yaml

Antes
```yaml
xsappname: namespacemeuapp-${org}-${space}
```

Depois (remova os textos que contém os caracteres não permitidos, os textos podem vir de variáveis ou fixos).  
No exemplo, deixei somente o namepace e o nome do app, sem pontos, traços, barras etc.
```yaml
xsappname: namespacemeuapp
```

Após salvar o arquivo, faça o build e o deploy novamente.

## Outros problemas
Caso encontre outros problemas não descritos aqui, tente usar várias IAs (uma de cada vez) para tentar resolver os erros