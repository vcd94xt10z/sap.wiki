RAP é uma forma de desenvolver serviços OData e criar aplicações Fiori Elements a partir desses serviços.

Uma aplicação RAP consistente basicamente dos seguintes elementos:
- Tabela: Onde você vai ler e modificar informações
- View de Interface: Onde você vai definir os campos a partir de sua tabela
- View de Consumo: Onde você vai definir os campos a partir de sua interface e fornecer anotações
- Extensões de Metadados: Onde você pode definir anotações da sua view de consumo em um arquivo separado
- Comportamento da Interface (Behavior Definition): Onde você define quais operações sua entidade vai ter (CREATE, UPDATE, DELETE etc), ações, determinações, mapeamento de campos, rascunho, campos obrigatórios, somente leitura etc.
- Comportamento do Consumo: Onde você vai habilitar algumas opções do comportamento da interface
- Classes (Behavior Implementation): Algumas funcionalidades, devem ser completadas escrevendo código ABAP e usando a linguagem EML (Entity Manipulation Language)
- Service Definition: Define quais entidades de consumo (View de Consumo) estaram disponíveis no serviço
- Service Binding: Define qual protocolo o serviço estará disponível como ODataV2, ODataV4 etc.

Caso você tenha algum requisito que o RAP Padrão não te atende, você pode criar uma aplicação usando Fiori Elements e customizar a aplicação.

Caso pode publicar uma aplicação RAP e gerar uma aplicação Fiori Elements em cima dela.

# Problemas conhecidos
* Você não pode dar COMMIT / ROLLBACK dentro de classes RAP, a não ser que seja aqueles comandos específicos do EML, pode pode contornar isso se chamar um módulo de função com destination NONE.
* Sempre que tiver alguma coisa que não esteja funcionando dentro do RAP, teste fora do RAP, por exemplo, crie um report e teste o código pelo SAP GUI. Se funcionar, quer dizer que é uma limitação do RAP, principalmente para coisas antigas, exemplo: chamadas de AdobeForms
* Qualquer comando ou instrução que remeta ao SAP GUI, telas, etc, não funciona no RAP
* Você sempre pode usar soluções de contorno caso algo não funcione no RAP, chamando funções com destination NONE, chamar em background etc.
* Para chamar um Adobe Forms dentro do RAP, tive que chamar uma função com destination NONE, não esqueça de habilitar o flag de chamadas remotas, depois criei um report que gera o PDF e coloca o xstring na memória compartilhada, depois na função pega os dados (IMPORT/EXPORT) e retorna pro RAP. Testei várias formas diferentes, a única que funcionou foi essa (RAP -> Função remota com destination NONE -> Submit que joga os dados na memória compartilhada (IMPORT/EXPORT)

# Consumo
Você tem duas formas de consumir os objetos de negócio
- Criando um serviço oData
- Usando EML

# Behavior Definition
É onde você decide se vai:
- Habilitar as operações standard: create, modify e delete
- Criar operações não standard (actions) como : Mudar Status do Pedido, Bloquear Cliente, Faturar etc
- Criar validações (Check) exemplo, validar CPF, validar campos que são obrigatórios em determinadas situações etc
- Criar determinações: onde você vai preencher campos com base em regras

Com relação as operações, validações e determinações, você só vai criar a "assinatura" delas aqui, a implementação real fica no Behavior Implementation, que seria classe ABAP que tem toda a lógica

# BO Projection
Serve basicamente para você escolher quais campos serão expostos no serviço. Conhecida também como "View de Projeção" ou "View de consumo"

# BO Interface
Serve para criar uma camada entre a tabela de banco e o serviço odat / EML que vai consumir o BO. Geralmente não vamos acessar diretamente a tabela, sempre será pela interface ou pela projeção.

# Actions
Para cada ação, você deve inserir uma instrução no Behavior Definition e depois criar a implementação no Behavior Implementation (classe), na classe, cada ação tem um método exclusivo.

# EML
É a linguagem utilizada dentro do ABAP para usar as operações standard ou não standard e invocar as ações.