
## Marqueur de temps (timepoint)
Les marqueurs de temps permettent de définir l'évolution souhaitée de la température à l'intérieur de la serre, à travers la journée. Ce sont des moments dans la journée où la température de référence des fournaises et des équipements de refroidissement changent, à une vitesse plus ou moins rapide.
Dans le programme de contrôle, pour chaque marqueur de temps, on doit définir l'heure où débute le marqueur de temps, la nouvelle température de référence des équipements de chauffage et de refroidissement, et la vitesse à laquelle s'effectuera la transition.

### Début de la transition
L'heure où débute le marqueur de temps est définit par 3 paramètres: 
- le paramètre "type"  
- le paramètre "heure"  
- le paramètre "minute"  

La manière de calculer l'heure de début du marqueur de temps définit le "type" du marqueur de temps. En fonction de celui-ci, on peut définir ce moment de 3 manières différentes : 
- relativement au lever du soleil (Type : SR)
- manuellement (entre 00:00 et 23:59) (TYPE : CLOCK)
- relativement au coucher du soleil (Type : SS) 

Si le marqueur de temps est de type SR(sunrise) ou SS(sunset), les paramètres heure et minute s'additionneront à l'heure du lever ou du coucher du soleil pour définir l'heure où débute le marqueur de temps.
Par exemple, si on veut qu'il commence 1h30 avant le lever du soleil, le paramètre heure sera de -1 et le paramètre minute sera de -30.  
À l'inverse, si on veut qu'il débute 1h15 après, le paramètre heure sera 1 et le paramètre minute, 15.

### Température de réchauffement/refroidissement (heatingTemperature, coolingTemperature)
La température de réchauffement est la température de référence pour les éléments de chauffage (fournaises). 
La température de refroidissement est la température de référence pour les éléments de refroidissement (rollups, ventilation). 
L'écart entre ces deux variables est la température "normale" dans laquelle la serre peut se situer sans actionner quoi que ce soit. Elle est généralement plus large le jour que la nuit. 

### Rampe (ramping)
Lors d'une transition entre deux périodes, le paramètre "ramping" ou temps de rampe permet de faire évoluer progressivement les températures de réchauffement et de refroidissement, afin d'éviter de provoquer un choc sur les plants au au contraire, de le provoquer. Le temps de rampe, c'est le nombre de minutes avant que les températures de références augmentent ou diminuent de +0,5C. Par exemple, si la température de refroidissement passe de 22 à 24C entre deux périodes, et que le temps de rampe est de 5 minutes, il faudra attendre 20 minutes avant que la température de refroidissement monte effectivement à 24C.
Le temps de rampe peut être plus ou moins rapide selon l'heure de la journée, il est calculé au début du marqueur de temps.

