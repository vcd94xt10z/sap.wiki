A transação ATC aponta os objetos que precisam ser analisados e caso necessário, ajustados para funcionarem no S4/HANA. Em muitos casos, não é necessário nenhum ajuste, você pode apenas inserir um pseudo comentário no código fonte, na linha onde a instrução com problema esta para que o ATC não liste novamente o objeto na próxima verificação.

Algumas tabelas foram substituídas mas não foram excluídas do sistema. Não quer dizer que você pode continuar usando a tabela antiga só porque ela existe. Em muitos casos, a SAP manteve apenas para que os programas e outros objetos usem o tipo mas não podem ser usadas para operações como SELECT, INSERT, UPDATE e DELETE.

## Principais problemas
- Tabelas Substituídas: Muitas tabelas foram substituídas por outras
- Batch Input: Muitas transações não existem mais ou foram modificadas, quebrando os batch inputs
- Mudança de tamanho de campos: Campos foram aumentados
- Introdução do business partner
- Grandes mudanças na parte de crédito
- O campo matnr aumentou de 18 para 40: Nesse caso, se atende a função de conversão CONVERSION_EXIT_MATN1_INPUT ainda funciona com 18 casas, parece que isso pode ser configurado no sistema. Uma forma de resolver em massa, é usar a lista de utilizações da função CONVERSION_EXIT_ALPHA_INPUT e CONVERSION_EXIT_ALPHA_OUTPUT e trocar pra MATN1 se for para material.
- Substituição de várias tabelas standard: Algumas tabelas não serão utilizadas, por exemplo, VBUK, VBUP. Sempre olhe a nota indicada para saber se existe uma view substituta ou uma função que retorna os dados da tabela.

# Troca de tabelas
- KONV => PRCD_ELEMENTS
- VBUK/VBUP excluídas, campos incorporados nas tabelas de SD VBAK, VBAP, LIKP etc
- VBRK/VBRP tem campo DRAFT para rascunho de um App Fiori, basta passar space nos SELECTs (CDS Views equivalentes V_VBUK_CDS e V_VBUP_CDS)
- SKA1, SKB1 podem permanecer, segundo a nota 2431747, os dados das tabelas podem ter mudado mas não oferece uma opção clara de alternativa.
- MLCD/ckmlpp/ckmlcr: A nota 2354768 não diz claramente um dê para de tabelas, ou fornece uma CDS View compatível. Os funcionais também não sabem claramente o que fazer, portanto, simplemente é utilizado o pseudo comentário
- GLPCA: Nota 2993220, colocar somente psudo comentário
- EIPO: Nota 2223144: A funcionalidade não esta mais disponível no S4 e não há tabelas substitutas. Apenas colocar pseudo comentário
- Nota 2267292/2368835: Se aparecer alguma dessas tabelas/estruturas (WIC_CCARD), apenas coloque o pseudo comentário pois são objetos que não serão mais utilizados no S4.

# pseudo comment SNOTES
- 2270199 - S4TWL - Transportation (LE-TRA)
- 2999249 - S4TWL - Consolidation and Preparation for Consolidation
- 2267246 - S4TWL - MRP fields in Material/Article Master
- 2227579 - SAP S/4HANA Simplification Item: Logistics_PP-MRP - Storage Location MRP
- 2354768 - S4TWL - Technical Changes in Material Ledger with Actual Costing
- 2332591 - S4TWL - Technical Changes in Material Ledger
- 2371631 - S4TWL - Retail Additionals
- 2227532 - Item de simplificação do SAP S/4HANA: Logística_PP-MRP - Subcontratação
- 2268085 - S4TWL - MRP Live on SAP HANA - MD01N
- 3211383 - SAP S/4HANA Simplification Item SI_PP14: Logistics_PP-MRP - Forecast Based Planning
- 2268063 - S4TWL - Logistic Information System in PP
- 2371616 - S4TWL - Retail Sales Forecasting

