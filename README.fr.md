# Laboratoire d’expérimentation de la solution SIEM ‘Wazuh’

## Sommaire :

### [0. Introduction](#0-Introduction)
#### [0.1 Contexte](#01-Contexte)
#### [0.2 Description du lab](#02-Description-du-lab)
### [1. Installation du lab](#1-Installation-du-lab)
#### [1.1 Installation de Proxmox sous VMWare](#11-Installation-de-Proxmox-sous-VMWare)
#### [1.2 Installation des VMs du lab](#inst-vm-lab)
##### [1.2.1 Installation de la VM « Wazuh-lab »](#installation-vm-wazuh-lab)
##### [1.2.2 Installation de Wazuh manager](#122-wazuh-manager-installation)
##### [1.2.3 Déploiement d'un nouvel agent wazuh](#123-agent-deployment)
### [2. simulation d’une attaque par force brute SSH](#sim-ssh-bruteforce)
### [3. Honeynet](#honeynet)



<br><br><br><br><br><br><br>



## 0. Introduction

### 0.1 Contexte

Toutes les infrastructures informatiques sont vulnérables et cela est
d’autant plus vrai aujourd’hui à l’ère de la cybersécurité par AI.

Une équipe chargée de la sécurité d’une infrastructure devrait utiliser
des outils adaptés pour la surveiller et automatiser les actions à
effectuer en cas d’accès non autorisé sur tout ou partie du SI.
Ce sont précisément les besoins auxquels répondent les SIEM et les XDR.

SIEM : Security Information and Event Management
=\> C’est un outil qui regroupe et analyse les alertes
provenant de plusieurs systèmes afin de détecter les menaces.
A travers son dashboard, Wazuh nous permet de voir les évènements de
sécurité, les dernières menaces, et leur gravité.

XDR : eXtended Detection and Response
=\> En plus de regrouper des données d'analyse de la sécurité de plusieurs systèmes, 
cet outil unifie et corrèle ces données pour réaliser des historiques d'attaques.
Celui-ci permet aussi d'automatiser les réponses à apporter aux menaces.

Ce document explique le fonctionnement Wazuh qui est à la fois un SIEM
et un XDR, à travers plusieures simulations en environnement de test.
Je m’appuie sur cette documentation pour la mise en place de ce lab :
<https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html>

Précision importante : Scanner ou attaquer une machine sans autorisation
est un délit (article 323-1 du Code pénal). Dans mon lab, seules les
machines virtuelles du réseau interne et donc isolées d’internet sont
attaquées. L’objectif de ce lab n’est pas simplement de réussir une
intrusion sur des machines, mais de comprendre pour quelles raisons
celle-ci a pu réussir, et de mettre en place des moyens efficaces de
s’en prévenir et d’y répondre.

## 0.2 Description du lab

Dans un premier temps, ce document montre une grande partie de
l’installation des machines virtuelles, mais ne couvre toutefois pas
celle des serveurs ubuntu et windows.

Une fois que la partie construction du lab est réalisée, de nombreux
scénarios d’attaques seront explorés à commencer par une attaque par
force brute SSH.

## 1. Installation du lab

### 1.1 Installation de Proxmox sous VMWare

J’ai choisi d’utiliser VMWare comme première couche de virtualisation,
pour plusieures raisons :

\- Tout d’abord matérielles : Utiliser mon PC est plus pratique que
d’utiliser des machines physiques distinctes.
\- Ensuite cela permet de n’utiliser qu’une seule carte réseau en NAT
avec un seul switch virtuel («Vmnet8» propre à VMWare), au lieu de deux
cartes réseau en NAT et « réseau interne ».
Avec VirtualBox, le NAT étant invisible pour le PC dans ce deuxième
logiciel.
\- Enfin pour des raisons de performances : Sous Windows avec
VirtualBox, plusieurs plantages de ma vm proxmox ont eu lieu à cause de
l’inefficacité de ce logiciel pour la virtualisation imbriquée.
Avec VMWare en revanche, des bugs existent sûrement mais sont moins
fréquents.

