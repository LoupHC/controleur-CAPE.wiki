
## Paramètres de côtés ouvrants
Le programme peut compter un ou deux systèmes d'ouverture de côtés ouvrants. Cela permet d'avoir une ouverture des deux côtés simultanés, ou d'avoir les deux côtés qui intéragissent en parallèle avec leur propre système d'ouverture. Un système d'ouverture peut actionner autant de moteurs que nécessaire (avec le boitier relais approprié). 

Les paramètres de base d'un système de côté ouvrant sont les suivants : 

* - Hysteresis : (voir fonctionnement en paliers)  
* - Temps d'ouverture : temps d'ouverture total en secondes (0-500 secondes)  
* - Temps de fermeture : temps de fermeture total en secondes (0-500 secondes)  
* - Temps de pause : temps de pause entre chaque phase d'ouverture/fermeture (0-255 secondes)  


## Fonctionnement en paliers (stage)

L'ouverture des rollups est définie en fonction de l'écart mesuré entre la température mesurée dans la serre et la température de refroidissement, et se répartit sur plusieurs paliers (1-4).  Pour chaque palier, on définit un **modificateur** (nombre de degrés d'écart avec la température de refroidissement) et **l'incrément** à atteindre.  

**température d'activation du palier = température de refroidissement + modificateur**

La fermeture s'effectue lorsque la température redescend en dessous de la température d'activation du palier, avec un écart supplémentaire correspondant à l'hysteresis. Le rollup descend alors d'un palier.

**température de fermeture = température d'activation - hysteresis**

### Exemple:
* - La température dans la serre est de 23C et le rollup est complètement fermé.  
* - La température de refroidissement est de 24C.  
* - L'hysteresis du rollup est de 1C.  
* - Le modificateur du palier 1 est de +0C et sa cible est de 25%  
* - Le modificateur du pallier 2 et de +1C et sa cible est de 50%.  

1. Si la température monte à 24.10C, le rollup a dépassé la température d'activation du premier palier (24+0), il ouvre donc à 25%.  
2. Si la température redescend en bas de 24C, le rollup reste ouvert sauf si la température tombe en bas de 23C (24(température de refroidissement)+0(modificateur)-1(hysteresis))  
3. Si la température monte en haut de 25C, dépasse la température d'activation du deuxième palier et ouvre à 50%. Il redescendera à 25% si la température chute en bas de 24C, et à 0% si la température chute en bas de 23C.  
Etc...