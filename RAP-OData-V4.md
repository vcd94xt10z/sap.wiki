Quanto estiver fazendo um CRUD usando ODataV4, é necessário usar rascunho (Draft) para que a opção de criação / modificação apareça na entidade root!


# Resolver erro "Virus scan profile"

Se esta tentando fazer upload de arquivos usando odata v4 e esta recebendo a mensagem "Virus scan profilee /IWBEP/V4/ODATA_UPLOAD is not active (refer to SAP note 3027559)".

Solução   
Siga o procedimento da nota 3027559

Solução rápida   
* Entre na transação /IWFND/VIRUS_SCAN
* Marque os flags "Virus Scan Switched Off" e "Omit Exceptions for Virus Scan"
* Execute
* Isso vai desativar a validação