Voici les parametres choisis pour ma VM Proxmox:

<img src="assets/Pictures/100000010000015500000102BAE5E614.png"
style="width:7.121cm;height:4.983cm" />

Il faut égallement veiller à ce que la virtualisation imbriquée soit
activée. Celle-ci est nécessaire pour le bon fonctionnement des Vms dans
proxmox, lui-même dans Vmware :

<img src="assets/Pictures/1000000100000122000000584B6632D7.png"
style="width:7.673cm;height:2.328cm" />


### 1.1.1Configuration réseau de Proxmox

**Contenu de /etc/network/interfaces** :

```bash
auto lo
iface lo inet loopback
iface ens33 inet manual

auto vmbr0
iface vmbr0 inet static
    address 192.168.119.10/24
    gateway 192.168.119.2
    bridge-ports ens33
    bridge-stp off
    bridge-fd 0

auto vmbr1
iface vmbr1 inet static
    address 10.10.10.1/24
    bridge-ports none
    bridge-stp off
    bridge-fd 0
    post-up echo 1 \> /proc/sys/net/ipv4/ip_forward
    post-up iptables -t nat -A POSTROUTING -s 10.10.10.0/24 -o vmbr0 -j MASQUERADE
    post-up iptables -A FORWARD -i vmbr1 -o vmbr0 -j ACCEPT
    post-up iptables -A FORWARD -i vmbr0 -o vmbr1 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
    post-down iptables -t nat -D POSTROUTING -s 10.10.10.0/24 -o vmbr0 -j MASQUERADE
    post-down iptables -D FORWARD -i vmbr1 -o vmbr0 -j ACCEPT
    post-down iptables -D FORWARD -i vmbr0 -o vmbr1 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
```

<img src="assets/Pictures/10000001000002B60000038CD8C731E4.png"
style="width:10.742cm;height:14.84cm" />

1\. Modifier /etc/network/interfaces →paramètres réseau                         <br>
2\. Modifier /etc/hosts →pour la résolution correcte des noms de domaine        <br>
3\. Lancer ifreload -a →pour appliquer la configuration réseau                  <br>

<img src="assets/Pictures/10000001000003F9000001B6035112D4.png"
style="width:14.732cm;height:6.343cm" />

Il faut veiller à editer le fichier local de résolution de noms
/etc/hosts en mettant à jour avec la bonne @IP :

<img src="assets/Pictures/10000001000002FA00000133148550A5.png"
style="width:14.131cm;height:1.566cm" />

Dans la suite du lab je désactiverai les règles iptables dans
/etc/network/interfaces afin que les Vms du réseau vmbr1 soient isolées
d’internet.

post-up et post-down sont les directives lancées après le démarrage
et l’extinction d’une interface.

```bash
post-up iptables -A -t nat -s 192.168.119.0/24 -o vmbr0
```
<a id="inst-vm-lab"></a>
### 1.2 Installation des Vms du lab

Sous Proxmox, 4 machines virtuelles sont à créer. Toutes sont dans le
réseau **vmbr1**

|                  |                         |                 |         |
|------------------|-------------------------|-----------------|---------|
| **Machine**      | **Version OS**          | **RAM**         | **CPU** |
| Win-srv-cible    | Windows serveur 2019    | 4Go **minimum** | 1       |
| Wazuh-lab        | Ubuntu desktop 26.4     | 8Go **minimum** | **4**   |
| vm-attaquant     | Kali linux              | 4Go             | 1       |
| ubuntu-srv-cible | Ubuntu live server 24.4 | 4Go             | 1       |

J’ai mentionné une « vm-attaquant » parmis les Vms, bien que celle-ci
puisse fonctionner depuis l’exterieur de **vmbr1**.

<a id="installation-vm-wazuh-lab"></a>
### 1.2.1 Installation de la VM « Wazuh-lab »

Depuis l’interface de gestion sur un navigateur web avec l’url
192.168.119.10:8006, on charge le disque iso de la vm Ubuntu que l’on va utiliser.

