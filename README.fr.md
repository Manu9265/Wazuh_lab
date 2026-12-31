# Laboratoire d'expérimentation de la solution SIEM « Wazuh »

[English](README.md) | **Français**

> **Licence :** [GNU GPL v2.0 ou ultérieure](LICENSE) — Copyright © 2026 Manu9265 <br>
> Ce document s'appuie sur la [documentation Wazuh](https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html) (Copyright © 2015 Wazuh, Inc., GPLv2+), traduite et adaptée à un laboratoire Proxmox/VMware.

## Sommaire

- [0. Introduction](#0-Introduction)
    - [0.1 Contexte](#01-Contexte)
    - [0.2 Description du lab](#02-Description-du-lab)
- [1. Installation du lab](#1-Installation-du-lab)
    - [1.1 Installation de Proxmox sous VMware](#11-Installation-de-Proxmox-sous-VMWare)
    - [1.2 Installation des VM du lab](#inst-vm-lab)
        - [1.2.1 Installation de la VM « Wazuh-lab »](#installation-vm-wazuh-lab)
        - [1.2.2 Installation de Wazuh manager](#122-wazuh-manager-installation)
        - [1.2.3 Déploiement d'un nouvel agent Wazuh](#123-agent-deployment)
- [2. Simulation d'une attaque par force brute SSH](#sim-ssh-bruteforce)
- 3. Honeynet _(à venir)_

<br><br><br><br><br><br><br>

<a id="0-Introduction"></a>
## 0. Introduction

<a id="01-Contexte"></a>
### 0.1 Contexte

Toutes les infrastructures informatiques sont vulnérables, et cela est d'autant plus vrai aujourd'hui à l'ère de la cybersécurité assistée par IA.

Une équipe chargée de la sécurité d'une infrastructure devrait utiliser des outils adaptés pour la surveiller et automatiser les actions à effectuer en cas d'accès non autorisé sur tout ou partie du SI. Ce sont précisément les besoins auxquels répondent les SIEM et les XDR.

**SIEM : Security Information and Event Management**
=> C'est un outil qui regroupe et analyse les alertes provenant de plusieurs systèmes afin de détecter les menaces. À travers son dashboard, Wazuh nous permet de voir les événements de sécurité, les dernières menaces et leur gravité.

**XDR : eXtended Detection and Response**
=> En plus de regrouper des données d'analyse de la sécurité de plusieurs systèmes, cet outil unifie et corrèle ces données pour réaliser des historiques d'attaques. Il permet aussi d'automatiser les réponses à apporter aux menaces.

Ce document explique le fonctionnement de Wazuh, qui est à la fois un SIEM et un XDR, à travers plusieurs simulations en environnement de test. Ce document a été rédigé en grande partie grâce à la documentation officielle de Wazuh, sur laquelle je m'appuie pour la mise en place de ce lab :
<https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html>

Précision importante : scanner ou attaquer une machine sans autorisation est un délit (article 323-1 du Code pénal). Dans mon lab, seules les machines virtuelles du réseau interne, et donc isolées d'internet, sont attaquées. L'objectif de ce lab n'est pas simplement de réussir une intrusion sur des machines, mais de comprendre pour quelles raisons celle-ci a pu réussir, et de mettre en place des moyens efficaces de s'en prévenir et d'y répondre.

<a id="02-Description-du-lab"></a>
### 0.2 Description du lab

Dans un premier temps, ce document montre une grande partie de l'installation des machines virtuelles, mais ne couvre toutefois pas celle des serveurs Ubuntu et Windows.

Une fois que la partie construction du lab est réalisée, de nombreux scénarios d'attaques seront explorés, à commencer par une attaque par force brute SSH.

<a id="1-Installation-du-lab"></a>
## 1. Installation du lab

<a id="11-Installation-de-Proxmox-sous-VMWare"></a>
### 1.1 Installation de Proxmox sous VMware

J'ai choisi d'utiliser VMware comme première couche de virtualisation, pour plusieurs raisons :

- Tout d'abord matérielles : utiliser mon PC est plus pratique que d'utiliser des machines physiques distinctes.
- Ensuite, cela permet de n'utiliser qu'une seule carte réseau en NAT avec un seul switch virtuel (« VMnet8 », propre à VMware), au lieu de deux cartes réseau en NAT et « réseau interne ». En effet, le réseau NAT de VirtualBox n'est pas accessible depuis le PC hôte, ce qui imposait d'ajouter une seconde carte en « réseau interne » pour administrer la machine.
- Enfin, pour des raisons de performances : sous Windows avec VirtualBox, plusieurs plantages de ma VM Proxmox ont eu lieu à cause de l'inefficacité de ce logiciel pour la virtualisation imbriquée. Avec VMware en revanche, des bugs existent sûrement, mais sont moins fréquents.

Voici les paramètres choisis pour ma VM Proxmox :

<img src="assets/Pictures/100000010000015500000102BAE5E614.png" />

Il faut également veiller à ce que la virtualisation imbriquée soit activée. Celle-ci est nécessaire au bon fonctionnement des VM dans Proxmox, lui-même dans VMware :

<img src="assets/Pictures/1000000100000122000000584B6632D7.png" />

<a id="111-configuration-reseau-proxmox"></a>
### 1.1.1 Configuration réseau de Proxmox

**Contenu de `/etc/network/interfaces`** :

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
    post-up echo 1 > /proc/sys/net/ipv4/ip_forward
    post-up iptables -t nat -A POSTROUTING -s 10.10.10.0/24 -o vmbr0 -j MASQUERADE
    post-up iptables -A FORWARD -i vmbr1 -o vmbr0 -j ACCEPT
    post-up iptables -A FORWARD -i vmbr0 -o vmbr1 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
    post-down iptables -t nat -D POSTROUTING -s 10.10.10.0/24 -o vmbr0 -j MASQUERADE
    post-down iptables -D FORWARD -i vmbr1 -o vmbr0 -j ACCEPT
    post-down iptables -D FORWARD -i vmbr0 -o vmbr1 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
```

<img src="assets/Pictures/10000001000002B60000038CD8C731E4.png" />

1. Modifier `/etc/network/interfaces` → paramètres réseau
2. Modifier `/etc/hosts` → pour la résolution correcte des noms de domaine
3. Lancer `ifreload -a` → pour appliquer la configuration réseau

<img src="assets/Pictures/10000001000003F9000001B6035112D4.png" />

Il faut veiller à éditer le fichier local de résolution de noms `/etc/hosts` en le mettant à jour avec la bonne adresse IP :

<img src="assets/Pictures/10000001000002FA00000133148550A5.png" />

Dans la suite du lab, je désactiverai les règles iptables dans `/etc/network/interfaces` afin que les VM du réseau `vmbr1` soient isolées d'internet.

`post-up` et `post-down` sont les directives lancées après le démarrage et l'extinction d'une interface.

<a id="inst-vm-lab"></a>
### 1.2 Installation des VM du lab

Sous Proxmox, 4 machines virtuelles sont à créer. Toutes sont dans le réseau **`vmbr1`**.

| Machine          | Version OS               | RAM              | CPU   |
|------------------|--------------------------|------------------|-------|
| Win-srv-cible    | Windows Server 2022      | 4 Go **minimum** | 1     |
| Wazuh-lab        | Ubuntu Desktop 26.04     | 8 Go **minimum** | **4** |
| vm-attaquant     | Kali Linux               | 4 Go             | 1     |
| ubuntu-srv-cible | Ubuntu Live Server 24.04 | 4 Go             | 1     |

J'ai mentionné une « vm-attaquant » parmi les VM, bien que celle-ci puisse fonctionner depuis l'extérieur de **`vmbr1`**.

<a id="installation-vm-wazuh-lab"></a>
### 1.2.1 Installation de la VM « Wazuh-lab »

Depuis l'interface de gestion, sur un navigateur web à l'URL `192.168.119.10:8006`, on charge le disque ISO de la VM Ubuntu que l'on va utiliser.

Importation dans le stockage `local` (pve) du disque ISO d'Ubuntu Desktop :

<img src="assets/Pictures/10000001000001C80000016A3F63BBC1.png" />

Configuration minimale recommandée pour installer Wazuh :

<img src="assets/Pictures/10000001000001110000004629AD41A9.png" />
<img src="assets/Pictures/100000010000015A0000005A83EEBCBA.png" />
<img src="assets/Pictures/1000000100000188000000548E995465.png" />

À la fin de l'importation, un message indique que tout s'est bien déroulé. Le disque ISO est sur le stockage **`local`**, et nous utilisons ce disque pour la création de la VM sur le stockage **`local-lvm`**. Ce dernier espace de stockage sera utilisé par toutes les VM de mon lab.

À partir de ce disque, nous créons une VM Ubuntu avec 120 Go de stockage, 8 Go de RAM et 4 vCPU. Il s'agit de la configuration minimale recommandée par Wazuh pour un stockage des données d'analyse pendant 90 jours.

<img src="assets/Pictures/1000000100000325000001FE3235FF69.png" />

Les versions supportées pour l'installation de Wazuh sont les suivantes :

<img src="assets/Pictures/10000001000002CF000001584F8FD2B5.png" />

J'ai pour ma part choisi une version Desktop 26.04 LTS d'Ubuntu afin de tester sa compatibilité effective dans mon lab.

<img src="assets/Pictures/100000010000077F000003A5559A321A-copy.png" />

<img src="assets/Pictures/1000000100000592000002C60546FF39.png" />

Une fois l'installation terminée, je vérifie la configuration réseau :

<img src="assets/Pictures/10000001000003450000017CC830902F.png" />

Et je constate que ma machine a reçu une adresse APIPA.

Je change cela dans le fichier de configuration réseau de la machine, `/etc/netplan`.

L'adresse du serveur de noms est locale à VMware : `192.168.119.2`.

Contenu du fichier `/etc/netplan` :

```yaml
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

Il est nécessaire d'appliquer cette configuration avec `sudo netplan apply`.

`ip a` affiche la configuration réseau de notre VM Ubuntu :

<img src="assets/Pictures/10000001000003540000013467FB98A6.png" />

Je lance un ping pour vérifier et, si celui-ci fonctionne, alors je mets à jour mon système avec `sudo apt update && sudo apt upgrade`.

Une fois cela fait, on passe à l'installation de Wazuh.

<a id="122-wazuh-manager-installation"></a>
### 1.2.2 Installation de Wazuh sur la VM

La commande affichée sur le site de Wazuh pour une installation tout-en-un est celle-ci :

```bash
curl -sO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh && sudo bash ./wazuh-install-5.0.0.sh -a -id
```

<img src="assets/Pictures/10000001000004C00000017F4B1817AC.png" />

À la fin de l'installation, les informations de connexion sont affichées :

<img src="assets/Pictures/100000010000025C0000004778CA269B.png" />

Se connecter sur l'interface avec `admin:mot_de_passe_affiché`.

Le navigateur affiche un avertissement concernant le certificat, car celui-ci est auto-signé par Wazuh. On doit quand même l'accepter pour travailler avec cet outil.

Dans les anciennes versions de Wazuh (4.x et antérieures), l'installation ajoutait le dépôt Wazuh aux sources. Pour ces versions, on le désactive pour éviter des mises à jour accidentelles qui pourraient casser un lab de test. On utilise dans ce cas la commande suivante :

```bash
sudo sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list && sudo apt update
```

On vérifie que les trois services de Wazuh sont lancés avec la commande :

```bash
sudo systemctl status wazuh-indexer wazuh-manager wazuh-dashboard --no-pager
```

Le résultat devrait afficher l'état « active (running) » pour les trois services.

J'utilise `fstrim`, qui supprime les blocs inutilisés sur tous les systèmes de fichiers montés, avant de prendre un snapshot de ma VM que je nomme `wazuh_ok`. Pour ce faire, je lance depuis l'invite de commandes du pve la commande suivante :

```bash
qm snapshot 100 wazuh_ok --description 'wazuh installe, sans agents'
```

Les commandes suivantes servent à la gestion des snapshots et peuvent nous être utiles à tout moment :

```bash
qm listsnapshot <vmid>
qm rollback <vmid> wazuh_ok       # revient à cet état
qm delsnapshot <vmid> wazuh_ok    # supprime le snapshot
```

L'installation des autres machines virtuelles du lab n'est pas documentée ici. Cependant, la procédure est la même :
1. Importation du fichier ISO.
2. Installation du système à partir du fichier ISO.
3. Configuration des paramètres réseau. Se référer à la première partie pour un exemple.

<a id="123-agent-deployment"></a>
### 1.2.3 Déploiement d'un nouvel agent sur les machines cibles

La procédure de déploiement d'un nouvel agent est très bien décrite sur le site de Wazuh, dont voici une capture d'écran :

<img src="assets/Pictures/deploy-new-agent-from-ui-options1.png" />

Cette commande est à copier-coller puis exécuter dans la console de la machine dont on souhaite surveiller l'activité. Je me suis connecté aux consoles des machines cibles au moyen de SSH pour y coller facilement la commande.

Un agent est un service lancé sur l'appareil que l'on veut surveiller et qui envoie au serveur Wazuh des informations sur des configurations modifiées ou des tentatives de connexion.

Je me connecte sur la machine ubuntu-srv-cible en SSH depuis le manager Wazuh. Je colle ensuite la commande complète d'installation de l'agent Wazuh pour système deb amd64.

<img alt="image" src="assets/Pictures/100000000000007400000012D3CCEECC.png" />

Depuis mon ubuntu-srv-cible, je vérifie la présence de l'agent avec la commande suivante :

```bash
systemctl status wazuh-agent.service
```

<img src="assets/Pictures/100000010000041A000001F79BC6C79D.png" />

Je remarque que l'agent est désactivé, donc je lance les trois commandes suivantes dans l'ordre :

```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

Et je vérifie une nouvelle fois :

```bash
sudo systemctl status wazuh-agent
```

Le statut devrait maintenant être « enabled » et « active (running) ».

<a id="124-win-srv-cible"></a>
#### 1.2.4 Installation de la VM win-srv-cible

Lors de l'étape de l'installation du pilote, aucun pilote de périphérique n'est présent. Voici en images les étapes pour résoudre ce problème et continuer normalement l'installation de Windows Server :

<img src="assets/Pictures/10000000000002B500000205EAECAECE.png" />
<img src="assets/Pictures/100000000000029E000001F8A4FA444E.png" />
<img src="assets/Pictures/100000000000029A000001FB7EEB83D2.png" />
<img src="assets/Pictures/100000000000029C000001EFC9290990.png" />

L'étape de configuration du réseau n'est pas montrée.

Une fois ma VM win-srv-cible prête, je m'y connecte en SSH depuis la VM wazuh-lab afin d'y installer l'agent Wazuh en collant la commande correspondante.

<img src="assets/Pictures/10000001000003EB0000012027358332.png" />

Pour activer l'agent :

<img alt="image" src="assets/Pictures/agent_activation_on_win-srv_vm.png" />

Dans le manager Wazuh, les 2 agents sont affichés.

<img src="assets/Pictures/10000001000003CC000000C1510AB897.png" />

La machine attaquante est une Kali Linux qui n'a pas forcément besoin de se situer sur le réseau interne `vmbr1`. Je l'ai donc placée sur le réseau `vmbr0`, et ai ajouté une route vers le réseau 10.10.10.0/24 via 192.168.119.10.

À l'issue de cette partie 1, nous avons un lab prêt à être utilisé pour plusieurs scénarios listés sur le site de Wazuh.

<img src="assets/Pictures/10000001000005140000007844B2EAFA.png" />

<a id="sim-ssh-bruteforce"></a>
### 2. Simulation d'une attaque par force brute SSH

Oublier de désactiver l'authentification par mot de passe SSH ouvre la porte à des attaquants sur un système d'information et leur permet de lancer une attaque SSH par « force brute ». Dans ce type d'attaque, l'acteur de menace essaie en peu de temps de nombreuses combinaisons pour tenter de se connecter à la machine cible. Aujourd'hui, il suffit de lire les fichiers de journal d'un serveur pour se rendre compte des nombreuses tentatives d'accès via SSH, la plupart du temps par des bots malveillants.

### 2.1 Mise en place du lab

Le lien que nous allons suivre pour tester ce scénario est le suivant :
<https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html>

Sur la machine de l'attaquant, une vérification est nécessaire pour savoir si les protocoles RDP et SSH sont supportés.

#### 2.1.1 Configuration de la machine attaquante

<img src="assets/Pictures/10000001000002A9000000A28C860E98.png" />

Si RDP est absent de la liste, on le configure avec FreeRDP. On crée une liste de 10 mots de passe incorrects dans le fichier `poc-passwords.txt`, que l'on place dans le home de l'utilisateur.

<img src="assets/Pictures/10000001000002FD000001402F5C5C54.png" />

#### 2.1.2 Configuration du serveur Ubuntu

Sur le serveur ubuntu-srv-cible, on lance la commande suivante, qui permet de vérifier l'activation ou non de l'authentification par mot de passe SSH :

```bash
sudo sshd -T | grep -i passwordauthentication
```

L'option `-T` affiche toute la configuration actuelle du service `sshd`. `grep`, avec l'option `-i`, recherche sans sensibilité à la casse la ligne qui contient la chaîne `passwordauthentication`.

Si la sortie de cette commande est `passwordauthentication no`, alors, pour que notre expérimentation fonctionne, on l'active avec les commandes suivantes :

```bash
echo "PasswordAuthentication yes" | sudo tee /etc/ssh/sshd_config.d/01-poc-password-auth.conf
sudo systemctl reload ssh
```

Si, comme dans mon cas, vous rencontrez une erreur de permissions sur le répertoire `/run/sshd`, les commandes suivantes peuvent vous aider :

```bash
sudo install -d -m 0755 -o root -g root /run/sshd
sudo sshd -t
sudo sshd -T | grep -i passwordauthentication
```

<img src="assets/Pictures/100000010000028A000000266CB39499.png" />

Ce paramètre était déjà activé, puisque je m'étais connecté en SSH à mon serveur Ubuntu lorsque j'y avais chargé l'agent Wazuh.

#### 2.1.3 Configuration du serveur Windows 2022

Sur Windows, la configuration est la suivante :

```powershell
notepad "$env:ProgramData\ssh\sshd_config"
```

Cette commande ouvre le fichier de configuration `sshd` avec le Bloc-notes. Il faut ensuite mettre la ligne correspondante à la valeur `yes` :

`PasswordAuthentication yes`

<img src="assets/Pictures/10000001000001F4000000570A1D3FBA.png" />
<img src="assets/Pictures/100000010000039D00000073B47080D4.png" />

Avec les droits administrateur, on lance les cmdlets suivantes :

```powershell
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name fDenyTSConnections -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

La première commande place la clé de registre `fDenyTSConnections` à la valeur 0, ce qui correspond à l'activation de RDP (« Remote Desktop Protocol »). La seconde commande active, dans le pare-feu Windows, les règles du groupe « Remote Desktop ».

<img src="assets/Pictures/10000000000002230000005270531AEC.png" />

La valeur de la sous-catégorie est « Success and Failure », ce qui nous permet d'auditer les tentatives de connexion réussies et celles qui ont échoué. L'agent Wazuh lit le canal des événements de Sécurité par défaut. Si celle-ci est à « Success » seulement, alors on met la bonne valeur grâce à cette commande :

```powershell
auditpol /set /subcategory:"Logon" /failure:enable
```

`auditpol` est un outil en ligne de commande intégré à Windows qui permet de consulter et gérer la stratégie d'audit de sécurité. Cette stratégie détermine quels événements Windows enregistre dans le journal de Sécurité.

#### 2.1.4 Configuration de la machine wazuh-lab

Le moniteur de Wazuh se lance toutes les minutes. Celui-ci regroupe les « findings » des tentatives de connexion des 5 dernières minutes, par agent et par adresse IP source. Chaque groupe comptant huit « findings » ou plus fait remonter une alerte.

1. Il faut se rendre dans **Explore** > **Alerting**, sélectionner l'onglet **Monitors**, et cliquer sur **Create monitor**.
2. Remplir les champs suivants :

<img src="assets/Pictures/1000000100000261000001B148F9D9F7.png" />

3. Dans la section **Query**, remplacer le contenu de **Define extraction query** par la requête suivante. Il faut la coller plutôt que de l'écrire, parce que l'éditeur ferme les accolades automatiquement.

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

4. Dans la section **Triggers**, on clique sur **Add Trigger** et on remplit les champs avec les valeurs suivantes :

<img src="assets/Pictures/1000000100000280000000C5545FCDF4.png" />

5. On remplace le contenu de **Trigger condition** par la condition suivante :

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

Le seuil de détection est `params.failures >= 8`. Celui-ci compte les findings, pas les tentatives. Chaque mot de passe SSH erroné génère un finding, et chaque connexion SSH avec un utilisateur inconnu en ajoute davantage ; les 10 tentatives de l'attaque génèrent donc environ 20 findings.

6. Cliquer sur **Create**.

**Simulation de l'attaque**

On lance ces commandes depuis la machine attaquante. Chacune essaie 10 mots de passe pour un utilisateur qui n'existe pas.

1. On lance l'attaque contre ubuntu-srv-cible :

```bash
hydra -l poc-attacker -P ~/poc-passwords.txt -t 4 ssh://<UBUNTU_IP>
```

<img src="assets/Pictures/10000001000004E7000000966F72CF21.png" />

Dans Threat Hunting, dans l'onglet Findings, dix nouvelles entrées sont apparues dans le tableau :

<img src="assets/Pictures/threat-hunting_findings_ssh.png" />

Les captures d'écran ci-dessus montrent bien que les alertes ciblant le serveur Windows sont remontées. En revanche, dans un premier temps, les logs ne mentionnaient aucune tentative d'accès ciblant le serveur Ubuntu.

La cause en était que le service SSH n'écoutait pas sur la machine ubuntu-srv-cible : une tentative de connexion manuelle depuis la machine attaquante (`ssh faux_user@<UBUNTU_IP>`) renvoyait « Connection refused ». Comme aucune connexion n'aboutissait, aucun échec d'authentification n'était enregistré dans le journal, et Wazuh n'avait donc rien à détecter. Après avoir installé, démarré et activé le service SSH sur la cible (`sudo systemctl enable --now ssh`), puis vérifié qu'il écoutait bien sur le port 22 (`sudo ss -tlnp | grep :22`), j'ai relancé l'attaque : les tentatives ont alors été correctement journalisées, puis détectées par Wazuh.

## Licence

Copyright © 2026 Manu9265

Cette documentation est libre : vous pouvez la redistribuer et/ou la modifier selon les termes de la Licence Publique Générale GNU (GNU GPL) publiée par la Free Software Foundation, soit la version 2 de la licence, soit (à votre choix) toute version ultérieure. Elle est distribuée dans l'espoir d'être utile, mais **SANS AUCUNE GARANTIE**, ni explicite ni implicite. Voir le fichier [LICENSE](LICENSE) ou <https://www.gnu.org/licenses/> pour le texte complet.

Ce document adapte en français, pour un laboratoire Proxmox/VMware, la documentation Wazuh « Detecting a brute-force attack » :
Œuvre originale Copyright © 2015 Wazuh, Inc. (GPLv2+), source <https://documentation.wazuh.com/current/proof-of-concept-guide/detect-brute-force-attack.html>.
Modifications par Manu9265 : traduction et adaptation au laboratoire.
