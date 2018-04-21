## Explication
Pour notre serveur DNS, nous employons bind. Nous avons tester de personnaliser un dockerfile pré fait que nous avons trouvé en ligne. Après installation, nous avons rencontrer bien des problèmes que nous développerons dans la section "Problème rencontré". Nous avons fait de notre mieux, après avoir corrigé les problèmes directement depuis l'intérieur d'un container docker, pour remettre a jour le Dockerfile au fur et à mesure


## Installation

### Telechargement de la dernière version de l'image

$docker pull hermandl/   //TODO

### Creation d'une image DNS à partir du Dockerfile

$docker build -t dns


// run l'image docker

sudo docker run -d --name=mondns--dns=127.0.0.1 --publish=53:53/udp --publish=10000:10000 --volume=/srv/docker/bind:/data --env='ROOT_PASSWORD=PSWD' dns // verification des ports ouverts

ufw status

// acces au bash du container (bind)

docker exec -it mondns bash



## Utilisation

## Problème rencontré