Importation dans le stockage local(pve) du disque iso d’Ubuntu desktop <br>
<img src="assets/Pictures/10000001000001C80000016A3F63BBC1.png" />
Configuration minimale recommandée pour installer Wazuh :

<br><br>

***<img src="assets/Pictures/10000001000001110000004629AD41A9.png"
style="width:7.223cm;height:1.852cm" /><img src="assets/Pictures/100000010000015A0000005A83EEBCBA.png"
style="width:7.689cm;height:2cm" /><img src="assets/Pictures/1000000100000188000000548E995465.png"
style="width:8.927cm;height:1.914cm" />***


A la fin de l’importation, un message indique que tout s’est bien
déroulé.
Le disque iso est sur le stockage **local**, et nous utilisons ce disque
pour la création de la vm sur le stockage **local-lvm**. Ce dernier
espace de stockage sera utilisé par toutes les Vms de mon lab.

A partir de ce disque nous créons une vm Ubuntu avec 120Go de stockage,
8Go de RAM et 4vCPU Il s’agit de la configuration minimale recommandée
par Wazuh pour un stockage de données d’analyse pendant 90 jours.

<img src="assets/Pictures/1000000100000325000001FE3235FF69.png"
style="width:17cm;height:10.77cm" />

Les versions supportées pour l’installation de Wazuh sont les suivantes
:

<img src="assets/Pictures/10000001000002CF000001584F8FD2B5.png"
style="width:17cm;height:8.132cm" />

J’ai pour ma part choisi une version desktop 26.04 LTS de Ubuntu afin de
tester sa compatibilité effective dans mon lab.

<img src="assets/Pictures/100000010000077F000003A5559A321A.png"
style="width:5.031cm;height:3.085cm" />

<img src="assets/Pictures/1000000100000592000002C60546FF39.png"
style="width:8.751cm;height:4.357cm" />

Une fois l’installation terminée, Je vérifie la configuration réseau :

<img src="assets/Pictures/10000001000003450000017CC830902F.png"
style="width:13.42cm;height:1.476cm" />

Et je constate que ma machine a reçu une adresse APIPA.

Je change cela dans le fichier de configuration du réseau de la machine
**/etc/netplan**

L’adresse du serveur de noms est locale à vmware:  192.168.119.2
Contenu du fichier /etc/netplan

```bash

    network:
      version: 2
      renderer: NetworkManager
      ethernets:
        ens18:
          dhcp4: false
          addresses: [10.10.10.10/24]
          routes:
            - to: default
              via: 10.10.10.1
          nameservers:
            addresses: [192.168.119.2, 1.1.1.1]

```


Il est nécessaire d’appliquer cette configuration avec **sudo netplan
apply**

**ip a**affiche la configuration réseau de notre vm ubuntu :

<img src="assets/Pictures/10000001000003540000013467FB98A6.png"
style="width:17cm;height:6.144cm" />

Je lance un ping pour vérifier et si celui-ci fonctionne, alors je met à
jour mon système avec **sudo apt update && sudo apt upgrade**

Une fois cela fait, on passe à l’installation de Wazuh.

<a id="122-wazuh-manager-installation"></a>
### 1.2.2 Installation de Wazuh sur la vm

La commande affiché sur le site de Wazuh pour une installation
tout-en-un est celle-ci :

```bash
    curl -sO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh && sudo bash ./wazuh-install-5.0.0.sh -a -id
```

<img src="assets/Pictures/10000001000004C00000017F4B1817AC.png"
style="width:17cm;height:5.353cm" />

A la fin de l’installation, les informations de connexion sont
affichées :

<img src="assets/Pictures/100000010000025C0000004778CA269B.png"
style="width:15.983cm;height:1.879cm" />se connecter sur l’interface
avec **admin:mot\_de\_passe\_affiché**

Le naviguateur affiche un avertissement concernant le certificat, car
celui-ci est auto-signé par Wazuh. On doit quand même l’accepter pour
travailler avec cet outil.

Dans les anciennes versions de Wazuh (4.x et antérieur), l’installation
ajoutait le dépôt Wazuh aux sources. Pour ces versions on le désactive
pour éviter des mises à jour accidentelles qui pourraient casser un lab
de test. On utilise dans ce cas la commande suivante :

