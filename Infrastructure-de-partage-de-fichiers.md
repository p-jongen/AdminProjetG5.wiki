# Explication
Notre service de partage de fichier se base sur l'alternative Owncloud qui utilise WebDav.

# Installation
Il faut en premier lieux récupérer le docker-compose.yml
```
$ wget https://raw.githubusercontent.com/owncloud-docker/server/master/docker-compose.yml
```
Ensuite il faut créer le fichier d'environnement qui ce compose de la manière suivante :
```
OWNCLOUD_VERSION=10.0
OWNCLOUD_DOMAIN=localhost
ADMIN_USERNAME=admin
ADMIN_PASSWORD=admin
HTTP_PORT=80
HTTPS_PORT=443
```
Ensuite construire le container 
```
docker-compose up -d
```
Il ne faut pas oublié de placer le bon records dans le DNS

# Utilisation
L'utilisation est très simple et intuitive, une fois la page atteinte, il vous suffit de créer vos utilisateurs, vos groupe et vous êtes fin prêt à partager vos ficher.