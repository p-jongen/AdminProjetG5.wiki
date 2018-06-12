# Explication
Notre service de partage de fichier se base sur l'alternative Owncloud qui utilise WebDav.

# Installation

### Récupérer le docker-compose.yml et le fichier .env
Il vous faut donc le récupérer depuis le Github de Owncloud.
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
### Construire le container
Une simple commande ici :
```
docker-compose up -d
```
### Modifier le DNS
Tout comme pour chaque page web, il faudra modifier les fichier du serveur DNS en y ajoutant, par exemple, un record.

# Utilisation
L'utilisation est très simple et intuitive.<br>
Une fois la page atteinte, il vous suffit de créer vos utilisateurs et vos groupes et vous êtes "fin prêt" à partager vos fichiers.