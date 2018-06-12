## Explication
Les fichiers de configuration sont les suivants :<br>
      - users.conf : les différents utilisateurs y sont configurés<br>
      - extension.conf : tout le plan d'appel (ou DialPlan) y est détaillé<br>
      - sip.conf : décrit l'organisation des canaux SIP<br>


## Installation

Pour l'installation de la VoIP, la première étape est de monter un container ubuntu. Ensuite, afin d'installer le service asterisk, nous avons suivi le tutoriel suivant : 
https://doc.ubuntu-fr.org/asterisk

Les fichiers de configurations ont été modifié afin de suivre le plan d'appel suivant : 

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

De plus, une fois cela fait, il faut modifier en consséquence le fichier voicemail.conf. La voicemail de notre utilisateur est situé dans le fichier sous la forme suivante : 

```
[Contexte_vm]
XXXX => , Prenom Nom 
```