```bash
    sudo sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list && sudo apt update
```

on vérifie que les trois services de wazuh sont lancés avec la commande
:
```bash
sudo systemctl status wazuh-indexer wazuh-manager wazuh-dashboard –no-pager
```
Le résultat devrait afficher l’état active running pour les trois services.

J’utilise fstrim qui supprime les blocs inutilisés sur tous les systèmes de fichier montés avant de prendre un snapshot de ma VM que je nomme wazuh_ok . 
Pour ce faire, je lance depuis l’invite de commandes du pve la commande suivante :
```bash
qm snapshot 100 wazuh_ok ‘wazuh installe, sans agents’
```

Le commandes suivantes servent à la gestion des snapshots et peuvent nous être utiles à tout moment :
```
qm listsnapshot <vmid>
qm rollback <vmid> wazuh_ok       # revient à cet état
qm delsnapshot <vmid> wazuh_ok    # supprime le snapshot
```

L’installation des autres machines virtuelles du lab n’est pas documentée ici. 
Cependant la procédure est la même: <br> 
1 importation du fichier disque iso, <br>
2 installation du système à partir du fichier disque iso.  <br> 
3. Configuration des paramètres réseau. Se référer à la première partie pour un exemple.

<a id="123-agent-deployment"></a>
### 1.2.3 Déploiment d’un nouvel agent sur les machines cibles

La procédure de de déploiement d’un nouvel agent est très bien décrite sur le site de Wzuh dont voici une capture d’écran :

<img src="https://documentation.wazuh.com/current/_images/deploy-new-agent-from-ui-options1.png" />

Cette commande est à copier+coller+executer dans la console de la machine pour laquelle on souhaite surveiller l’activité. 
Je me suis connecté aux consoles des machines cibles au moyen de SSH pour facilement y coller la commande.

Un agent est un service lancé sur l’appareil que l’on veut surveiller et qui envoi au serveur Wazuh des informations sur des configurations modifiées, ou des tentatives de connexion.

Je me connecte sur la machine ubuntu-srv-cible en ssh depuis le manager wazuh.
Je colle ensuite la commande complète d’installation de l’agent wazuh pour systeme deb amd 64.

<img width="1211" height="190" alt="image" src="https://github.com/user-attachments/assets/54e00eaa-4594-4dc3-b9a9-b62187aa044b" />

Depuis mon ubuntu-srv-cible, je vérifie la présence de l’agent avec la commande suivante : 
```bash
systemctl status wazuh-agent.service
```
<img src="assets/Pictures/100000010000041A000001F79BC6C79D.png" />

Je remarque que l’agent est désactivé, donc je lance les trois commandes suivantes dans l’ordre :

