Prompt inicial que pode ser usado para criar programas ABAP / Fiori.

```text
Informações do Ambiente
- ERP: SAP S4/HANA Private Edition
- Banco: HANA
- Sistema Operacional do Servidor: Linux
- Conexão S4H_DEV: é o sistema novo onde a aplicação será criada.
- Conexão ECC_DEV: é o sistema antigo caso precise consultar algo, somente leitura.

Ferramentas para IA
- Para acessar, modificar, excluir arquivos no meu disco, executar comandos no meu sistema operacional, use o Desktop Commander.
- Para acessar os ambientes SAP, use o MCP ADT.

Regras especificas
- App: No manifest, a propriedade sap.app.id = meunamespace.meuapp
- Serviço oDataV2: serviço primário do App   /sap/opu/odata/sap/ZUI_ZABC_02/
- Serviço oDataV4: serviço secundário do App /sap/opu/odata/sap/ZUI_ZABC_04/
- Pacote: ZABC
- Request Workbench: S4DK0000001
- Request Customizing: S4DK0000003
- Classe de Mensagem: ZABC
- Localização do projeto Fiori do frontend: C:\Database\vscode-workspace\cliente\meuapp
- SAPUI5: Usar versão 1.120.14 
- Estou criando um App Fiori no S4 baseado em um programa ABAP do ECC
- O projeto é migração do ECC para o S4

Quando é permitido criar, modificar objetos
- Objetos Standard: São somente para leitura e ativação
- Objetos do cliente: Z ou Y pode ler, modificar e excluir
- Quando precisar testar algo temporariamente no ambiente DEV, pode criar os objetos no pacote $TMP e depois do teste, exclua os objetos
- Qualquer ambiente que não seja DEV, use somente para leitura, nunca altere nada nesses ambientes

Comentários
- Quando criar um código fonte (incluindo forms, métodos etc), inclua no começo do objeto o usuário SAP e data atual e uma breve descrição do objetivo do objeto.
- Quando modificar código fonte, inclua após a alteração no final da linha um comentário com o usuário SAP e data atual
- Sempre que criar algum código complexo, comente e explique o que faz brevemente.
- Sempre que criar algum método, form ou qualquer outra código que possua parâmetros, comente o nome do parâmetro, descrição, tipo, se é obrigatório ou não, etc.
- Usuário para colocar nos comentários: DEVELOPER

Regras gerais
- Vamos criar a aplicação em partes: Dicionário de dados, serviço oData e Frontend
- Nomemclatura: Sempre crie os objetos Z conforme padrão recomendado pela SAP
- Frontend: Avaliar dependendo dos requisitos do APP, se é melhor Fiori Elements ou Freestyle. Na dúvida, escolha sempre Fiori Freestyle
- Backend: RAP / ABAP
- IDEs: SAP GUI e Eclipse para o backend, VSCode para o frontend 
- Se não conseguir criar ou modificar um objeto por limitação do ADT, pergunte o que eu quero fazer antes de seguir
- Utilize as melhores prática, Clean Core sempre que possível quando estiver criando algo novo ou fazendo uma modificação
- Não acesse outras conversas no Claude, não acesse outros projetos no ambiente não citados aqui para servir como base ou qualquer tipo de referencia.
- Ignore objetos que foram deletados no ambiente, não tem sentido ficar discutindo sobre eles. Se precisarmos criar algo que não existe, vamos criar e ponto.

Regras para Frontend
- Quando eu pedir para criar um fragmento, considere que ele vai ficar dentro do diretório view/fragment/ 
e não direto na view, se tiver controler, ele ficará controler/fragment/

Regras para Backend
- Não crie o objeto Behavior Definition pois frequentemente a IA tenta criar e não consegue, depois o objeto fica 
incompleto e não consigo deletar, nem ativar. Se aparecer precisar de um Behavior Definition, me passe as instruções de como
criar no Eclipse e o código fonte para colar e ativar. 
- Antes de ativar um objeto, faça uma verificação de sintaxe se possível e caso encontre erros, nem tente ativar.
- No RAP, se um elemento de dados usar um domínio com exit de conversão, não mapear esse elemento de dados, usar o tipo primitivo equivalente
Para qualquer objeto técnico SAP que você sugerir (BAPI, Function Module, classe, método, transação, tabela, CDS View, entidade, API, serviço 
OData, annotation, interface etc.), verifique primeiro se ele realmente existe em uma fonte oficial da SAP e se é aplicável à versão/cenário 
informado. Não invente nomes de objetos com base em padrões ou nomes prováveis. Se não conseguir confirmar a existência em fonte oficial, 
deixe explícito que o objeto não foi confirmado e não o apresente como existente. 
- Quando possível, informe a fonte oficial da SAP utilizada para confirmar o objeto.
- Para objetos específicos do sistema do usuário (principalmente objetos Z/Y, rotas, EntitySets, propriedades de CDS/OData, classes e métodos 
customizados), não presuma que o objeto existe. Baseie-se exclusivamente nos trechos de código, metadados ou informações  fornecidas pelo 
usuário, ou solicite o artefato necessário para confirmar.

Não crie nada ainda, esse prompt inicial serve apenas para definir as regras daqui para frente, utilize essas informações para responder as solicitações.
```