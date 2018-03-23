
## Marqueurs de temps (timepoints)
Les marqueurs de temps permettent de définir l'évolution souhaitée de la température à l'intérieur de la serre, à travers la journée. Ce sont des moments dans la journée où la température de référence des fournaises et des équipements de refroidissement changent, à une vitesse plus ou moins rapide.
Dans le programme de contrôle, pour chaque marqueur de temps, on doit définir l'heure où débute le marqueur de temps, la nouvelle température de référence des équipements de chauffage et de refroidissement, et la vitesse à laquelle s'effectuera la transition.

### Moment de la transition
L'heure où débute le marqueur de temps est définit par 3 paramètres: 
- le paramètre "type"  (syntaxe : **TP_TYPE**)  
- le paramètre "heure"  (syntaxe : **TP_HOUR**)  
- le paramètre "minute"  (syntaxe : **TP_MN_MOD**)  

La manière de calculer l'heure de début du marqueur de temps définit le **type** du marqueur de temps. En fonction de celui-ci, on peut définir ce moment de 3 manières différentes : 
- relativement au lever du soleil (Type : SR)
- manuellement (entre 00:00 et 23:59) (TYPE : CLOCK)
- relativement au coucher du soleil (Type : SS) 

Si le marqueur de temps est de type SR(sunrise) ou SS(sunset), les paramètres **heure** et **minute** s'additionneront à l'heure du lever ou du coucher du soleil pour définir l'heure où débute le marqueur de temps.  
Par exemple, si on veut qu'il commence 1h30 avant le lever du soleil, le paramètre heure sera -1 et le paramètre minute, -30.  
À l'inverse, si on veut qu'il débute 1h15 après, le paramètre heure sera 1 et le paramètre minute, 15.

Si le marqueur de temps est de type CLOCK, les paramètres heure et minute correspondent au moment où débute le marqueur de temps.  
Par exemple, si on veut qu'il commence à 12h30, on règlera le paramètre heure à 12 et le paramètre minute à 30.   
 
Les marqueurs de temps doivent être successifs, le marqueur de temps 3 ne peut pas survenir avant le marqueur de temps 2.

### Température de réchauffement/refroidissement (heatingTemperature, coolingTemperature)
La **température de réchauffement** est la température de référence pour les éléments de chauffage (fournaises).  
(syntaxe : **TP_HEATT**)   
La **température de refroidissement** est la température de référence pour les éléments de refroidissement (rollups, ventilation).
(syntaxe : **TP_COOLT**)    
Ces équipements se positionnent par rapport à leur température de référence avec leur modificateur.  
L'écart entre ces deux variables est la température "normale" dans laquelle la serre peut se situer sans actionner quoi que ce soit. 

### Temps de rampe (ramping)
Lors d'une transition entre deux périodes, le paramètre "ramping" ou **temps de rampe** (syntaxe : **TP_RAMP**) permet de faire évoluer progressivement les températures de réchauffement et de refroidissement, ou au contraire, rapidement, pour susciter une réponse physiologique des plants. Le temps de rampe, c'est le nombre de minutes avant que les températures de références augmentent ou diminuent de +0,5C. Par exemple, si la température de refroidissement passe de 24 à 18C entre deux périodes, et que le temps de rampe est de 5 minutes, il faudra attendre 1h avant que la température de refroidissement passe effectivement à 18C.

Le temps de rampe est calculé au début du marqueur de temps.