```bash
sudo systemctl daemon reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

et je vérifie une nouvelle fois : 
```bash
sudo systemctl status wazuh-agent
```
Le statut devrait maintenant être enabled, enabled, active


1.2.4 Installation de la VM win-srv-cible

Lors de l’étape de l’installation du pilote, aucun pilote de périphérique n’est présent, voici en images les étapes pour résoudre ce problème et continuer normalement l’installation de Windows Serveur :

<img src="assets\Pictures\10000000000002B500000205EAECAECE.png" /><br>
<img src="assets\Pictures\100000000000029E000001F8A4FA444E.png" /><br>
<img src="assets\Pictures\100000000000029A000001FB7EEB83D2.png" /><br>
<img src="assets\Pictures\100000000000029C000001EFC9290990.png" /><br>

L’étape de configuration du réseau n’est pas montrée.

Une fois ma VM win-srv-cible prête, je m’y connecte en ssh depuis la VM wazuh-lab afin d’y installer l’agent wazuh en collant la commande correspondante.

<img src="assets\Pictures\10000001000003EB0000012027358332.png" />

    
Pour activer l’agent : 
<img width="444" height="103" alt="image" src="assets/Pictures/agent_activation_on_win-srv_vm.png" />


Dans le manager Wazuh, les 2 agents sont affichés.
<img src="assets\Pictures\10000001000003CC000000C1510AB897.png" />

La machine attaquante est une kali linux qui n’a pas forcément besoin de se situer sur le réseau interne vmbr1. Je l’ai donc placé sur le réseau vmbr0, et ai ajouté une route vers le réseau 10.10.10.0/24 via 192.168.119.10 .

A l’issue de cette partie 1, nous avons un lab prêt à être utilisé pour plusieurs scénarios listés sur le site de Wazuh. 
<img src="assets/Pictures/10000001000005140000007844B2EAFA.png" />

<a id="sim-ssh-bruteforce"></a>
### 2. Simulation d’une attaque par force brute SSH

Oublier de désactiver l’authentification par mot de passe SSH ouvre la porte à des attaquants sur un système d’informations et leur permet de lancer une attaque via SSH par « force brute ». Dans ce type d’attaque, l’acteur de menace essaie en peu de temps de nombreuses combinaisons pour tenter de se connecter à la machine cible.
Aujourd’hui, il suffit de lire les fichiers de journal d’un serveur pour se rendre compte des nombreuses tentatives d’accès via SSH, la plupart du temps par des bots malveillants.


### 2.1 Mise en place du lab

Le lien que nous allons suivre pour tester ce scénario est le suivant :
```
https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html
``` 
Sur la machine de l’attaquant, une verification est nécessaire pour savoir si les protocols rdp et ssh sont supportés.


#### 2.1.1 Configuration de la machine attaquante

<img src="assets\Pictures\10000001000002A9000000A28C860E98.png" />

Si RDP est absent de la liste, on le configure avec freeRDP.
On créé une liste de 10 mots de passe incorrects dans le fichier poc-passwords.txt que l’on place dans le home de l’utilisateur.

<img src="assets\Pictures\10000001000002FD000001402F5C5C54.png" />

#### 2.1.2 Configuration du serveur Ubuntu

Sur les serveurs srv-ubuntu-cible, on lance la commande suivante qui permet de vérifier l’activation ou non de l’authentification par mot de passe ssh : 
sudo sshd -T | grep -i passwordauthentication
L’option -T affiche toute la configuration actuelle du service sshd.
Grep avec l’option -i recherche sans sensibilité à la casse la ligne qui contient la chaine passwordauthentication 

Si la sortie de cette commande est passwordauthentication no , alors, pour que notre experimentation fonctionne, on l’active avec les commandes suivantes : 
```bash
echo "PasswordAuthentication yes" | sudo tee /etc/ssh/sshd_config.d/01-poc-password-auth.conf
sudo systemctl reload ssh
```

Si comme dans mon cas, vous rencontrez une erreur de premissions sur le repertoire /run/sshd ,
les commandes suivantes peuvent vous aider :
```bash
sudo install -d -m 0755 -o root -g root /run/sshd 
sudo sshd -t 
sudo sshd -T | grep -i passwordauthentication
```

<img src="assets\Pictures\100000010000028A000000266CB39499.png" />

Ce paramètre était déjà activé puisque je m’étais connecté en ssh à mon serveur ubuntu lorsque j’y avait chargé l’agent wazuh.


#### 2.1.3 Configuration du serveur Windows 2022

Sur Windows, la configuration est la suivante:
```PS
notepad "$env:ProgramData\ssh\sshd_config"  
```
qui ouvre le fichier de configuration sshd avec le notepad, puis
Mettre la ligne coresspondante à la valeur yes: <br>
``PasswordAuthentication yes``

<img src="assets\Pictures\10000001000001F4000000570A1D3FBA.png" /><br>
<img src="assets\Pictures\100000010000039D00000073B47080D4.png" />

Avec les droits administrateur, on lance les commandelet suivantes : <br>
```PS
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```
La première commande place le fichier registre  fDenyTSConnections à la valeur 0, ce qui correspond à l’activation de RDP « Remote Desktop Protocol »
La seconde commande active dans le pare-feu windows, les règles du groupes «Remote Desktop »

<img src="assets\Pictures\10000000000002230000005270531AEC.png" />

La valeur de la sous-catégorie est « Succes and Failure », ce qui nous permet d’auditer les tentatives de connexion réussies et celles qui ont échouées. L’agent wazuh lit le canal des évènements de Sécurité par défaut.
Si celle-ci est à « Success » seulement, alors on met la bonne valeur grâce à cette commande :
```PS
auditpol /set /subcategory:"Logon" /failure:enable
```
Auditpol est un outil en lignes de commandes integré à Windows qui permet de consulter et gérer la stratégie d’audit de sécurité. Cette stratégie détermine quels évènements Windows enregistre dans le journal de Sécurité.


#### 2.1.4 Configuration de la machine wazuh-lab

L’observeur de Wazuh se lance toutes les minutes.

Celui-ci regroupe les « findings » des tentatives de connexion des 5
dernières minutes par agent et par adresse IP source. Chaque groupe avec
huit « findings » ou plus, fait remonter une alerte.

1.  Il faut se rendre dans **Explore** \> **Alerting**, séléctionner
    l’onglet **Monitors**, et cliquer sur **Create monitor**.
2.  Remplir les champs suivants :

<img src="assets/Pictures/1000000100000261000001B148F9D9F7.png"
style="width:13.476cm;height:9.581cm" />

3.  Dans la section **Query**, remplacer le contenu de **Define
    extraction query** avec le query suivant. Il faut le coller plutôt
    que de l’écrire, parce que l’éditeur ferme les accolades
    automatiquement.

```json
{
  "size": 0,
  "query": {
    "bool": {
      "filter": [
        {
          "term": {
            "event.action": "authentication-failure"
          }
        },
        {
          "range": {
            "@timestamp": {
              "gte": "{{period_end}}||-5m",
              "lte": "{{period_end}}",
              "format": "epoch_millis"
            }
          }
        }
      ]
    }
  },
  "aggregations": {
    "by_source": {
      "composite": {
        "sources": [
          {
            "agent": {
              "terms": {
                "field": "wazuh.agent.name"
              }
            }
          },
          {
            "source_ip": {
              "terms": {
                "field": "source.ip"
              }
            }
          }
        ]
      }
    }
  }
}
```

4.  Dans la section « Triggers », on clique sur Add Trigger et on
    remplit les champs avec les valeurs suivantes :
<img src="assets/Pictures/1000000100000280000000C5545FCDF4.png" style="width:16.249cm;height:5.001cm" />
    
5.  On remplace le contenu de **Trigger condition** avec la condition suivante :


```json

    {
      "buckets_path": {
        "failures": "_count"
      },
      "parent_bucket_path": "by_source",
      "script": {
        "source": "params.failures >= 8",
        "lang": "painless"
      }
    }
