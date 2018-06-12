# Explication
Notre serveur mail se base sur un projet Github assez réputé nomé [tomav/docker-mailserver](https://github.com/tomav/docker-mailserver). 

Ce projet utilise l'image docker issu de [tvial/docker-mailserver/](https://hub.docker.com/r/tvial/docker-mailserver/) dont nous allons vous expliquer les différentes étapes afin de le configurer sur cette page.

# Installation
### Obtenir la dernière image
```
$ docker pull tvial/docker-mailserver:latest
```

### Récupérer le _docker-compose.yml_, le _.env_ ainsi que le _setup.sh_
```
$ curl -o setup.sh https://raw.githubusercontent.com/tomav/docker-mailserver/master/setup.sh; chmod a+x ./setup.sh
```

```
$ curl -o docker-compose.yml https://raw.githubusercontent.com/tomav/docker-mailserver/master/docker-compose.yml.dist
```

```
$ curl -o .env https://raw.githubusercontent.com/tomav/docker-mailserver/master/.env.dist
```

### Modifier le fichier _.env_ 
En modifiant le fichier _.env_ à votre guise, vous allez générer votre propre _docker-compose.yml_.

Vérifiez que docker-compose 1.6 ou supérieur est bien installé.

### Créer vos compte mail
```
$ ./setup.sh email add <user@domain> [<password>]
```

### Générer les clés DKIM
```
$ ./setup.sh config dkim
```

### Lancer votre conteneur docker
```
$ docker-compose up -d mail
```

### Connectez-vous à votre boîte mail
Lorsque les étapes précédentes ont été effectuées, téléchargez votre boîte mail favorite (nous vous recommandons Thunderbird pour sa facilité de configuration).<br>
Entrez ensuite vos adresses email et les configurations nécessaires.<br>
Vous devriez pouvoir maintenant envoyer des e-mails depuis et vers ces adresses.

# Utilisation
Afin que ce service mail soit durable, voici quelques points qui vous aideront à bien l'entretenir.
Tout d'abord connectez-vous au vps et, en fonction de la tâche à effectuer, entrez les commandes suivantes :

### Ajout d'adresse(s) mail
```
$ sudo ./setup.sh email add user@wt5.ephec-ti.be password
```

### Retrait d'adresse(s) mail
```
\$ sudo ./setup.sh email del user@wt5.ephec-ti.be
```

### Modification du mot de passe
```
\$ sudo ./setup.sh email update user@wt5.ephec-ti.be password
```