Lors du premier téléchargement du code dans le arduino, la programmation du contrôleur s'effectue via l'IDE de programmation.  
Si vous n'avez pas encore installé l'IDE :  
[Arduino IDE - Download](https://www.arduino.cc/en/Main/Software)

Pour modifier les paramètres, ouvrez le fichier _Greenhouse_prototype_CAPE_v.1.1.ino_ contenant le programme du contrôleur.
Ensuite, cliquez sur l'onglet Greenhouse_parameter.h

La liste de toutes les variables de contrôle se trouvent ici, regroupées par catégorie.  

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

## Index des variables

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
