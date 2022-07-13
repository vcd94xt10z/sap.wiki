## Usuário Linux
```sh
hxeadm
```

## Adicione os nomes do servidor no seu arquivo hosts
192.168.1.1 hxehost.localdomain hxehost

## Resolvendo problema para conectar de fora da VM
Caso funcione somente a conexão dentro da VM, verifique se o Modo Bridge da VMWare esta realmente funcionando. 
Caso não consiga fazer funcionar, mude para NAT

## Conectar no SAP HANA
```
hdbsql -n <nome-ou-ip> -i <instância> -u <usuário> -p<senha>
```

Exemplo
```sh
hdbsql -n hxehost -i 90 -u SYSTEM -pXSAHana1
```

## SAP Web IDE
O SAP HANA instalado com a XS, que é o servidor de aplicação, pode ser acessado na url
```
https://hxehost:53075
```