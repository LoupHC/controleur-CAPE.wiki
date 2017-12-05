# Concepts

## Marqueur de temp (timepoint)
Les marqueurs de temps permettent de définir l'évolution temporelle de la température à l'intérieur de la serre. Ils peuvent être définis de 3 manières : 
- relativement au lever du soleil (60 minutes avant à 60 minutes après) 
- manuellement (entre 00:01 et 23:59) 
- relativement au coucher du soleil (60 minutes avant à 60 minutes après) 
 
Chaque marqueur de temps permet de définir une nouvelle plage de température normale. Les deux extrêmes de cette plage sont la température de réchauffement et la température de refroidissement. 

### Température de réchauffement/refroidissement (heatingTemperature, coolingTemperature)
La température de réchauffement est la température de référence pour les éléments de chauffage (fournaises). 
La température de refroidissement est la température de référence pour les éléments de refroidissement (rollups, ventilation). 
L'écart entre ces deux variables est la température "normale" dans laquelle la serre peut se situer sans penser actionner quoi que ce soit. Elle est généralement plus large le jour que la nuit. 

### Rampe (ramping)
Lors d'une transition entre deux périodes, les températures de réchauffement et de refroidissement évoluent progressivement, pour éviter de provoquer un choc sur les plants. Le temps de rampe, c'est le nombre de minutes avant que les températures de références augmentent ou diminuent de +0,5C. Par exemple, si la température de refroidissement passe de 22 à 24C, et que le temps de rampe est de 10 minutes, il faudra attendre 40 minutes avant que la rempérature de refroidissement monte effectivement à 24C. 

### Programmation
Voici un exemple de programme temporel (**avec la syntaxe utilisée dans le code**) : 
  
**timepoint1.setParameters(SR, -30, 18, 20);**  
(À partir de 30 minutes avant le lever du soleil, la normale de température devra se situer entre 18 et 20C.)  
**timepoint2. setParameters(SR, 0, 18, 22);**   
(À partir du lever du soleil, la normale de température devra se situer entre 18 et 22C.)  
**timepoint3.setParameters(CLOCK, 12, 30, 20, 24);**   
(À partir de 12h30, la normale de température devra se situer entre 20 et 24C.)    
**timepoint4.setParameters(SS, -60, 16, 18);**    
(À partir d'1h avant le coucher du soleil, la normale de température devra se situer entre 16 et 18C.)   
**timepoint5.setParameters(SS, 0, 17,  19);**   
(À partir du coucher du soleil, la normale de température devra se situer entre 17 et 19C.)  
  
[Programme temporel](https://github.com/LoupHC/controleur-CAPE/blob/master/Images/programme_temporel.png)  
[Rampe 5 minutes](https://github.com/LoupHC/controleur-CAPE/blob/master/Images/ramping_5.png)  
[Rampe 10 minutes](https://github.com/LoupHC/controleur-CAPE/blob/master/Images/ramping_10.png)   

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