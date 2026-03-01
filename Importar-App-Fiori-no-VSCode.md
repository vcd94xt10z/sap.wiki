1) Baixe o projeto usando o report  
/UI5/UI5_REPOSITORY_LOAD  
Pode usar "UTF8" na codificação  

2) Abra o VSCode na pasta do projeto  
3) Inicie a ferramenta de migração  
4) Caso dê erro abaixo (de certificado)  
npm error code UNABLE_TO_GET_ISSUER_CERT_LOCALLY  

Execute o comando abaixo e tente novamente  
npm config set strict-ssl false  

5) Teste o app  

Criar uma wiki no github e completar com a parte de importar no VSCode  