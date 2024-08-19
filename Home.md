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

Activer le ssh durant l'installation avec "Raspberry Pi Imager" ainsi que votre SSID de connexion 
Cette opération peut être faite par la suite, en connectant un clavier et une écran HDMI sur le Raspberry 

	raspi-config

Si ssh a été activé, à l'aide d'un [scanner réseau](https://www.advanced-ip-scanner.com/fr/), on peut récupérer l'adresse IP du Raspberry.
Connexion ssh avec l'outil [mobaxterm](https://mobaxterm.mobatek.net/)
 	
***J'ai à plusieurs fois constaté qu'il était nécessaire de connecter l'écran HDMI, et de consulter l'écran pour que la connexion ssh s'active !***

### Connexion

Il est conseiller de connecter le lecteur 
![Test](https://github.com/ckl67/lapem/blob/main/autres/Wiki_Images/Lapem_1.png)
### Création d'un point d'accès

Après plusieurs tentatives, et pour aller au plus simple la solution qui a été retenue est [RaspAP](https://raspap.com/#quick) en [Français](https://www.framboise314.fr/un-point-dacces-wifi-avec-raspap-un-raspberry-pi-5-et-bookworm/)

Par cette mesure, en connectant l'interface réseau sur le LAN, il est possible de jongler entre le Wifi AP(10.3.141.x) et LAN (192.168.1.x)

ATTENTION 
**Problème constaté sur le PC du travail qui doit bloquer l'accès à RASPAP à travers Firewall ou Zscaler !**

Mettre à jour le système conformément aux consignes de RaspAP :

    sudo apt-get update
    sudo apt-get full-upgrade
    sudo reboot

Il faut ensuite définir le pays dans raspi-config :
''E

    sudo raspi-config

Allez sur l’option 5 Localisation.
Puis spécifier le pays pour la connexion WLAN : Option L4 = France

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

Pour info, il est bien évidemment possible de se connecter à travers l'interface LAN  : http://192.168.1.103/ pour configure le HotSpot

Configuration HotSpot

Interface RaspAP

	Adresse IP : 10.3.141.1 
	Nom d'utilisateur : admin 
	Mot de passe : secret 
	Plage DHCP : 10.3.141.50 - 10.3.141.254 

SSID

	SSID : Lapem_Network
	Mot de passe : secret_password

# lapem Répertoire de travail 

    /home/pi/lapem/music

# Transfert fichier 

Se pose la question du moyen de transférer le fichier musique vers le lapem

Il existe de nombreuses solutions pour construire un Raspberry Pi NAS (Network attached storage). 
Voir l'article : [Serveur NAS](https://pimylifeup.com/raspberry-pi-nas/)

Je n'ai pas réussi à utiliser Samba. Incompatibilité avec RASAP


## NFS

Installation

	sudo apt install nfs-kernel-server -y
 
 Le Répertoirepartagé sera : /home/pi/lapem/music
 
La prochaine chose à faire est d'attribuer les droits corrects au dossier que nous voulons partager sur le réseau.

	sudo chown -R pi:pi /home/pi/lapem/music
	sudo find /home/pi/lapem/music -type d -exec chmod 755 {} \;
	sudo find /home/pi/lapem/music -type f -exec chmod 644 {} \;

Ensuite, nous devons récupérer le "gid" (Group id) et le "uid" (User id) de l'utilisateur que vous souhaitez utiliser pour accéder aux fichiers.

	id pi
	
A partir de la commande précédente,notez les valeurs gid et uid car vous en aurez besoin pour une étape ultérieure.

	uid=1000(pi) gid=1000(pi)
	
Maintenant que nous avons tout ce qu'il nous faut et que nous avons préparé un dossier à partager. 
Nous devons modifier le fichier "exports" en exécutant la commande ci-dessous.
Le logiciel du serveur NFS du Raspberry Pi que nous avons installé précédemment lit ce fichier pour savoir quels répertoires partager via le protocole NFS.

	sudo nano /etc/exports

Si vous souhaitez partager le dossier de manière à ce que n'importe qui puisse y accéder et y lire et écrire, vous pouvez insérer la ligne suivante sans problème.
Nous allons détailler cette ligne afin que vous puissiez comprendre ce qu'elle fait. Vous pouvez toutefois lire la documentation sur le fichier "exports" de NFS.

Assurez-vous de remplacer "anonuid" par la valeur "uid" et "anongid" par la valeur "gid" que vous avez récupérée.

	/home/pi/lapem/music *(rw,all_squash,insecure,async,no_subtree_check,anonuid=1000,anongid=1000)

Pour que notre dossier nouvellement ajouté soit accessible via le protocole NFS, nous devons lancer le paquetage "exportfs" en exécutant la commande ci-dessous.
Cette application met à jour la table des exportations disponibles pour le serveur NFS.

	sudo exportfs -ra


Outre l'exécution du paquetage "exportfs", nous devons également redémarrer le module serveur du noyau NFS.
Nous pouvons redémarrer ce service en utilisant la commande suivante dans le terminal.

	sudo systemctl restart nfs-kernel-server
	

# Connexion 

Comme indiqué, nous disposons de deux modes de connexion

    //192.168.103/lapem
    //10.3.141.1/lapem

    Login : pi
    Password : raspberry

# Programme lapem

  
## Aide

lapem utilise pygame pour jouer de la musique, il doit être installé

	sudo apt install python3-pygame

# Autre

## Python 3

Au lancement du programme dans le cas d'Erreur :

	RuntimeError: Failed to add edge detection

J'ai résolu le problème en installant la nouvelle librairie gpio :

	sudo apt remove python3-rpi.gpio
	sudo apt install python3-rpi-lgpio
 
## Lancement au démarrage

Pour lancer un programme au démarrage du Raspberry Pi, il suffit de modifier le fichier :/etc/rc.local

Pour que le programme soit lancé, il suffit d'ajouter la ligne de commande appelant votre programme avant le **exit 0**.
  
	sleep 3
	/usr/bin/python3 /home/pi/lapem/lapem.py &

Le programme doit rendre le script au programme ou le Raspberry Pi ne finira jamais de démarrer. 
Si votre programme fait une boucle infinie, vous devez le lancer en arrière-plan en ajoutant un & après la commande. 

## Vérification

Pour vérifier que le programme lapem est en cours d'exécution, exécutez la commande

	ps -ef | grep lapem

## Schéma

Voir dans répertoire autres
