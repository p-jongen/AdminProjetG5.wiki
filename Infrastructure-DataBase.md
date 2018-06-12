# Explication
Notre implémentation de la base de données se base sur mysql. Grâce à cette infrastructure, il vous est possible de créer des users, des bases de données, des tables, ...

# Installation
Tout d'abord, il vous faut pull la dernière image mysql officiel<br>
```
$ sudo docker pull mysql/mysql-server:latest
```

Démarrez ensuite le container grâce à l'image mysql officiel<br>
```
$ sudo docker container run --detach --name mysql -e MYSQL_ROOT_PASSWORD=centos mysql:latest
```

Accédez ensuite à mysql en ligne de commande <br>
```
$ sudo docker exec -it mysql mysql -uroot -p
```

Créez-y un nouveau user<br>
```
CREATE USER 'nom_user'@'ip_container_web' IDENTIFIED BY 'password';
```

Donnez au user que vous venez de créer tous les privilèges<br>
```
GRANT ALL ON *.* TO 'nom_user'@'ip_container_web';
```

Créez une database<br>
```
CREATE DATABASE jouets;
USE jouets;
```

Créez une table et ajoutez-y des valeurs<br>
```
CREATE TABLE tablename(id INT, nom VARCHAR(20), prix INT);
INSERT INTO tablename (id,nom,prix) VALUES(idvalue,"nomvalue",10);
```

# Utilisation
L'utilisation et l'entretien de la base de données mysql est assez simple, il vous suffit d'utiliser les même commandes que dans l'installation.<br>
Vous pouvez par exemple créer une nouvelle table composée de différentes colonnes et y placer des valeurs assez aisément.