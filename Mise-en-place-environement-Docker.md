# Installation machine docker

Installation basique d’une machine virtuelle Debian 11

- Stockage de 30GB
- 2GB de RAM
- Interface réseau en NAT ou BRIDGE

La machine ne contient pas d'interface graphique.

Les outils système ainsi que Openssh sont installés par défaut

# Docker engine

## Prérequis

Récupérer les paquets afin d’autoriser apt a utiliser des repos en HTTPS

```
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg -y
```

Ajout de la clef officielle GPG de Docker

```
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

Ajout du repo dans la liste de repo de la machine

```
sudo echo \
  "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Conclure par un `apt update`

```
sudo apt update
```

## Installation de docker

Récupérer les paquets

```markdown
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### Vérification de l’installation

Exécuter la commande suivante pour lancer le container de test

```markdown
sudo docker run hello-world
```

Le résultat doit apparaitre tel que:

```markdown
sandbox@debiansandbox:~$ sudo docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
719385e32844: Pull complete
Digest: sha256:fc6cf906cbfa013e80938cdf0bb199fbdbb86d6e3e013783e5a766f50f5dbce0
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 <https://hub.docker.com/>

For more examples and ideas, visit:
 <https://docs.docker.com/get-started/>
```

## Lancer command docker sans sudo

```
sudo usermod -aG docker deb
```
# Installation machine docker

Installation basique d’une machine virtuelle Debian 11

- Stockage de 30GB
- 2GB de RAM
- Interface réseau en NAT ou BRIDGE

La machine ne contient pas d'interface graphique.

Les outils système ainsi que Openssh sont installés par défaut

# Docker engine

## Prérequis

Récupérer les paquets afin d’autoriser apt a utiliser des repos en HTTPS

```
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg -y
```

Ajout de la clef officielle GPG de Docker

```
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```

Ajout du repo dans la liste de repo de la machine

```
sudo echo \
  "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Conclure par un `apt update`

```
sudo apt update
```

## Installation de docker

Récupérer les paquets

```markdown
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

### Vérification de l’installation

Exécuter la commande suivante pour lancer le container de test

```markdown
sudo docker run hello-world
```

Le résultat doit apparaitre tel que:

```markdown
sandbox@debiansandbox:~$ sudo docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
719385e32844: Pull complete
Digest: sha256:fc6cf906cbfa013e80938cdf0bb199fbdbb86d6e3e013783e5a766f50f5dbce0
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 <https://hub.docker.com/>

For more examples and ideas, visit:
 <https://docs.docker.com/get-started/>
```

## Lancer command docker sans sudo
Ajouter l'utilisateur courant au groupe **docker**

```
sudo usermod -aG docker deb
```
# Lancement du projet
## Récupérations des fichiers requis
Sur la machine debian, créer un dossier avec la commande `mkdir`
```
mkdir labovir2
```
en pointant dans ce nouveau dossier et faire un `git clone`
```
cd labovir2
git clone https://github.com/IlanRuiz/VIR2-Docker.git
```
## Création des images 
Dans le dossier créé précédemment, lancer les commandes `docker compose build` afin de créer les images pour les machines pirates et laboratoires
```
docker compose build pirate
docker compose build laboratoire
```

## Création des containers pour X élèves
Exécuter la commande `docker compose up` avec l'argument `--scale` en ajoutant le nombre requis
```
#exemple avec 3 élèves
docker compose up -d --scale pirate=3 --scale laboratoire=3
```
## Informations des containers
Les informations telles que l'IP et ports des différents containers sont accessibles par ces deux commandes
```
#Afficher les ports ainsi que l'état de tous les containers
docker ps -a

#Afficher les réseaux docker 
docker network ls

#Afficher l'IP des différents container avec le nom du sous-réseau
docker inspect vir2-docker-eleve1 
```