```

    Le seuil de détection est ``params.failures >= 8.`` Celui-ci compte les findings, pas les tentatives. 
    <br>
    Chaque mot de passe SSH erroné génère un finding, et chaque connexion SSH avec un utilisateur inconnu en ajoute d’avantage, donc les 10 tentatives de l’attaque génèrent environ 20 findings. 

6.  Cliquer sur **Create**

***Simulation de l’attaque***

On lance ces commandes depuis la machine attaquante. <br> 
Chacune essaie 10 mots de passe pour un utilisateur qui n’existe pas.

1\.On lance l’attaque contre ubuntu-srv-cible :
<br>
```bash
\$ hydra -l poc-attacker -P \~/poc-passwords.txt -t 4
ssh://\<UBUNTU_IP\>
```
<img src="assets/Pictures/10000001000004E7000000966F72CF21.png" />

Dans threat hunting, dans l’onglet findings, dix nouvelles entrées sont apparues dans le tableau :

<img src="assets/Pictures/threat-hunting_findings_ssh.png"/>

Les captures d’écran ci-dessus montrent bien que les alertes ciblant le serveur Windows sont remontées. 
En revanche, les logs ne mentionnent pas de tentatives d’accès ciblant le serveur Ubuntu. Je suis en train d’en chercher la cause.
