# Explication
Pour notre serveur DNS, nous utilisons bind. Nous avons essayé d'utiliser un dockerfile pré-fait que nous avons trouvé en ligne. Après installation, nous avons rencontré bien des problèmes que nous développerons dans la section problèmes du rapport technique. Après avoir corrigé les problèmes directement depuis l'intérieur d'un container docker, nous avons fait de notre mieux pour remettre à jour le Dockerfile au fur et à mesure.


# Installation

### Pull Dockerfile

Tout d'abord il nous faut construire l'image de Bind. Une image nous a été proposée pas notre professeur, nous avons donc choisi celle-là. Voici la commande pour la pull :
```
$ sudo docker pull sameersbn/bind
```

### Création d'une image DNS à partir du Dockerfile

```
$ sudo docker build -t dnsimage
```

### Exécution de l'image

``` 
$ sudo docker run -d --name=DNS --dns=127.0.0.1 --publish=53:53/udp --publish=10000:10000 --volume=/srv/docker/bind:/data --env='ROOT_PASSWORD=painperdu' dnsimage
```

```
$ ufw status
```

### Acces au container

$ docker exec -it DNS bash

# Utilisation

Pour connaître l’adresse IP d'un site grâce au DNS de "localhost" :

```
$ sudo dig @localhost www.google.com
```

```
$ sudo nmap -Pn vps517682.ovh.net
```

