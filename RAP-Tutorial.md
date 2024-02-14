# Rascunho

0) Crie um pacote, exemplo ZRAP

1) Criar tabela, exemplo ZCLIENTE
Objetivo: Armazena as informações
Nomenclatura: Z<nome>
Exemplo: ZCLIENTE

2) Criar root entity view, 
Objetivo: view de interface
Nomenclatura: padrão ZI_<nome>
Exemplo: ZI_CLIENTE

3) Criar root entity view
Objetivo: seria a view de consumo da ZI_CLIENTE
Nomenclatura: ZC_<nome>
Exemplo: ZC_CLIENTE

4) Criar uma annotated view
Objetivo: Cria anotações em campos de uma view como ZC_CLIENTE, para refletir em aplicações Fiori
Nomenclatura: ZC_<nome>
Exemplo: ZC_CLIENTE

5) Criar um Behavior Definition para a view de interface e de consumo
Objetivo: Permite habilitar operações de CRUD, deixar campos somente leitura, 
Tipo:
- Managed: Deixa o framework cuidar do CRUD
- Unmanaged: Você cuida do CRUD

O eclipse permite que você crie uma classe que cuida de cada operação, basta clicar no aviso e escolhar
a opção de criar a classe

- Informe um alias simples, exemplo "Cliente"

Exemplos
```abap
// Deixa o framework cuidar da numeração e deixa somente leitura
field (numbering: managed, readonly ) Id

// mapear campos
mapping for ZCLIENTE
{
  Id = id,
  Nome = Nome,
  ...
}
```