# Explication
Notre serveur web se base sur le Virtualhost avec comme serveur Apache2. L'opération à été répeter pour autant de pages web qu'il y avait à faire.

# Installation
### Créer une image grace au Dockerfile
Dans le path contenant le [Dockerfile](https://github.com/p-jongen/AdminProjetG5/blob/master/web/Dockerfile) ainsi que le fichier _[apache-config.conf](https://github.com/p-jongen/AdminProjetG5/blob/master/web/apache-config.conf)_ effectuer la commande suivante:
```
$ sudo docker build -t nom_image .
```
### Créer un conteneur docker 
Nous allons maintenant créer un conteneur docker qui écoute sur le port 80 :
```
$ sudo docker container run --detach --publish 80:80 --name nom_container --mount type=bind,source="$(pwd)",target=/var/www/site nom_image
```
### Placer correctement vos page web
Si ce n'est pas déjà fait, mettez les pars exemples dans _var/www/site_.
### Créer les fichiers _.conf_ pour les différentes pages web
A partir du fichier _000-default.conf_ls se trouve dans _etc/apache2/sites-available/_ (dans la racine) créer les différents fichiers _[.conf](https://github.com/p-jongen/AdminProjetG5/blob/master/web/monsite.conf)_ pour chaque page web.
### Liées les .conf et les site
Actions à répéter pour autant de site que désirer
```
$ a2ensite monsite.conf
```
### Recharger la configuration apache
```
$ service apache2 reload
```
# Utilisation

# Problèmes rencontrés
