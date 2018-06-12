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
L'utilisation est un peux plus compliqué que pour la base de données mais reste cependant possible.

### Modification d'un site actuel
Il vous suffit d’accéder au vps et de modifier directement dans le fichier du site désiré dans le répertoire ~/web/site.

### Implémentation d'un nouveau site
Il vous suffit de placer à l'endroit adéquat le(s) fichier(s) pour votre site web mais également de créer votre fichier de config. N'oubliez pas de modifier votre DNS en y ajoutant le record.

# Problèmes rencontrés
L'un des problèmes majeur que nous avons rencontré est un plantage total de notre container lorsque nous avons voulu implémenté le partage de fichier. Celui-ci utilisant le port 80, il a créer un processus qui utilisait aussi le port 80, nous avons du donc recommencer notre container après avoir supprimé ce processus.