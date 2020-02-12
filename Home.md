# Martine met un nuage dans sa framboise

L'objectif est de pouvoir mettre en place un hotspot wifi ainsi qu'un nextcloud sur un raspberry pi. Afin de permettre le partage de fichiers par plusieurs utilisateurs au sein d'un même groupe avec une connexion indépendante et sans interférences avec les réseaux entreprises. Nous avons choisi la solution NextCloud car c'est une solution open-source et qui, contrairement à d'autres, permet d'héberger le service sur un serveur local.  


## Installation de Nextcloudpi
Prérequis:

 - Un raspberry
 - Un écran
 - Un clavier
 - Une carte SD
 - Un ordinateur

On peut trouver une image de NextCloudpi sur le site officiel: https://ownyourbits.com/downloads/  (prendre l'archive nommée NextCloudPi_RPi)


Tout d'abord il faut copier l'image de nextcloudpi sur la carte mémoire soit avec la commande [dd](https://debian-facile.org/doc:systeme:dd) (sous Linux) soit avec le logiciel [Etcher](https://www.balena.io/etcher/).

On lance le raspberry, par défaut, le login est **pi** et le mot de passe est **raspberry**. Attention le clavier est configuré de base en qwerty. On passe directement en root afin de nous faciliter la tâche pour la suite avec la commande: 
> `sudo -s`.
   
Puis on entre dans le menu de configuration du raspberry:

> `raspi-config`. 

 
  
  
## Configuration du Raspberry avec raspi-config

Menu **Localisation Options:**  

 1. **Keyboard Layout**: Selectionner *PC Generic* --> *Other* --> *Frans* --> *Francès (Azerty) --> The defaut from Keyboard Layout --> No compose Key*  
 2. **Change wifi country**: *FR*  
 3. **Timezone**: *Europe --> Paris*
 4. **Change Locale**: *fr_FR.UTF8* (sélectionner avec la touche espace et faire *Entrée*) --> *fr_FR.UTF8*  

Menu **Network Options**:  

 1. **Wifi**: Rentrer le SSID et la clé correspondante  
 2. Vérifier que le wifi est bien actif et identifier l'adresse IP en quittant le menu de configuration et en faisant un ***ifconfig*** ou ***ip addr***
 

 On active le **SSH**: ***update-rc.d ssh enable && invoke-rc.d ssh start***  pour prendre le contrôle à distance du raspberry.
 On reboot et on vérifie que le **SSH** est bien activé: ***service ssh status***  

Menu **Change user Password**:  
On change le mot de passe par défaut 

 On fait une mise à jour du système: ***apt update && apt upgrade && apt dist-upgrade***  
  
  
## Configuration de Nextcloud

Le tuto d'installation de NextCloud:
> https://raspberrytips.com/install-nextcloud-raspberry-pi/

### Dans le terminal

Pour entrer dans le menu de configuration de  nextcloud on rentre la commande suivante:

> `ncp-config`  

On fait une mise à jour de nextcloud via le menu *update*  
Grâce au menu **config** on active l'interface web. On y accède en rentrant dans la barre d'adresse de notre navigateur: 

> `https://IP du raspberry:4443`

La page du navigateur indiquera que l'adresse indiquée n'est pas sécurisée. On passe outre.
On vous demande un login et un mot de passe. On indique:
login: **ncp** 
mot de passe: **ownyourbits**

Une page s'affiche et nous donne 2 mots de passe. Un pour accéder à l'interface d'administration du cloud (NextCloudpi) et l'autre pour celle des fichiers et des comptes utilisateurs (NextCloud).   
Pensez à bien sauvegarder les mots de passe sur un fichier à part. On active le service en cliquant sur le bouton *Activate*.  

On arrive sur la page d'administration et on vous propose un menu de configuration automatique. Dans ce menu vous pouvez choisir de stocker les données dans support usb et de configurer pour avoir un accès au cloud par internet.


### Configuration de NextCloudpi

Une fois dans l'interface graphique on a accès à plusieurs options via le menu situé à gauche. Voici les principales que j'ai activée. Il y en a d'autres de disponibles à configurer selon les besoins.  

**nc-backup**:  Pour faire une sauvegarde locale sur une clé usb ou disque dur. Le fichier se trouve dans le dossier ncp-backup de votre clé usb/disque dur.  

**nc-rsync**: Pour faire une sauvegarde sur une machine distante. Ne fonctionne pas par l'interface graphique . Il faut se connecter en ssh au raspberry et aller dans le menu *backup* de ncp-config.  

**nc-datadir**: Permet de spécifier un chemin où sont stockées les données (vidéos, musiques, documents..).  

**nc-httpsonly**: Permet de n'accepter que les connexions https.  

**nc-passwd**: Permet de modifier le mot de passe de NextCloudpi.  

**SSH**: Permet d'activer le SSH si cela n'a pas été fait par le terminal. Nécessite d'avoir modifier le mot de passe par défaut du raspberry.  

**letsencrypt**: Remplir les champs demandés correspondant au domaine créé sur no-ip.  

**no-ip** : Pour activer votre DNS no-ip.  

**UFW**: Active le pare-feu.  

**fail2ban**: Active la sécurité fail2ban.  

**nc-autoupdate-ncp** Active les mises à jour automatiques de NextCloupi.  

**unattended-upgrades**: Installe automatiquement les mises à jour de sécurité.

### Configuration de NextCloud
Lorsqu'on s'y connecte pour la 1ere fois on est connecté sous le compte ncp.  

Création d'un groupe et d'utilisateurs
- On clique sur l'icone du compte.    
- On sélectionne le menu *Utilisateur*
- On clique sur *Ajouter un groupe* auquel on donne un nom et on valide
- On clique sur *Nouvel Utilisateur* pour créer des utilisateurs. On renseigne les éléments demandés et on leur assignent un groupe et la quantité de donnée qu'ils peuvent mettre sur le cloud.  

  
Création d'un dossier et le partager
- On va dans le menu *Fichiers*
- On créer le dossier en cliquant sur le +
- On sélectionne *partage* et on lui attribue un groupe
- Pour ajouter des fichiers on va dans le dossier souhaité et on les ajoute avec le +  


Ceux sont les paramètres de base à configurer. Il en existe bien d'autres, comme l'apparence, que vous pouvez configurer à votre goût.


## Installation RaspAP

Avant l'installation désactiver le service apache2:


>   service apache2 stop

Pour éviter d’avoir un fichier de configuration “parasite”, nous allons réaliser une copie de sauvegarde du fichier de configuration original du WiFi _**wpa_supplicant.conf**_, puis le supprimer.

> sudo cp /etc/wpa_supplicant/wpa_supplicant.conf /etc/wpa_supplicant /wpa_supplicant.conf.org

Ensuite on peut supprimer le fichier de configuration du WiFi.

> sudo  rm  /etc/wpa_supplicant/wpa_supplicant.conf

On installe RaspAP avec cette commande

> wget -q https://git.io/voEUQ -O /tmp/raspap && bash /tmp/raspap


Le Raspberry Pi va afficher RaspAP et vous propose des dossiers pour l’installation des programmes **RaspAP** et **Lighttpd**. On répond **yes**
Une fois installé le raspberry redémarre puis on désactive **apache2** et nous redémarrons **Lighttpd** afin d'éviter tout conflit.

> service apache2 stop
> service lighttpd restart



### Connexion au Hotspot

Votre hotspot wifi est à présent activé.  On y accède en wifi via le SSID **raspi-webgui** et le mot de passe  **ChangeMe**.

Une fois connecté, on peut accèder à l'interface web de RaspAP en tapant l'adresse suivante: http://10.3.141.1
Le login est **admin**
le mot de passe est **secret**

![](https://www.framboise314.fr/wp-content/uploads/2018/06/raspap_07_600px.png)
###  Paramétrage de RaspAP

Dans “**Configurer hotspot**” vous pourrez modifier les paramètres de l’AP (SSID, mode, canal). Dans l'onglet **sécurité** on peut modifier le mot de passe du wifi.

![](https://www.framboise314.fr/wp-content/uploads/2018/06/raspap_08_600px.png)
Afin d'éviter tout conflit avec les services de NextCloud, on modifie le port permettant l'accès à l'interface web de RaspAP. On va dans le menu Système, dans l'onglet Avancé et on entre le port 8080.


![https://hashe.tech/lutim/qThjX0Fv/6j48ZKUj.png](https://hashe.tech/lutim/qThjX0Fv/6j48ZKUj.png)
On redémarre le Raspberry

Enjoy Martine a enfin son nuage dans sa framboise.

### Utilisation 

Pour accéder au Nextcloud, il suffit de se connecter au hotspot et de taper l'adresse suivante: https://10.3.141.1

Pour accéder au panneau de configuration du NextCloud on rentre l'adresse suivante: https://10.3.141.1:4443

pour accéder au panneau de configuration de raspAP on entre l'adresse suivante:
http://10.3.141.1:8080



## Conclusion

Ce guide permet d'installer NextCloud et de partager des fichiers dans un réseau indépendant. 

