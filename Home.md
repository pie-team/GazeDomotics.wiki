# Welcome to the GazeDomotics wiki!
# Gaze Domotics
Charcot disease, also known as Amyotrophic Lateral Sclerosis (ALS), is a rare neurodegenerative disease that affects motor neurons, the nerve cells responsible for transmitting signals that control muscle movement. It progressively leads to muscle weakness, paralysis, and eventually, an inability to perform voluntary movements.

Since the eye motor muscles are the last to remain functional, many eye-tracking solutions have been developed to provide patients with maximum autonomy. However, these solutions are often expensive and require grant applications that take a long time to process—time that patients often do not have due to the extremely rapid progression of the disease.

We, four french graduate students, work on the project to develop a low-cost, open-source eye tracker for home automation, enabling individuals to equip themselves independently at minimal cost.

## Utilisation de OpenFace
Alors on a des problèmes de versions. OpenFace à été développé sur une version différentes des distributions de notre machines.
On a passé beaucoup de temps à essayer de télécharger en vain, une solution approprié serait d'utiliser des dockers dans lequels est notre application.

### 1er approche on va faire des transferts de fichier entre le docker et notre ordi


## Commande pour a
- On ouvre un container en partageant les dossiers : docker run -it -v ./data:/home/openface-build/data -v ./output:/home/openface-build/output algebr/openface:latest 
1) Donc On récupère une frame de notre webcam puis on enregistre la frame sur ./data.
2) On traite l'image avec OpenFace : 
docker exec -it 2b /home/openface-build/build/bin/FaceLandmarkImg -gaze -f /home/openface-build/data/frame.jpg -of /home/openface-build/output/output.csv

3) On récupère avec panda le fichier CSV et les coordonnées qui nous intéresse
2) Objectif : demander des taches à notre docker pour qu'il soit dispo tout le temps comme un serveur.
 
Bon une façon pratique d'utiliser OpenFace et de créer une FastAPI sur le docker et après on demandera les information à ce docker. 
Donc première étape c'est de convertir notre docker images pour qu'il deviennet un serveur.

Problème quand on veut passer docker sur la Raspberry Pi il y a un conflit entre architecture des processeur (arm64/amd64) 
Se problème se résout apparament bien ... A Faire.
Ah non !
L'architecture de notre Raspberry Pi est aarch64 en tapant `uname -m`
Mais lorsque l'on essaie de lancer l'image on a :
`WARNING: The requested image's platform (linux/amd64) does not match the detected host platform (linux/arm64/v8) and no specific platform was requested`
Platforme dans lequels ça a été dev : amd64
Platform de la Raspberry Pi : arm64 ou aarch64 = arm64v8 donc pas de souci.
Il faudrait donc utiliser le logiciel en simulant sur une architecture arm64 (aarch64).

Documentation docker pour build sur plusieurs environement : https://docs.docker.com/build/building/multi-platform/
Donc on test [Multi-platform Neovim build using Docker Build Cloud](https://docs.docker.com/build/building/multi-platform/#multi-platform-neovim-build-using-docker-build-cloud)

Bon il faut payer pour utilise le service. 

Donc on revient sur l'émulateur avec QEMU : 
bon finalement on fait pas ça. 


Finalement on prend juste une version d'ubuntu qui marche sur arm64. La le prompt chatgpt qui permet de faire les modification :
https://chatgpt.com/share/6787e7eb-3a74-8010-865a-a659b565ea1d
Mais en gros dans le dockerfile il faut faire : 
FROM ubuntu:18.04 -> FROM arm64v8/ubuntu:18.04 

### 2e approche, Docker Composeon a dans le repo d'OpenFace les fichier docker compose qui nous permettent d'utiliser OpenFace en tant que service avec docker compose. 
I


# Utiliser Docker sur la raspberry pi.
On a enfin réussi à utiliser OpenFace sur la raspberry pi. 
## Intro 
Nous voulons utiliser le programme OpenFace sur la raspberry pi pour notre application d'eye tracking. Le principale challenge est l'installation de ce logiciel sur la pi pour respecter toutes les compatibilités lié au changement d'environement. 

## Installer Openface sur la raspberry pi (à faire que une fois normalement)
Le code d'openface se trouve sur https://github.com/TadasBaltrusaitis/OpenFace, seulement l'installation à été vérifié sur Ubunut 14.04, 16.04 et 18.04 et les processeurs AMD (la plupart des processeur d'ordinateur portable, pas de la pi, utilise une architecture AMD). 

Problème : 
- l'OS de la pi est **Debian GNU/Linux 12 (bookworm)** en tapant la commande `cat /etc/os-release`
- Le processeur de la pi est d'une architecture ARM (ou aarch64 c'est la même chose). L'architecture peut être trouvé en tapant `lscpu` et première ligne.

Dans la section "issue" du github, il y a quelque personne qui ont réussi à compiller OpenFace sous ces contraintes directement sur la raspberry pi.
Pour notre part on est parti sur un Docker où on virtualise la machine qui va héberger OpenFace. Quelques changement ont été fait notament dans la façon dont il compilait les programmes. 
Rapidement Docker permet de créer une sorte de virtual machine avec l'OS souhaité pour régler le problème 'ça marche mais que sur ma machine'.
Pour télécharger directement la version qui nous à permis d'executer OpenFace sur la raspberry pi il faut aller sur ce repository branche **OP-RP** (pour OpenFace-RaspberryPi).
Après avoir cloner le repo il faut faire la commande `docker compose build`. Cette commande va chercher le ficher compose.yaml et va build l'image docker. 
En executant `docker images` vous pouvez voir la liste de toute les image. openface/openface devrait apparaître. 

## Executer le container 
Après avoir build l'image docker il faut la run (donc à partir d'une image on va créer une machine qui executera notre programme). On fait la commande 
`docker compose run -d openface` le flag `-d` c'est pour dire qu'on lance en dettach mode (sans terminal) parce qu'on a pas besoin du terminal.
Le nom de mon images est `openface`.
Ensuite tout est bon si en executant `docker exec <Nom du container> echo hello` ça vous renvoie bien `hello`.
On peut ensuite dès qu'on a fini eteindre le service avec `docker stop <nom du container>`.
Pour relancer le container on peut faire `docker start <nom du container>` 

