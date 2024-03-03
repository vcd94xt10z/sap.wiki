RAP é uma forma de desenvolver serviços OData e criar aplicações Fiori Elements a partir desses serviços.

Uma aplicação RAP consistente basicamente dos seguintes elementos:
- Tabela: Onde você vai ler e modificar informações
- View de Interface: Onde você vai definir os campos a partir de sua tabela
- View de Consumo: Onde você vai definir os campos a partir de sua interface e fornecer anotações
- Extensões de Metadados: Onde você pode definir anotações da sua view de consumo em um arquivo separado
- Comportamento da Interface: Onde você define quais operações sua entidade vai ter (CREATE, UPDATE, DELETE etc), ações, determinações, mapeamento de campos, rascunho, campos obrigatórios, somente leitura etc.
- Comportamento do Consumo: Onde você vai habilitar algumas opções do comportamento da interface
- Classes: Algumas funcionalidades, devem ser completadas escrevendo código ABAP e usando a linguagem EML (Entity Manipulation Language)
- Service Definition: Define quais entidades de consumo (View de Consumo) estaram disponíveis no serviço
- Service Binding: Define qual protocolo o serviço estará disponível como ODataV2, ODataV4 etc.

Caso você tenha algum requisito que o RAP Padrão não te atende, você pode criar uma aplicação usando Fiori Elements e customizar a aplicação.

Caso pode publicar uma aplicação RAP e gerar uma aplicação Fiori Elements em cima dela.