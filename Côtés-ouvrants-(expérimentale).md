
## Paramètres de côtés ouvrants
Le programme peut compter un ou deux systèmes d'ouverture de côtés ouvrants. Cela permet d'avoir une ouverture des deux côtés simultanés, ou d'avoir les deux côtés qui intéragissent en parallèle avec leur propre système d'ouverture. 
La pertinence de contrôler ses deux côtés indépendamment peut survenir lorsqu'un des deux côtés est exposé aux vents dominants, pour avoir une ouverture toujours plus grande du côté non-directement exposé. Un système d'ouverture peut actionner autant de moteurs que nécessaire (avec le boitier relais approprié évidemment). 

Les paramètres de base d'un système de côté ouvrant sont les suivants : 

- Hysteresis : (voir fonctionnement en paliers)  
- Temps d'ouverture : temps d'ouverture total en secondes (0-255 secondes)  
- Temps de fermeture : temps de fermeture total en secondes (0-255 secondes)  
- Incréments : unité de mesure de l'ouverture (100 recommandé pour ouverture en pourcentage) 
- Temps de pause : temps de pause entre chaque phase d'ouverture/fermeture (0-255 secondes)  

### Programmation
Si on indique : 
#define R1_HYST         1
#define R1_ROTUP        189
#define R1_ROTDOWN      150
#define R1_PAUSE        30

Les paramètres suivants vont s'appliquer:  
- Hysteresis : 1C  
- 189 secondes pour l'ouverture complète  
- 150 secondes pour la fermeture complète  
- 30 secondes de pause entre chaque séquence d'ouverture  

Les premier et dernier paramètres sont toujours définis comme "0" et "true".  

## Fonctionnement en paliers (rollups)

L'ouverture des rollups est définie en fonction de l'écart mesuré entre la température mesurée dans la serre et la température de refroidissement, et se répartit sur plusieurs paliers (1-4).  Pour chaque palier, on définit le nombre de degrés d'écart et l'incrément à atteindre.  

**température d'activation du palier = température de refroidissement + degrés d'écart**

La fermeture s'effectue lorsque la température redescend en dessous de la température d'activation du palier, avec un écart supplémentaire correspondant à l'hysteresis. Le rollup descend alors d'un palier.

**température de fermeture = température d'activation - hysteresis**

### Programmation
Si on indique :  
#define R1_S1_MOD       0 
#define R1_S1_TARGET    25
#define R1_S2_MOD       1
#define R1_S2_TARGET    50
#define R1_S3_MOD       2
#define R1_S3_TARGET    75
#define R1_S4_MOD       3
#define R1_S4_TARGET    100

Avec un hysteresis de 1C :

Lorsque la température dépasse la température de refroidissement, le rollup ouvre à 25%.  
(Lorsque la température tombe un degré plus bas que la température de refroidissement, le rollup ferme)  

Lorsque la température dépasse la température de refroidissement de 1C, le rollup ouvre à 50%.  
(Lorsque la température tombe en bas de la température de refroidissement, le rollup ferme à 25%)  

Lorsque la température dépasse la température de refroidissement de 2C, le rollup ouvre à 75%.  
(Lorsque la température tombe plus bas la température de refroidissement +1C, le rollup ferme à 50%)   

Lorsque la température dépasse la température de refroidissement de 3C, le rollup ouvre à 75%.  
(Lorsque la température tombe plus bas la température de refroidissement +2C, le rollup ferme à 100%)   


Avec une température de refroidissement de 24C :  
[Programme en paliers](https://github.com/LoupHC/controleur-CAPE/blob/master/Images/Paliers.png)
