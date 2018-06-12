## Explication
Les fichiers de configuration sont les suivants :<br>
      - users.conf : les différents utilisateurs y sont configurés<br>
      - extension.conf : tout le plan d'appel (ou DialPlan) y est détaillé<br>
      - sip.conf : décrit l'organisation des canaux SIP<br>


## Installation

Pour l'installation de la VoIP, la première étape est de monter un container ubuntu. Ensuite, afin d'installer le service asterisk, nous avons suivi le tutoriel suivant : 
https://doc.ubuntu-fr.org/asterisk

Les fichiers de configuration ont été modifiés afin de suivre le plan d'appel suivant : 

![](https://image.ibb.co/f3rj08/Capture.jpg)


## Utilisation

### Ajout, Modification ou Suppression d'un utilisateur

L'ajout la modification ou la suppression d'un utilisateur se fait dans le fichier users.conf. Le modèle est le suivant : 

``` 
[XXXX](default_template)
fullname = Prenom Nom
username = username
secret = motdepasse
mailbox = XXXX
context = Contexte 
```

Une fois cette tâche effectuée, il faut modifier en conséquence le fichier voicemail.conf.<br>
La voicemail de notre utilisateur est située dans le fichier sous la forme suivante : 

```
[Contexte_vm]
XXXX => , Prenom Nom 
```
