## Explication
Les fichiers de configuration sont les suivants : 
      users.conf : les différents utilisateurs y sont configuré
      extension.conf : tout le plan d'appel (ou DialPlan) y est detaillé
      sip.conf : décrit l'organisation des canaux SIP


## Installation

Pour l'installation de la voip, la première étape est de monter un container ubuntu. Ensuite nous avons suivi le tutorial suivant afin d'installer le service asterisk : 
https://doc.ubuntu-fr.org/asterisk

Les fichiers de configurations ont été modifié afin de suivre le plan d'appel suivant : 

![](https://image.ibb.co/cY1EiT/Capture.jpg)


## Utilisation
### Ajout d'un utilisateur
L'ajout d'un utilisateur se fait dans le fichier users.conf. Il faut suivre le modèle suivant : 

``` [IDNum](default_template)
fullname = Prenom Nom
username = username
secret = motdepasse
mailbox = MailBox_Number
context = Contexte ```




## Problèmes rencontré