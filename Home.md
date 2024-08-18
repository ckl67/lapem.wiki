Bien venu sur le lapem wiki!

# Basics 

## Run

Le programme se lance à travers la commande

    python3 lapem.py
    
# Installation

## Rasbian

L'installation de l'OS se fait sur PC vers une carte SD, en utilisant l'utilitaire "Raspberry Pi Imager" :
   Rasberry Pi OS Lite 64 bits
  
## Configuration et installation logiciels de bases

### In situ

Activer le ssh durant l'installation avec "Raspberry Pi Imager"
Cette opération peut être faite par la suite, en connectant un clavier et une écran HDMI sur le Raspberry 

    raspi-config

### Création d'un point d'accès

Après plusieurs tentatives, et pour aller au plus simple la solution qui a été retenue est [RaspAP](https://raspap.com/#quick) en [Français](https://www.framboise314.fr/un-point-dacces-wifi-avec-raspap-un-raspberry-pi-5-et-bookworm/)

Par cette mesure, en connectant l'interface réseau sur le LAN, il est possible de jongler entre le Wifi AP(10.3.141.x) et LAN (192.168.1.x)

Mettre à jour le système conformément aux consignes de RaspAP :

    sudo apt-get update
    sudo apt-get full-upgrade
    sudo reboot

Il faut maintenant définir le pays dans raspi-config :

    sudo raspi-config

Allez sur l’option 5 Localisation puis spécifier le pays pour la connexion Wifi = France

Installer RaspAP sur Raspberry Pi 
Saisissez la commande suivante

    curl -sL https://install.raspap.com | bash

L’installation démarre et vous propose des options par défaut que vous pouvez accepter en cliquant sur y  ou  en tapant sur Entrée puisque Y est la valeur par défaut (en majuscule). 
On valide par exemple le bloqueur de pubs. 
Je n’ai pas validé OpenVPN et RestAPI dont je n’ai pas besoin. 
De même pour WireGuard et le VPN provider.

Après un redémarrage, le réseau AP sans fil sera configuré comme suit :

    Adresse IP : 10.3.141.1 
    Nom d'utilisateur : admin 
    Mot de passe : secret 
    Plage DHCP : 10.3.141.50 - 10.3.141.254 
    SSID : raspi-webgui 
    Mot de passe : ChangeMe

Pour info, il est bien évidemment possible de se connecter à travers l'interface LAN  : http://192.168.1.103/

Configuration HotSpot

Interface RaspAP

	Adresse IP : 10.3.141.1 
	Nom d'utilisateur : admin 
	Mot de passe : secret 
	Plage DHCP : 10.3.141.50 - 10.3.141.254 

SSID
	SSID : Lapem_Network
	Mot de passe : secret_password

## lapem working directory

    /home/pi/lapem
and
    /home/pi/lapem/music
  
## Samba

[https://raspberry-pi.fr/raspberry-pi-nas-samba/](https://raspberry-pi.fr/raspberry-pi-nas-samba/)

We can now proceed to the installation of Samba :
    sudo apt-get install samba samba-common-bin

I answer Yes to the DHCP question

For safety, make a backup copy of the default Samba configuration file

    sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.org

After that we will edit the configuration file.

    sudo nano /etc/samba/smb.conf

At the end of the file add

    [lapemcode]
        comment= Lapem code 
        path = /home/pi/lapem
        valid users = @users
        force group = users
        create mask = 0660
        directory mask = 0771
        read only = no

    [lapem]
        comment= Lapem music
        path = /home/pi/lapem/music
        valid users = @users
        force group = users
        create mask = 0660
        directory mask = 0771
        read only = no

Close the file by saving it and restart samba

    sudo /etc/init.d/smbd restart

### Samba password

The most important thing is to add a user to samba.
In our example we will add the user pi.

    sudo smbpasswd -a pi
    Password: raspberry

# Connexion Samba

As mentioned we have 2 connection modes

    \\192.168.140\lapem
    \\192.168.140\lapemcode
    \\10.3.141\lapem

    Login : pi
    Password : raspberry

Ubuntu

    smb://192.168.63/lapemcode/

# Program lapem

  
## Help

lapem uses pygame to play music, it must be installed

    sudo apt-get install python-pygame

  
## Other

### Launching at startup

To launch a program at boot time of the Raspberry Pi, you just have to modify the file :/etc/rc.local

In order for the program to be launched, simply add the command line calling your program **exit 0**.

    sleep 3
    /usr/bin/python3 /home/pi/lapem/lapem.py &

The program must give the script back to the program or Raspberry Pi will never finish booting. 
If your program does an infinite loop, you must launch it in the background by adding a & after the command. 
  
## Checking

To verify that the lapem program is running, run the command

    ps -ef | grep lapem

# Schema

See schema file Schema.fzz
