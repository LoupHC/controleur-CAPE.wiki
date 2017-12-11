
## Marqueur de temps (timepoint)
Les marqueurs de temps permettent de définir l'évolution souhaitée de la température à l'intérieur de la serre, à travers le temps. Ils peuvent être définis de 3 manières : 
- relativement au lever du soleil (60 minutes avant à 60 minutes après) 
- manuellement (entre 00:01 et 23:59) 
- relativement au coucher du soleil (60 minutes avant à 60 minutes après) 
 
Chaque marqueur de temps permet de définir une nouvelle plage de température normale. Les deux extrêmes de cette plage sont la température de réchauffement et la température de refroidissement. 

### Température de réchauffement/refroidissement (heatingTemperature, coolingTemperature)
La température de réchauffement est la température de référence pour les éléments de chauffage (fournaises). 
La température de refroidissement est la température de référence pour les éléments de refroidissement (rollups, ventilation). 
L'écart entre ces deux variables est la température "normale" dans laquelle la serre peut se situer sans penser actionner quoi que ce soit. Elle est généralement plus large le jour que la nuit. 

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
  
![Programme temporel](https://github.com/LoupHC/controleur-CAPE/blob/master/Images/programme_temporel.png)  


### Rampe (ramping)
Lors d'une transition entre deux périodes, la fonction **ramping** permet de faire évoluer progressivement les températures de réchauffement et de refroidissement, afin d'éviter de provoquer un choc sur les plants. Le temps de rampe, c'est le nombre de minutes avant que les températures de références augmentent ou diminuent de +0,5C. Par exemple, si la température de refroidissement passe de 22 à 24C entre deux périodes, et que le temps de rampe est de 5 minutes, il faudra attendre 20 minutes avant que la rempérature de refroidissement monte effectivement à 24C.   

![Rampe 5 minutes](https://github.com/LoupHC/controleur-CAPE/blob/master/Images/ramping_5.png)  
![Rampe 10 minutes](https://github.com/LoupHC/controleur-CAPE/blob/master/Images/ramping_10.png)   
