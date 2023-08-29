Baixe o Ubuntu
https://ubuntu.com/download/desktop

# Instalação linux 
- user = abap
- senha = Abap@2023 
- hostname = vhcalnplci 


# Pós instalação

```sh
sudo apt-get update
sudo ufw disable
sudo apt-get install openssh-server gcc make perl csh libaio1 uuid
```

ip addr show (192.168.204.135)
```sh
sudo nano /etc/hosts
```

Adicione a linha (comentar outras com vhcalnplci)
<seu ip>	vhcalnplci vhcalnplci.dummy.nodomain

Salve com Ctrl + X, Y e Enter

```sh
sudo reboot now
```

```sh
sudo systemctl start uuidd
sudo mkdir /instalacao
sudo chown abap.abap /instalacao
```

Ajustar o arquivo install.sh
Copie o arquivo de licença para o diretório /server/TAR/x86_64/

Baixe e copie o arquivos para a pasta /instalacao

```sh
sudo chmod -Rf 777 /instalacao
cd /instalacao
sudo ./install.sh
```

# Chave do desenvolvedor
- User Name = DEVELOPER
- Installation = INITIAL
- Access key = 12222845243181034647
