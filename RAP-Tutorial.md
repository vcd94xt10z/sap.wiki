# Rascunho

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
Objetivo: Permite habilitar operações de CRUD
Tipo:
- Managed: Deixa o framework cuidar do CRUD
- Unmanaged: Você cuida do CRUD

O sistema já cria uma classe que cuida de cada operação