# Troca de BAPIs
* BAPI_PO_CREATE    => BAPI_PO_CREATE1 (é possível usar a função EHSWA_112_PO_BAPI_CONVERT para converter o formato antigo para o novo)
* BAPI_PO_GETDETAIL => BAPI_PO_GETDETAIL1

# CDS para acessar dados igual a tabela antiga
- VBUK -> V_VBUK_CDS
- VBUP -> V_VBUP_CDS
- KONV -> V_KONV ou V_KONV_CDS
- MARD -> NSDM_V_MARD 
- MSEG -> NSDM_V_MSEG (MATDOC) 

# Nota 0002268063
As tabelas abaixo não tem nenhuma CDS view de acordo com a lista de utilizações e nomenclatura, colocar apenas pseudo comentário

S021: dados do item da ordem para material  
S022: dados de operação para centro de trabalho  
S023: totais para material  
S024: totais para centro de trabalho  
S025: plano de execução  
S026: utilização de material  
S028: estatística de ponto de contagem  
S225: Entradas de mercadorias: produção repetitiva  
S227: Custos do produto: produção repetitiva  

# Sobre BSEG e ACDOCA

Em resumo, foi criada uma nova tabela e alguns registros vão para ACDOCA e outros para a BSEG.

Verifique o Wiki sobre BSEG

## Transações
- ATC: Workbench do ATC, permite rodar verificações, monitorar execuções, administrar resultados etc
- OMSL: Exibe quantas casas o material vai trabalhar, mesmo com 40 caracteres
- FLETS: Exibe se no sistema esta ativado a extensão dos materiais e outros campos

## Missing include ...
Para resolver, basta entrar no objeto e modificar alguma coisa como colocar um comentário e ativar novamente.

## Correções Semi Automáticas
Se você rodar o ATC no SAP GUI, não terá nenhuma assistência para fazer os ajustes, tudo deverá ser manual. Agora se você usar o Eclipse e rodar o ATC no objeto desejado, ele tem uma opção de "Quick Fix" que te diz como substituir o código. Nem todo o objeto tem esse recurso.

# Obter partnerid pelo cliente/fornecedor
- View CVI_CUST_LINK-PARTNER_GUID -> BUT000-PARTNER_GUID
- View CVI_VEND_LINK-PARTNER_GUID -> BUT000-PARTNER_GUID

## Como ignorar falso positivos
Na maior parte dos casos, você não vai precisar alterar nada no código fonte. Para que a transação ATC não pegue o mesmo objeto novamente, você pode usar esses exemplos:

```abap
* Esse é o exemplo mais clássico, basta adicionar um comentário no final de acordo com o padrão
* o código 123 seria o número da nota
SELECT * FROM TAB1 INTO TABLE lt_tab1. "#EC CI_USAGE_OK[123]
```

```abap
* Aqui já existe uma nota 123 e você precisa adicionar outra nota 456, basta quebrar o comando em mais de uma linha

* antes
READ TABLE lt_abc INDEX 1. "#EC CI_USAGE_OK[123]

* depois
READ TABLE lt_abc "#EC CI_USAGE_OK[123]
INDEX 1.          "#EC CI_USAGE_OK[456]
```

```abap
* Caso tenha muitas notas, você pode usar nesse padrão
READ TABLE lt_abc INDEX 1. "#EC CI_USAGE_OK[]
```

### Algumas notas que podem te ajudar no ATC
- https://launchpad.support.sap.com/#/notes/2436688
- https://launchpad.support.sap.com/#/notes/2866977

### Blogs
- https://blogs.sap.com/2022/03/31/handling-of-select-statements-on-simplified-tables-during-s-4-hana-conversion/
- https://blogs.sap.com/2017/02/15/sap-s4hana-system-conversion-custom-code-adaptation-process/
- https://blogs.sap.com/2018/10/02/semi-automatic-custom-code-adaptation-after-sap-s4hana-system-conversion/
- https://blogs.sap.com/2020/07/15/how-to-find-which-transaction-code-that-is-replaced-by-a-new-transaction-code-in-sap-s-4-hana/