# Concepts
## Paramètres de côtés ouvrants
Le programme peut compter un ou deux systèmes d'ouverture de côtés ouvrants. Cela permet d'avoir une ouverture des deux côtés simultanés, ou d'avoir les deux côtés qui intéragissent en parallèle avec leur propre système d'ouverture. 
La pertinence de contrôler ses deux côtés indépendamment peut survenir lorsqu'un des deux côtés est exposé aux vents dominants, pour avoir une ouverture toujours plus grande du côté non-directement exposé. Un système d'ouverture peut actionner autant de moteurs que nécessaire (avec le boitier relais approprié). 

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
**rollup1.setParameters(0, 1, 189, 150, 5, 30, true);**

Les paramètres suivants vont s'appliquer :  
- Modificateur : +0C  
- Hysteresis : 1C  
- 189 secondes pour l'ouverture complète  
- 150 secondes pour la fermeture complète  
- 5 paliers d'ouverture  
- 30 secondes de pause entre chaque séquence d'ouverture  

Le dernier paramètre est toujours défini comme "true".

## Paramètres de ventilation

La ventilation compte deux paramètres, un modificateur et un hysteresis.
Le calcul pour définir la température d'activation d'une unité de ventilation est le suivant : 

**température d'activation  = température de refroidissement + modificateur**

Pour l'arrêt de l'unité de ventilation, le même calcul d'hysteresis s'applique que pour les rollups

**température d'arrêt = température d'activation - hysteresis**

### Programmation
Si on indique :  
**fan1.setParameters(3, 1);**

Les paramètres suivants vont s'appliquer  
Modificateur : +3C (s'applique à la température de refroidissement)  
Hysteresis : 1C

## Paramètres de fournaise

Le calcul pour les fournaises utilise les même paramètres (modificateur et un hysteresis). Ici, on utilise la température de réchauffement comme point de référence.  

**température d'activation  = température de réchauffement + modificateur**

Pour l'arrêt des unités de chauffage, vient s'ajouter, plutôt que se soustraire, à la température d'activation.  

**température d'arrêt = température d'activation + hysteresis**

### Programmation
Si on indique :  
**heater1.setParameters(-2, 2);**

Les paramètres suivants vont s'appliquer  :  
Modificateur : -2C (s'applique à la température de réchauffement)
Hysteresis : 2C