## Debug
Para debugar, talvez não acione com break point simples ou de usuário. Nesses casos, você vai ter que criar um enhancement no inicio do objeto com um loop infinito e ao executar, debugar o processo usando a transação SM50.

Exemplo de código para debug
```abap
data: a, b.
 a = 'X'.
 do.
   if a = b.
     exit.
   endif.
 enddo.
```

## Includes
- LJ_1B_NFEF93: Tem o form send_nfe_400 usado para enviar o XML da NFe ao SEFAZ
- LJ_1B_NFEF71: Faz o preenchimento das tags
- LJ_1B_NFEF42: Faz o preenchimento das tags (form call_xi)

## Módulos de funções
- J_1B_NF_MAP_TO_XML: Permite manipular os campos do XML
- J_1B_NF_BI_PREPOSTING: Cria a nota fiscal (form nf_create_objects)
- J_1B_NF_OBJECT_ADD: 

## BADIs
- CL_NFE_PRINT
- J_1BNF_ADD_DATA

##  Textos
Tabela LOGBR_NF_TEXTS
Classe cl_j_1bnf_longtext=>get_all_nf_texts

Quando o download do XML é solicitado na transação J1BNFE, o método vai buscar o XML em outro serviço  
<img width="829" height="372" alt="image" src="https://github.com/user-attachments/assets/8239a778-f898-49eb-9a48-c977effc3a17" />

## Textos dos impostos  
<img width="740" height="455" alt="image" src="https://github.com/user-attachments/assets/698aad12-5d2c-414c-a26f-d0fa3754d8b7" /> 

## Ponto onde o XML é enviado ao SEFAZ / Mensageria
<img width="630" height="182" alt="image" src="https://github.com/user-attachments/assets/077799f0-f72b-4fa3-b6ba-f5fbbfe2f0e1" />


## Estornar nova fiscal
- Entre na transação J1BNFE
- Faça o filtro para encontrar a nota e execute
- Selecione a linha e clique em "Solicitar estorno"
- Informe o motivo 01
- Selecione a linha na tabela
- Clique no botão "Copiar p/documentos marcados"
- Clique no botão "Enviar Solicitações"
- Aguarde o processamento do estorno ser concluído, você pode dar refresh para acompanhar