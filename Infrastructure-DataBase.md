## Explication
Pull derniere image
sudo docker pull mysql/mysql-server:latest

start le container
sudo docker container run --detach --name mysql -e MYSQL_ROOT_PASSWORD=centos mysql:latest

Accedez a votre db
sudo docker exec -it mysql mysql -uroot -p

Créer user
CREATE USER 'nom_user'@'ip_container_web' IDENTIFIED BY 'password';

Grant les privilege
GRANT ALL ON *.* TO 'lucie'@'172.17.0.4';

Création de la Database
CREATE DATABASE jouets;
USE jouets;
CREATE TABLE jouetsVente(id INT, nom VARCHAR(20), prix INT);
INSERT INTO jouetsVente (id,nom,prix) VALUES(1,"cheval",10);
INSERT INTO jouetsVente (id,nom,prix) VALUES(2,"canard",6);
INSERT INTO jouetsVente (id,nom,prix) VALUES(3,"peluche",15);
INSERT INTO jouetsVente (id,nom,prix) VALUES(4,"dragon",25);

## Installation

## Utilisation

## Problèmes rencontré