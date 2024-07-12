```sh
@echo off 
set fromIP=localhost
set fromPort=3200
set toIP=sap.pequenalondres.com
set toPort=80

@echo on 

:: lista regras
netsh interface portproxy show all

:: limpa regras
netsh interface portproxy reset

:: faz mapeamento
netsh interface portproxy add v4tov4 listenaddress=%toIP% listenport=%toPort% connectaddress=%fromIP% connectport=%fromPort%
```