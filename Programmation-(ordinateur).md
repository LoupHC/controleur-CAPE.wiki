Pour modifier les paramètres, ouvrez le fichier _Greenhouse_prototype_CAPE_v.1.1.ino_ contenant le programme du contrôleur.
Ensuite, cliquez sur l'onglet Greenhouse_parameter.h

La liste de toutes les variables de contrôle se trouvent dans cet onglet, regroupées par catégorie.  

Pour modifier une variable, changez la valeur située à droite du nom de la variable. Seules les valeurs entières sont acceptées. Les valeurs minimum et maximum sont indiquées dans les paragraphes intitulés "SYNTAX RULES" avant chaque bloc de variables.

## Paramètres généraux
Ces paramètres ne sont définis qu'une seule fois. Ils comprennent :
* le nombre de marqueurs de temps (max 4)
* le nombre de programmes de côtés ouvrants (max 2)
* le nombre paliers par côté ouvrant (max 5)
* le nombre de fournaises et de ventilation (max 2 au total)
* le relais associé à chaque sortie (0 à 7)
* les coordonnées géographiques
* l'heure et la date d'initalisation (À L'HEURE D'HIVER)

![globals](https://github.com/LoupHC/controleur-CAPE/blob/master/Images/Global_parameters.png)

## Variables de contrôle

Ces variables sont prises en compte seulement lors du premier téléchargement. Elles peuvent être modifiées par la suite avec l'interface de programmation.  

![Interface de programmation](https://github.com/LoupHC/controleur-CAPE/blob/master/Images/Programmation.png)

Si vous souhaitez utiliser exclusivement le code pour programmer les paramètres, vous pouvez enlever les marqueurs de commentaire (//) situés avant #define COMPUTER_INTERFACE. 
L'interface de programmation pourra encore être utilisée, mais les paramètres reviendront à ceux définis à chaque reset du contrôleur.  

![Prog_ordi](https://github.com/LoupHC/controleur-CAPE/blob/master/Images/computer_programming.png)

### Index des variables

**#define TP1_TYPE**       (Paramètre "type" du timepoint 1)  
**#define TP1_HOUR**       (Paramètre "heure" du timepoint 1)   
**#define TP1_MN_MOD**      (Paramètre "minute" du timepoint 1   
**#define TP1_HEAT**       (Température de réchauffement du timepoint 1)  
**#define TP1_COOL**      (Température de refroidissement du timepoint 1)  
**#define TP1_RAMP**      (Temps de rampe du timepoint 1)  
**#define TP2...**    (Paramètres du timepoint 2, etc...)  

**#define R1_HYST**     (Hysteresis du premier programme de rollup)  
**#define R1_ROTUP**      (Temps de rotation (vers le haut) du premier programme de rollup)  
**#define R1_ROTDOWN**    (Temps de rotation (vers le bas) du premier programme de rollup)  
**#define R1_PAUSE**     (Temps de pause entre chaque mouvement du premier programme de rollup)  

**#define R1_S1_MOD**      (Modificateur du palier 1 du premier programme de rolup)  
**#define R1_S1_TARGET**    (Incrément cible du palier 1 du premier programme de rolup)  
**#define R1_S2_MOD**      (Modificateur du palier 2 du premier programme de rolup)  
**#define R1_S2_TARGET**    (Incrément cible du palier 2 du premier programme de rolup)  
**#define R1_S3_MOD**     (Modificateur du palier 3 du premier programme de rolup)  
**#define R1_S3_TARGET**  (Incrément cible du palier 3 du premier programme de rolup)  
**#define R1_S4_MOD**       (Modificateur du palier 4 du premier programme de rolup)  
**#define R1_S4_TARGET**    (Incrément cible du palier 4 du premier programme de rolup)  
**#define R1_S5_MOD**      (Modificateur du palier 5 du premier programme de rolup)  
**#define R1_S5_TARGET**    (Incrément cible du palier 5 du premier programme de rolup)  

**#define F1_HYST**        (Hysteresis de la fan 1)  
**#define F1_MOD**     (Modificateur de la fan 1)  

**#define H1_HYST**         (Hysteresis de la fournaise 1)  
**#define H1_MOD**         (Modificateur de la fournaise 1)  

## Overrides

**Ces fonctionnalités sont disponibles en version béta seulement. Soyez à l'affut des bugs.**
Il est également possible de programmer certaines fonctions qui passent par dessus la routine de contrôle habituelle (appelées overrides). Les paramètres de ces overrides sont définis au bas de l'onglet Greenhouse_parameters.h

### Calibration automatique

Cet override envoie la commande aux moteurs de côtés ouvrants d'exécuter un cycle d'ouverture complète ou de fermeture complète si le compteur d'incrément a été à 100% ou à 0% pendant un certain nombre de minutes. Ainsi, on est certain que la position affichée correspond à la limite réelle d'ouverture/fermeture du moteur
(qui doit évidement avoir son propre compteur de tour).  

Pour activer cette fonction, vous devez enlever les marqueurs de commentaires (//) avant les ligne R1_CALIBRATE et/ou R2_CALIBRATE(si vous contrôlez deux côtés ouvrants indépendamments). 
Vous pouvez ensuite définir le temps d'attente entre chaque cycle de calibration en modifiant la valeur de SAFETY_DELAY.  

L'override désactivé devrait ressembler à ça :  

`//#define R1_RECALIBRATE  `  
`//#define R2_RECALIBRATE  `  
`#define SAFETY_DELAY                  30`    
   
L'override programmé et activé (pour 2 côtés ouvrants, aux 30 minutes) devrait ressembler à ça : 

`#define R1_RECALIBRATE  `  
`#define R2_RECALIBRATE  `  
`#define SAFETY_DELAY                  30`    

### Ventilation forcée

L'override de ventilation forcée est un override qui permet de forcer l'aération maximale de la serre, en ouvrant les côtés au maximum et en partant toutes les fans disponibles. Il est programmé pour une durée fixe et s'actionne avec l'interface (Voir : Programmation (interface)).  

Pour activer cette fonction, vous devez enlever les marqueurs de commentaires (//) avant la ligne FULL_VENTILATION. Vous pouvez ensuite définir la durée en minutes du cycle de ventilation en modifiant la valeur de FULL_VENTILATION_DELAY.  

L'override désactivé devrait ressembler à ça :  

`//#define FULL_VENTILATION  `  
`#define FULL_VENTILATION_DELAY                  5`    
  
L'override programmé et activé devrait ressembler à ça : 

`#define FULL_VENTILATION  `  
`#define FULL_VENTILATION_DELAY                  5`  

### Cycle de déshumidification

Avec cet override, il est possible, une fois par jour, à heure fixe, de forcer manuellement l'ouverture des côtés-ouvrants, de la ventilation et/ou d'une fournaise pour assécher l'air ambiant. Ce cycle est optionnel et peut être activé ou désactivé avec l'interface de programmation(Voir : Programmation (interface)).

Pour chaque item inclus dans l'override des deshumidification, on doit indiquer s'il est actif ou non, l'heure/minute de début, l'heure/minute de fin, (pour les côtés ouvrants seulement, l'incrément d'ouverture (en%)) ainsi que la température minimale tolérée dans la serre avant d'interrompre l'override.

Par exemple, un override de déshumidification consistant à partir la fournaise entre 6h-6h15, ouvrir les rollups à 50% entre 6h-6h30, en tolérant une température minimale de 15C, ressemblera à ça : 

`#define HEATER1_DESHUM`  
`#define HEATER1_DESHUM_START_HOUR      6`  
`#define HEATER1_DESHUM_START_MIN       0`  
`#define HEATER1_DESHUM_STOP_HOUR       6`  
`#define HEATER1_DESHUM_STOP_MIN        15`  

`//#define FAN1_DESHUM`(Les marqueurs de commentaires (//) sont mis car la ventilation n'est pas incluse dans le cycle)  
`//#define FAN1_DESHUM_START_HOUR         6`  
`//#define FAN1_DESHUM_START_MIN          0`  
`//#define FAN1_DESHUM_STOP_HOUR          6`  
`//#define FAN1_DESHUM_STOP_MIN           30`  

`#define ROLLUP1_DESHUM`  
`#define ROLLUP1_DESHUM_INCREMENT       50`  
`#define ROLLUP1_DESHUM_START_HOUR      6`  
`#define ROLLUP1_DESHUM_START_MIN       0`  
`#define ROLLUP1_DESHUM_STOP_HOUR       6`  
`#define ROLLUP1_DESHUM_STOP_MIN        30`  

`#define ROLLUP2_DESHUM`  
`#define ROLLUP2_DESHUM_INCREMENT       50`  
`#define ROLLUP2_DESHUM_START_HOUR      6`  
`#define ROLLUP2_DESHUM_START_MIN       0`  
`#define ROLLUP2_DESHUM_STOP_HOUR       6`  
`#define ROLLUP2_DESHUM_STOP_MIN        30`  

`#define DESHUM_MININIM                 15`  

