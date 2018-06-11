## Explication

## Installation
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
CREATE TABLE jouetsVente(id INT, nom VARCHAR(20), prix INT);
INSERT INTO jouetsVente (id,nom,prix) VALUES(1,"cheval",10);
INSERT INTO jouetsVente (id,nom,prix) VALUES(2,"canard",6);
INSERT INTO jouetsVente (id,nom,prix) VALUES(3,"peluche",15);
INSERT INTO jouetsVente (id,nom,prix) VALUES(4,"dragon",25);
```

## Utilisation

## Problèmes rencontré