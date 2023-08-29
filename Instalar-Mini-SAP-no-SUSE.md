Linux
user = abap
pass = Abap2023

Desabilitar o Firewall
Habilitar o SSH

Devices -> Insert Guest Additions CD Image
rodar no terminal 
sudo su ./VBoxLinuxEditions.run

sudo zypper in uuidd
sudo zypper install tcsh

ip addr show

sudo nano /etc/hosts
10.0.2.15 vhcalnplci

sudo nano /etc/hostname
vhcalnplci

sudo reboot

Copiar licença do banco para a pasta

edit install.sh

add share folder
automount

sudo -i
cd /media/sf_Share/
chmod +x install.sh

forward port 3200 3300 8000 44300