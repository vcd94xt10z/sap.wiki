# Passo a passo

## Tradução
- Acesse a transação que aponta para o report gerado pela SQ02
- No nome do report, você consegue identificar o infoset
- Va na transação SE16N e procure na tabela AQGQCAT qual o nome da Query referente ao seu infoset

- Va na transação SQ07 e insira o idioma origem e destino, o nome da query e o user grupo e clique em modificar
- Clique em cima de cada texto e faça a tradução
- Após traduzir todos, save e grave na sua request

- Va na transação SQ07 e insira o idioma origem e destino, o infoset e clique em modificar
- Clique em cima de cada texto e faça a tradução
- Após traduzir todos, save e grave na sua request


## Teste

Se você testar logo em seguida, verá que ainda não esta aparecendo os textos, a única forma que conseguir fazer aparecer foi:

- Acessando a transação SQ02 e gerando novamente o infoset
- Acessando o report e ativando novamente
- Acessando a SQ00 e executando o infoset a partir de lá
- Esse procedimento pode ser necessário em cada ambiente que a tradução for transportada