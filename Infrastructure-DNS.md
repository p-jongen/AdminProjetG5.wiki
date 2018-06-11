## Explication
Pour notre serveur DNS, nous employons bind. Nous avons tester de personnaliser un dockerfile pré fait que nous avons trouvé en ligne. Après installation, nous avons rencontrer bien des problèmes que nous développerons dans la section "Problème rencontré". Nous avons fait de notre mieux, après avoir corrigé les problèmes directement depuis l'intérieur d'un container docker, pour remettre a jour le Dockerfile au fur et à mesure


## Installation

### Pull Dockerfile

Tout d'abord il nous faut construire l'image de Bind. Une image nous a été proposer pas notre professeur, nous avons donc choisi celle là. Voici la commande pour la pull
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

## Utilisation

Pour connaitre l’adresse IP d'un site grace au DNS de "localhost"

```
$ sudo dig @localhost www.google.com
```

```
$ sudo nmap -Pn vps517682.ovh.net
```

## Problème rencontré

