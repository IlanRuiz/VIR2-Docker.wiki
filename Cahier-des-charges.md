# Cahier des charges

# Introduction

Le module ICT182 est un module CFC qui est axé sur la sécurité.

Les élèves découvriront des attaques basiques et courantes ainsi que les contre-mesures à mettre en place.

# Infrastructure

L’infrastructure nécessaire à l’execution du module ICT182 se présent ainsi

- Une machine «PIRATE» faisant office d’attaquant que l’élève utilisera pour réaliser les travaux du module.
- Une machine «**PENTESTER LAB»** qui sera la machine cible.

Ces deux machines ne seront pas des machines virtuelles installées sur un hyperviseur ou un poste de travail, mais des containers.

Ces containers devront être lancés pour une classe de X élèves (typiquement 20 élèves). L’enseignant doit être en mesure de démarrer chaque container, les mettre en veille et les éteindre de manière “automatique”.

## Machine Pirate

La machine pirate sera une machine linux en terminal. Le choix de la distribution est libre.

Cette machine doit posséder les outils indispensables à la réalisation des différents travaux du module ICT182.

### Liste des outils

- nmap
- netdiscover
- patator
- crunch
- lynx
- weeverly
- sqlmap
- nano / vi / wim

### Serveur SSH

La machine pirate ne sera pas exécutée du côté «Eleve», mais du côté «Prof». Il est donc indispensable que l’élève puisse y accéder à distance. 

Un serveur SSH permettra à l’élève de se connecter au terminal de la machine à distance, depuis le réseau de l’école et depuis n’importe quelle poste de la classe, afin de réaliser les différents travaux demandés.

## Machine Pentester Lab

La machine pentester lab sera une machine linux ayant comme distribution debian 11.

## Services requis

Un LAMP sera configuré ayant «apache» comme serveur web, «mysql» comme base de données et «php» comme langage de script.

Un serveur ssh sera également installé pour que l’élève pour que l’élève puisse “patcher” les différentes failles lors des labos.

# Choix des technologies

## Conteneurisation

Docker est la plateforme de conteneurisation très réputée. Il existe beaucoup d’outils à disposition afin de mettre en place une “infrastructure”.

Il s’agit également d’une plateforme avec une grande communauté derrière et donc beaucoup de support.

### Mise en œuvre

Il existe plusieurs possibilités pour faire tourner docker.

1. Installer docker sur le poste de l’enseignant
2. Installer docker sur une machine virtuelle debian
3. Installer docker sur une machine virtuelle windows
4. Installer docker sur une machine virtuelle windows ou linux, qui se trouve sur un hyperviseur «Natif»

 L’option 1 est de loin la plus simple à mettre en place. 

Il existe une version de docker qui se nomme «Docker desktop» qui permet d’avoir une interface graphique pour la gestion de nos différents containers.

Windows étant l’os installé par défaut sur tous les postes du CPNV. 

## Machine pirate

Debian sera la distribution pour la machine «Pirate». Les élèves de cfc ayant l’habitude de travailler sur cette distribution, il est préférable de rester dans un environnement qu’ils connaissent.

Également, dans le module ICT182 actuel, la machine «Pirate» est une Kali linux, qui est un dérivé de debian. Ce choix permet également de ne pas avoir à adapter les labos et instructions du cours pour une distribution différente.

Les différents outils nécessaires à l’exécution des différents labos seront initialement installés.

## Machine Pentester

Cette machine sera une debian 11. Un LAMP sera installé avec «apache», «mysql» et «php».

Les différentes failles de sécurité seront présentes grâce au différent template lors de la création des différents containers.

# Planification

8 semaines sont consacrées à la réalisation de ce projet.

---

Semaine 1 

⇒ Introduction au module

Semaine 2 

⇒ Rédaction du cahier des charges

Semaine 3: 

⇒ Commencement de la résealisation du projet

⇒ Installation des prérequis

Semaine 4: 

⇒ Avancement du projet

⇒ Mise en oeuvre des machine pentester lab

Semaine 5: 

⇒ Avancement du projet

⇒ Mise en oeuvre des machine pentester lab

Semaine 6:

⇒ Avancement du projet

⇒ Mise en oeuvre des machines pirate

Semaine 7:

⇒ Avancement du projet

⇒ Mise en oeuvre des machines pirate

Semaine 8: 

⇒  Finalisation du projet

Semaine COM:

⇒  Proof of concept