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
ServerAdmin votre-mail@monsite1.fr<br>
	ServerName monsite1.fr<br>
	ServerAlias www.monsite1.fr<br>
	DocumentRoot /var/www/monsite1<br>
	<Directory /><br>
		Options FollowSymLinks<br>
		AllowOverride None<br>
	</Directory><br>
	<Directory /var/www/monsite1><br>
		Options Indexes FollowSymLinks MultiViews<br>
		AllowOverride None<br>
		Order allow,deny<br>
		allow from all<br>
	</Directory><br>
</VirtualHost><br>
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
