# Explication
Notre serveur web se base sur le Virtualhost avec comme serveur Apache2. L'opération à été répeter pour autant de pages web qu'il y avait à faire.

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
Ils se trouve dans _etc/apache2/sites-available/_ (dans la racine). Ils sont a modifier comme suit et nécessite évidemment des changement en fonction de chaque site :

    <VirtualHost *:80>
        ServerAdmin philemon.jongen@wt5.ephec-ti.be
        ServerName wt5.ephec-ti.be
        ServerAlias www.wt5.ephec-ti.be

        DocumentRoot /var/www/monsite
        <Directory /><br>
            Options FollowSymLinks
            AllowOverride None
        </Directory>

        <Directory /var/www/monsite>
            Options Indexes FollowSymLinks MultiViews
            AllowOverride None
            Order allow,deny
            allow from all
        </Directory>
    </VirtualHost>
### Modifier le fichier _apache2.conf_
Il se trouve dans _etc/apache2/_. Il à été modifier comme suit :

    <VirtualHost *:80>
        ServerAdmin jongen.philemon@wt5.ephec-ti.be
        DocumentRoot /var/www/site

        <Directory /var/www/site/>
            Options Indexes FollowSymLinks MultiViews
            AllowOverride All
            Order deny,allow
            Allow from all
        </Directory>

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
    </VirtualHost>
### Liées les .conf et les site
Actions à répéter pour autant de site que désirer
```
$ a2ensite monsite.conf
```
### Recharger la configuration apache

```
$ apachectl restart
```
# Utilisation

# Problèmes rencontrés
