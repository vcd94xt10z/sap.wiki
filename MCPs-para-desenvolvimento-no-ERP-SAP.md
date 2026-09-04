## Pré-requisitos
Instalar o Node.js e o NPM.  

Para se comunicar com o ERP SAP, seja ECC ou S4 usando ADT, use o projeto
https://github.com/DassianInc/dassian-adt

```bash
git clone https://github.com/DassianInc/dassian-adt.git
cd dassian-adt
npm install
npm run build
```

Veja no README.md com configura o arquivo para informar o IP/Nome do ambiente, usuário, senha etc.

## Claude (Testado OK)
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

Caso queira desenvolver o aplicativo Fiori no Visual Studio, é só instalar o plugin "Desktop Commander" para que o Claude consiga acessar seu disco e ler/gravar arquivos e diretórios. Se for gerar código só no frontend, ele não usará o MCP para acessar o SAP, a não ser que você diga para ele criar por exemplo, uma tela baseado nos campos de uma tabela no backend.

## Claude (Plugins, conectores, skills etc)
* Desktop Commander
* SAPUI5 MCP Server
* SAP Fiori MCP Server
* Playwright

## ChatGTP (Testado OK)
Ao abrir o App do ChatGTP, use o Codex, somente nele você conseguirá usar o MCP.
* No Codex, clique no usuário > Settings > Pesquise por "MCP" e vá em "Plugins".
* Clique no botão "Add" e depois em "Add MCP Server"  

Preencha o formulário conforme exemplo:
* Command to launch: C:\Program Files\nodejs\node.exe
* Arguments: C:\MCPServers\dassian-adt\dist\index.js
* Working directory: C:\Database\Workspace\VisualCode\dassian-adt

## Gemini (Fazer mais testes com múltiplos ambientes)
O Gemini não possui aplicativo no Windows, mas podemos usar o Gemini CLI para fazer a mesma coisa em linha de comando.

```bash
npm install -g @google/gemini-cli
```

Configure a Chave de API do Gemini, obtenha uma chave no Google AI Studio e defina no seu terminal:

```bash
# powershell
$env:GEMINI_API_KEY="sua_chave_api_aqui"

# adicione uma entrada usando as configurações do arquivo .env na raiz do projeto
gemini mcp add --scope user sap-mcp node "C:\Users\diasv\Desktop\sap-mcp\mcp.js"

# Adicione uma entrada para cada ambiente SAP, exemplo

# DEV
gemini mcp add --scope user NPL-DEV node "C:\MCPServers\dassian-adt\dist\mcp.js" --env SAP_URL="https://192.168.0.20:44300" --env SAP_USER="developer" --env SAP_PASSWORD="Down1oad" --env SAP_CLIENT="001"

# Liste os MCPs para confirmar que deu certo
gemini mcp list

# Inicia o Gemini CLI
gemini
```

Após abrir o CLI, é só pedir algo do ambiente SAP via linha de comando

## Como usar
Sempre use o aplicativo local do Windows para desenvolver e não o site da IA, pois você precisa ter acesso ao servidor SAP da sua rede local. 
Exemplo, se você precisa de VPN para acessar o SAP do cliente, primeiro conecte. Assim, a IA conseguirá acessar também.   

Após configurar, nos prompts referencie o ambiente que deseja usar, exemplo:

```bash
No ambiente SAP NPL-DEV, crie o report ZTESTE1 no pacote $TMP para escrever na tela "Hello World"
```

## Comunicação com o SAP
A comunicação do ADT é feita via HTTP. A IDE Eclipse usa ADT para se comunicar, portanto, a idéia era monitorar a rede usando proxys nas URIs "/sap/bc/adt" para entender o que o Eclipse enviar e recebe do SAP para cada solicitação como criar pacote, requests, programa etc. Após vários debugs e traces, percebi que em nenhum momento, o Eclipse fazia requisições para o SAP, causando estranheza. Após conversar com a IA sobre, encontramos um módulo de função que fazia as requisições indiretamente usando RFC. A partir desse ponto, tudo ficou mais claro e após colocar um break point externo, consegui finalmente debugar tudo que o Eclipse fazia "por baixo dos panos".

O módulo de função em questão é esse "SADT_REST_RFC_ENDPOINT".