# Concepts
## Paramètres de côtés ouvrants
Le programme peut compter un ou deux systèmes d'ouverture de côtés ouvrants. Cela permet d'avoir une ouverture des deux côtés simultanés, ou d'avoir les deux côtés qui agissent indépendamment selon leur propre système d'ouverture. 
La pertinence de contrôler ses deux côtés indépendamment peut survenir lorsqu'un des deux côtés est exposé aux vents dominants, pour avoir une ouverture toujours plus grande du côté non-exposé. Une fois défini, un système d'ouverture peut actionner autant de moteurs que nécessaire (avec le boitier relais approprié). 

Les paramètres de base d'un système de côté ouvrant sont les suivants :  

- Modificateur : écart avec la température de refroidissement conduisant à l'ouverture  
- Hysteresis : écart de température avant de refermer le côté ouvrant  
- Temps d'ouverture : temps d'ouverture total en secondes (0-255 secondes)  
- Temps de fermeture : temps de fermeture total en secondes (0-255 secondes)  
- Incréments : unité de mesure de l'ouverture, correspond au nombre de paliers de l'ouverture  
- Temps de pause : temps de pause entre chaque phase d'ouverture/fermeture (0-255 secondes)  

Le calcul pour l'ouverture s'effectue comme suit : 

**température d'ouverture du rollup = température de refroidissement + modificateur**

Le calcul pour la fermeture s'effectue comme suit :  
  
**température de fermeture du rollup = température d'ouverture - hysteresis**

Lors d'un cycle d'ouverture ou de fermeture, un signal est envoyé le temps que les rollups montent d'un incrément. Ce temps de rotation est défini en fonction du temps de rotation total divisé par le nombre d'incréments. S'ensuit une période de pause durant laquelle le(s) moteur(s) associé(s) est/sont immobilisé(s), peut importe les fluctuations de température.

### Programmation
Si on indique :  

**#define R1_MOD          0  
#define R1_HYST         1  
#define R1_ROTUP        189  
#define R1_ROTDOWN      150  
#define R1_INC          5  
#define R1_PAUSE        30**  


Les paramètres suivants vont s'appliquer :  
- Modificateur : +0C  
- Hysteresis : 1C  
- 189 secondes pour l'ouverture complète  
- 150 secondes pour la fermeture complète  
- 5 paliers d'ouverture  
- 30 secondes de pause entre chaque séquence d'ouverture  
