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
