###+ Explication
Notre implémentation de la base de données se base sur mysql. Grace à cette infrastructure, il vous est possible de créer des users, des bases de données, des tables, ...

### Installation
Tout d'abord, il vous faut pull la dernière image mysql officiel<br>
```
$ sudo docker pull mysql/mysql-server:latest
```

Démarré ensuite le container grace à l'image mysql officiel<br>
```
$ sudo docker container run --detach --name mysql -e MYSQL_ROOT_PASSWORD=centos mysql:latest
```

Accedez ensuite à mysql en ligne de commande <br>
```
$ sudo docker exec -it mysql mysql -uroot -p
```

Créer y un nouveau user<br>
```
CREATE USER 'nom_user'@'ip_container_web' IDENTIFIED BY 'password';
```

Donner au user que vous venez de créer tout les privilèges<br>
```
GRANT ALL ON *.* TO 'nom_user'@'ip_container_web';
```

Créer une database<br>
```
CREATE DATABASE jouets;
USE jouets;
```

Créer une table et y ajouté des valeurs<br>
```
CREATE TABLE tablename(id INT, nom VARCHAR(20), prix INT);
INSERT INTO tablename (id,nom,prix) VALUES(idvalue,"nomvalue",10);
```

### Utilisation
L'utilisation et l'entretiens de la base de donnée mysql est assez simple, il vous suffit d'utiliser les même commandes que dans l'installation.<br>
Vous pouvez par exemple créer une nouvelle table composé de différentes colonnes et y placé des valeurs assez aisément.

### Problèmes rencontré
Nous n'avons rencontrez aucun problème lors de cette installations.