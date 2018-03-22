
## Paramètres de côtés ouvrants
Le programme peut compter un ou deux systèmes d'ouverture de côtés ouvrants. Cela permet d'avoir une ouverture des deux côtés simultanés, ou d'avoir les deux côtés qui intéragissent en parallèle avec leur propre système d'ouverture. Un système d'ouverture peut actionner autant de moteurs que nécessaire (avec le boitier relais approprié). 

Les paramètres de base d'un système de côté ouvrant sont les suivants : 

- Hysteresis : (voir fonctionnement en paliers)  
- Temps d'ouverture : temps d'ouverture total en secondes (0-500 secondes)  
- Temps de fermeture : temps de fermeture total en secondes (0-500 secondes)  
- Temps de pause : temps de pause entre chaque phase d'ouverture/fermeture (0-255 secondes)  


## Fonctionnement en paliers (stage)

L'ouverture des rollups est définie en fonction de l'écart mesuré entre la température mesurée dans la serre et la température de refroidissement, et se répartit sur plusieurs paliers (1-4).  Pour chaque palier, on définit le nombre de degrés d'écart et l'incrément à atteindre.  

**température d'activation du palier = température de refroidissement + degrés d'écart**

La fermeture s'effectue lorsque la température redescend en dessous de la température d'activation du palier, avec un écart supplémentaire correspondant à l'hysteresis. Le rollup descend alors d'un palier.

**température de fermeture = température d'activation - hysteresis**

### Programmation
Si on indique :  
**#define R1_S1_MOD       0  
#define R1_S1_TARGET    25  
#define R1_S2_MOD       1  
#define R1_S2_TARGET    50  
#define R1_S3_MOD       2  
#define R1_S3_TARGET    75  
#define R1_S4_MOD       3  
#define R1_S4_TARGET    100**  

Avec un hysteresis de 1C :

Lorsque la température dépasse la température de refroidissement, le rollup ouvre à 25%.  
(Lorsque la température tombe un degré plus bas que la température de refroidissement, le rollup ferme)  

Lorsque la température dépasse la température de refroidissement de 1C, le rollup ouvre à 50%.  
(Lorsque la température tombe en bas de la température de refroidissement, le rollup ferme à 25%)  

Lorsque la température dépasse la température de refroidissement de 2C, le rollup ouvre à 75%.  
(Lorsque la température tombe plus bas la température de refroidissement +1C, le rollup ferme à 50%)   

Lorsque la température dépasse la température de refroidissement de 3C, le rollup ouvre à 75%.  
(Lorsque la température tombe plus bas la température de refroidissement +2C, le rollup ferme à 100%)   


En fonction de l'heure de la journée :  
![Programme en paliers](https://github.com/LoupHC/controleur-CAPE/blob/master/Images/Paliers.png)
