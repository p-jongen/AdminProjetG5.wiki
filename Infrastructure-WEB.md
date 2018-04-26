# Explication
Notre serveur web se base sur le Virtualhost avec comme serveur Apache2.

# Installation
### Créer un conteneur docker 
```
$ sudo docker run -dit --name my-site -p 8080:80 -v "$PSW":/usr/local/apache2/htdocs/ httpd:2.4
```
### Vérifier que Apache2 est bien installer dans le conteneur
```
$ apt-get upgrade
```
```
$ apt-get install apache2
```
### Créer les différents fichiers pour les pages web
Mettez les pars exemples dans _var/www/_.
### Créer les fichier _.conf_ pour les différentes pages web
Ils se trouve dans _etc/apache2/sites-available/_ (dans la racine).<br>
`<VirtualHost *:80><br>
ServerAdmin votre-mail@monsite1.fr

	ServerName monsite1.fr

	ServerAlias www.monsite1.fr

	DocumentRoot /var/www/monsite1

	<Directory /><br>

		Options FollowSymLinks

		AllowOverride None

	</Directory>

	<Directory /var/www/monsite1>

		Options Indexes FollowSymLinks MultiViews

		AllowOverride None

		Order allow,deny

		allow from all

	</Directory>

</VirtualHost>
`
### Liées les .conf et les site
Actions à répéter pour autant de site que désirer
```
$ a2ensite monsite.conf
```
### Recharger la configuration apache

```
$ apache2 reload
```
# Utilisation

# Problèmes rencontrés
