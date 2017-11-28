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
Concrètement, au niveau du code, un programme temporel se déclare de la façon suivante : 
  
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
La pertinence de contrôler ses deux côtés indépendamment peut survenir lorsqu'un des deux côtés est exposé aux vents dominants, pour avoir une ouverture toujours plus grande du côté non-directement exposé. Un système d'ouverture peut actionner autant de moteurs que nécessaire (avec le boitier relais approprié évidemment). 

Les paramètres de base d'un système de côté ouvrant sont les suivants : 

- Hysteresis : (voir fonctionnement en paliers)  
- Temps d'ouverture : temps d'ouverture total en secondes (0-255 secondes)  
- Temps de fermeture : temps de fermeture total en secondes (0-255 secondes)  
- Incréments : unité de mesure de l'ouverture (100 recommandé pour ouverture en pourcentage) 
- Temps de pause : temps de pause entre chaque phase d'ouverture/fermeture (0-255 secondes)  
- Sécurité : pour actionner dispositif de sécurité externe. La variable "sécurité" est un marqueur et n'implique pas d'action en soi (vrai ou faux) 

## Fonctionnement en paliers (rollups)

## Paramètres de ventilation
## Paramètres de fournaise
