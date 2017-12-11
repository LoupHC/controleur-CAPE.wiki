Bienvenue sur le guide de l'utilisateur du **Contrôleur-avec-pas-de-nom**, un outil développé par et pour les membres de la CAPÉ (Coopérative pour l'agriculture de proximité écologique) pour permettre aux agriculteur.trice.s de proximité d'automatiser leurs serres à une fraction du coût du marché.

Le code, les schémas et les plans nécessaires à la conception de ce contrôleur sont certifiés _open-source_, donc appartiennent au domaine public. Ils peuvent être utilisés, modifiés, hackés, par n'importe qui, pour n'importe quoi, tant que les termes de la [license GPL](https://www.gnu.org/licenses/quick-guide-gplv3.fr.html) sont respectés. Aucune garantie n'est offerte quant à l'utilisation du présent code.

Ce wiki a pour but de détailler les différentes fonctions de contrôle développées actuellement.

## Aperçu des fonctionnalités

Le **Contrôleur-avec-pas-de-nom** dispose de fonctionalités permettant : 
- de définir jusqu'à 5 périodes horaires permettant de faire évoluer la température normale au courant de la journée
- de contrôler l'ouverture et la fermeture de moteurs de côtés ouvrants, avec possibilité d'utiliser un programme distinct pour chaque côté de la serre (deux modes de contrôle sont disponibles, un présentement à l'essai, l'autre disponible de manière expérimentale)
- d'actionner un ou deux systèmes de ventilation
- d'actionner une ou deux fournaises

Le programme supporte une seule sonde de température (DS18B20) et un seul module d'horloge (DS3231) pour le moment.