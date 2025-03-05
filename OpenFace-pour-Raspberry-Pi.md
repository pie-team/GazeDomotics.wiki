# Introduction
Donc pour notre choix d'eye tracker nous avons choisi d'utiliser [OpenFace](https://github.com/TadasBaltrusaitis/OpenFace). Le principale challenge dans cette partie à été l'installation de OpenFace sur la raspberry pi. On va détailler dans cette page toutes les étapes qui ont permis d'installer OpenFace sur notre pi et notament tout les problèmes rencontrés. 

# Le principale problème
La documentation de OpenFace est bien fourni et donne un guide d'installation. Cepedant si on essaie de l'appliquer sur notre Raspberry Pi on aura des erreurs et on ne pourra pas compiler OpenFace pour l'utiliser. On a incompatibilité pour l'installation de : 
- L'OS, l'installation d'OpenFace à été testé sur Ubuntu 14.04, 16.04 et 18.04, ce qui n'est pas l'OS de la Raspberry Pi (**Debian GNU/Linux 12 (bookworm)** en tapant la commande `cat /etc/os-release`). Notament certain compileur ne seront pas accessible.
- L'architecture du processeur, la Raspberry Pi à un CPU d'architecture arm64 (ou AArch64 c'est la même chose) alors que l'installation d'OpenFace à été tester avec un processeur d'architecture amd64. Notament certain flag pour les compileurs sont propres à chaque architecture de CPU. 
Pour toutes ces raison on a choisi de ne pas installer directement OpenFace sur la Raspberry Pi (ce qui est possible avec quelques changements).

# Solution d'installation directe

# Solution avec Docker
## Présentation
Rapidement, docker est un service qui va nous permettre de créer des petites machines virtuel qui pourront tourner sur notre Raspberry Pi. Pour plus d'information : [What is Docker?](https://docs.docker.com/get-started/docker-overview/). Grace à Docker, on va pouvoir émuler une version de Ubuntu 18.04 qui fonctionne sur notre Raspberry Pi. Nous avons régler le problème de l'OS ! Il manque à régler le problème du CPU. On verra comment on fait ça avec l'installation.

## Installation de docker
Il est important d'avoir les notions de bases sur Docker pour ne pas être totalement perdu dans ce qui peut être une boîte noire, aller donc voir de video ou lire des articles sur comment marche docker. Donc docker va nous permettre d'installer OpenFace. Nous travaillerons sur nos ordinateurs avec des distribution Linux pour modifier/améliorer notre image docker, il nous faudra donc docker sur nos pc. Et pour déployer notre containeur sur la Raspberry Pi nous avons besoin de docker sur la Raspberry Pi. 
### Installation de docker sur l'ordinateur de travail.
Pour travailler sur ce projet nous utilisons des distribution de linux (Ubuntu) avec comme support WSL ou des Virtuals Machines (VM). J'ai donc suivi le guide d'installation de [Docker](https://docs.docker.com/engine/install/ubuntu/) pour Ubuntu. Il faut installer Docker engine pas Docker Desktop [différence entre engine et desktop](https://www.devopsroles.com/difference-between-docker-engine-and-docker-desktop/).
Pour ma part j'utilise WSL avec Ubunut 22.04.5 LTS avec Docker version 27.5.1.
### Installation sur la Pi
J'ai suivi ce tutoriel : https://docs.docker.com/engine/install/debian/

## Installation d'OpenFace. 
Le lien original du projet OpenFace se trouve sur [OpenFace](https://github.com/TadasBaltrusaitis/OpenFace). Le github contient les fichiers sources (principalement en C++ et Matlab). Notre but va être de modifier les fichier de compilation pour les adapter à la Pi. J'ai créer une fork du projet OpenFace sur mon compte, on va utiliser ce projet qui compile bien sur la Pi.
    `git clone lien du projet`
    `cd OpenFace`
Ensuite on va préciser sur qu'elle arhitecture de GPU on travail, puis on va lancer le conainer avec docker compose. Docker compose est un autre moyen de lancer des build d'image. Aller voir la doc.
    `TARGETARCH=<architecture cpu> docker compose up`
`TARGETARCH` est soit égale à arm64v8 ou amd64. (peut être ca va changer avec la compilation multiplatforme). 
Tous se lane bien et vous devriez pouvoir utiliser OpenFace. 

## Utilisation d'OpenFace 
Dans le projet inital d'OpenFace, on installait sur notre container OpenFace. On pouvait donc librement utiliser toutes les fonctions d'OpenFace sur notre container. Voici le lien de toutes les commandes OpenFace et comment les utiliser : https://github.com/TadasBaltrusaitis/OpenFace/wiki/Command-line-arguments à lire avant de continuer. OpenFace ne nous donne pas directement un script qui prend un flux vidéo en entrée et nous renvoie un flux de données correspondant au gaze. Nous utilisons la fonction FeatureExtraction qui prend en entrée une image/ une vidéo/ une webcam. Nous allons utiliser de la OpenFace de la manière suivante : 
- On capture une image avec notre webcam
- On l'envoie à notre docker 
- Dans notre docker on demande à OpenFace de traiter l'image  
[Avant d'écrire cette partie il faut tester l'option de gouget pour voir si c'est pas plus rapide]


Lien pour l'issue pour mon modifier l'installation d'OpenFace pour que ça marche sur la raspberry Pi : https://github.com/TadasBaltrusaitis/OpenFace/issues/1105

 



