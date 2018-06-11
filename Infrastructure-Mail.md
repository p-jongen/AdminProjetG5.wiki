# Explication
Notre serveur mail se base sur un projet Github assez réputer nomée [tomav/docker-mailserver](https://github.com/tomav/docker-mailserver). 

Ce projet utilise l'image docker issu de [tvial/docker-mailserver/](https://hub.docker.com/r/tvial/docker-mailserver/), don't je vais vous expliquer les différente étapes afin de le configurer sur cette page.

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
En modifiant le fichier _.env_, à votre guise, vous allez générer votre propre _docker-compose.yml_.

Vérifier que docker-compose 1.6 ou supérieur est bien installer.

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

### Connecté vous à votre boîte mail
Lorsque les étapes précédentes on été effectuer, télécharger votre boîte mail favorite (nous vous recommandons Thunderbird pour sa facilité de configuration).<br>
Entrez ensuite vos adresse email est les configuration nécessaire.<br>
Vous devirez pouvoir maintenant envoyer des e-mails depuis et vers ces adresses.

# Problèmes rencontrés
### Problème au niveau du _docker-compose.yml_
Nous avons rencontrez un problèmes lorsque nous avons directement changer le contenu du fichier _docker-compose.yml_, de cause d'indentation probablement. Pour cette raison nous vous conseillons d'utiliser le _.env_ afin de modifier votre _docker-compose.yml_.