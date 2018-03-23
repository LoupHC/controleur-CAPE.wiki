## Paramètres de ventilation

La ventilation compte deux paramètres, un modificateur et un hysteresis.
Le calcul pour définir la température d'activation d'une unité de ventilation est le suivant : 

**température d'activation  = température de refroidissement + modificateur**

Pour l'arrêt de l'unité de ventilation, le même calcul d'hysteresis s'applique que pour les rollups

**température d'arrêt = température d'activation - hysteresis**

## Paramètres de fournaise

Le calcul pour les fournaises utilise les même paramètres (modificateur et un hysteresis). Ici, on utilise la température de réchauffement comme point de référence.  

**température d'activation  = température de réchauffement + modificateur**

Pour l'arrêt des unités de chauffage, vient s'ajouter, plutôt que se soustraire, à la température d'activation.  

**température d'arrêt = température d'activation + hysteresis**

### Exemple:
* La température dans la serre est de 17C  
* La température de réchauffement est de 16C  
* L'hysteresis de la fournaise 1 est de 1C  
* Le modificateur de la fournaise 1 est de -1 

1. Si la température baisse en bas de 15C, la fournaise a dépassé sa température d'activation (16-1), elle s'allume 
2. Si la température remonte en haut de 16C, elle s'éteint  
(16 (température de réchauffement)-1 (modificateur) + 1 (hysteresis))