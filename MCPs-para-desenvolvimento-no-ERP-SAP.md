Para se comunicar com o ERP SAP, seja ECC ou S4 usando ADT, use o projeto
https://github.com/DassianInc/dassian-adt

```bash
git clone https://github.com/DassianInc/dassian-adt.git
cd dassian-adt
npm install
npm run build
```

Veja no README.md com configura o arquivo para informar o IP/Nome do ambiente, usuário, senha etc.

## Claude
Localize o arquivo de configuração no menu Usuário > Configurações > Desenvolvedor > Editar Config
e adicione esse código no final do JSON

```json
"mcpServers": {
    "NPL-DEV": {
      "command": "node",
      "args": ["C:\\MCPServers\\dassian-adt\\dist\\index.js"],
      "env": {
        "SAP_URL": "https://192.168.0.20:44300",
        "SAP_USER": "developer",
        "SAP_PASSWORD": "Down1oad",
        "SAP_CLIENT": "001",
        "SAP_LANGUAGE": "EN",
		"NODE_TLS_REJECT_UNAUTHORIZED": "0"
      }
    },
	"NPL-QAS": {
      "command": "node",
      "args": ["C:\\MCPServers\\dassian-adt\\dist\\index.js"],
      "env": {
        "SAP_URL": "https://192.168.0.10:44300",
        "SAP_USER": "ABAP001",
        "SAP_PASSWORD": "Down1oad",
        "SAP_CLIENT": "001",
        "SAP_LANGUAGE": "EN",
		"NODE_TLS_REJECT_UNAUTHORIZED": "0"
      }
    }
  }
```

## ChatGTP

## Gemini

## Como usar
Após configurar, nos prompts referencie o ambiente que deseja usar, exemplo
```bash
No ambiente SAP NPL-DEV, crie o report ZTESTE1 no pacote $TMP para escrever na tela "Hello World"
```