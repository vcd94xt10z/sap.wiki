No Fiori, uma alternativa para as transações SM30 de CRUD usadas no SAP GUI são as CBOs. 

É uma forma de criar seu CRUD usando um App Fiori.

## Possíveis erros
- Não é possível definir o tipo do campo como associação a business object se ele é campo chave.

## Apps utilizados

- F1712 - Business object personalizado
- F3248 - Elementos reutilizáveis personalizados

## Como criar?

Você precisa do App F1712 - Business object personalizado.

Aqui você vai definir para criar uma interface e serviço oData, você pode marcar e desmarcar outras opções se preferir.

<img width="869" height="541" alt="image" src="https://github.com/user-attachments/assets/726cae92-e7cc-454f-a26e-303e7ed09766" />  

Aqui você vai definir os campos da sua tabela, alguns campos são criados automaticamente dependendo dos flags que você marca

<img width="960" height="449" alt="image" src="https://github.com/user-attachments/assets/a675f711-7cfb-4a73-8ce7-9fa0d7ff5cd5" />  

Após criar, basta Clicar em "Publicar".

## Registrar Serviço

O serviço será criado mas você tem que adicionar pela transação /IWFND/MAINT_SERVICE. Após adicionar, ative o serviço na SICF e inclua as alterações numa request.

## Cadastro do Catalogo

Após registrar o serviço, crie o catalogo, tile e target mapping na transação /N/UI2/FLPD_CONF. No target mapping, o ID deve ser o SAPUI5 Component ID do CBO.

# Liberação

Crie uma role e faça as liberações na transação PFCG  

<img width="889" height="633" alt="image" src="https://github.com/user-attachments/assets/d9163341-9f86-4a82-9453-62cb568b51f9" />    

<img width="563" height="513" alt="image" src="https://github.com/user-attachments/assets/54a58939-6b32-4d33-afbd-58d07b12bacd" />    

<img width="541" height="428" alt="image" src="https://github.com/user-attachments/assets/30ab7609-ac7c-4353-b495-7d31d73f737e" />    

<img width="556" height="172" alt="image" src="https://github.com/user-attachments/assets/8148373d-8ecf-4ac0-8912-d1f1242f798c" />    

<img width="603" height="167" alt="image" src="https://github.com/user-attachments/assets/5257443f-d2c4-4888-a261-1408bf7aac76" />    

## Teste

Após fazer todo o procedimento, acesse o Launchpad e teste o App.

## Lista de códigos

Na transação SM30, se você tem um domínio, a própria transação já monta um match code para listar as opções possíveis. Isso não acontece na CBO porque lá não tem opção de domínio. Mas você tem uma opção equivalente onde pode cadastrar uma lista de códigos no App "F3248 - Elementos reutilizáveis personalizados" ou escolher a opção no campo Tipo "Associação a business object", onde ele busca os dados de uma CDS View.

## Camada de dados

No banco, o sistema cria uma CDS View com o mesmo nome da CBO e também uma tabela de banco para armazenar os dados, o nome da tabela é gerado por um hash.  

<img width="524" height="408" alt="image" src="https://github.com/user-attachments/assets/52a21537-860d-410a-9620-535241e5743c" />  

A chave primária da tabela não será a chave que você definiu, o sistema cria uma chave SAP_UUID para isso

<img width="956" height="337" alt="image" src="https://github.com/user-attachments/assets/31ab01d3-a85c-43fa-8414-f2a656c01674" />

Porém, para garantir a sua chave (de negócio), um indice único é criado no banco de dados

<img width="920" height="439" alt="image" src="https://github.com/user-attachments/assets/d0239ef0-e49c-4014-84b5-816c695e5dab" />

## Tipos de Campos

- Associação a business object: Usado para usar uma CDS View como se fosse um domínio
- Campo de seleção: Usado para flags, booleanos
- Data: Gera um DatePicker
- Endereço de e-mail: Campo específico para email
- Endereço Web: Campo específico para sites
- Hora: Gera um TimePicker
- Identificador numérico: Só números (numc)
- Lista de códigos: Lista de códigos (do app F3248 - Elementos reutilizáveis personalizados)
- Montante com moeda: Para moedas USD, BRL etc
- Número: Só número (inteiro)
- Número de telefone: Campo específico para telefone
- Quantidade com unidade: Campo específico para quantidade e unidade
- Registro da hora: Campo específico para Hora
- Texto: Campo específico para sites

## Expor as CBOs no BTP

É necessário que as destinations abaixo estejam corretamente configuradas no BTP antes de qualquer coisa:  
* s4-cdm3-110: Importação dos objetos S/4 via CDM3 - Design-time do Content Provider
* s4-runtime-110: Runtime dos apps remotos do S/4 no Build Work Zone

No ambiente S4/HANA On Premise  
* Acesse a transação /UI2/CDM3_EXP_SCOPE
* Escolha versão 1, informe as roles e clique no botão "Preview Content"
* Revise as informações
* Clique no botão "Expose Content"

No BTP (Build Work Zone)  
* Acessar Channel Manager no Site Manager do SAP Build Work Zone
* Abrir o Content Provider
* Executar Refresh/Update e aguardar o status Updated
* Importe a aplicação no Content Manager > Content Explorer
* Selecione o Provider (não o HTML5 Apps)
* Localizar o App e Adicionar
* Associe o App a um catálogo e role
* Teste




