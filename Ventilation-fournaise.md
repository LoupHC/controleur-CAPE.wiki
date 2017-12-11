## Paramètres de ventilation

La ventilation compte deux paramètres, un modificateur et un hysteresis.
Le calcul pour définir la température d'activation d'une unité de ventilation est le suivant : 

**température d'activation  = température de refroidissement + modificateur**

Pour l'arrêt de l'unité de ventilation, le même calcul d'hysteresis s'applique que pour les rollups

**température d'arrêt = température d'activation - hysteresis**

### Programmation
Si on indique :  
**#define F1_HYST         1  
#define F1_MOD          3**  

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
**#define H1_HYST         2  
#define H1_MOD          -1**  

Les paramètres suivants vont s'appliquer  :  
Modificateur : -1C (s'applique à la température de réchauffement)  
Hysteresis : 2C