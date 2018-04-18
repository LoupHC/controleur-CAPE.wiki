Lors du premier téléchargement du code dans le arduino, la programmation du contrôleur s'effectue via l'IDE de programmation.
Si vous n'avez pas encore installé l'IDE :  
[Arduino IDE - Download](https://www.arduino.cc/en/Main/Software)

Si votre processeur utilise la chip CH340G pour la communication sérielle, vous aurez également besoin de drivers supplémentaires. Si les fichiers du dossier Drivers ne fonctionnent pas, essayez au lien suivant : 
http://www.wch.cn/download/CH341SER_EXE.html

## Programme
Déplacer le dossier Greenhouse_controller_CAPE_v1.0 dans votre sketchbook arduino. Si vous ne savez pas où se trouve votre sketchbook, suivez les instructions suivantes : 
https://community.arduboy.com/t/adding-programs-sketches-to-the-arduino-ide/1133

## Librairies
Pour exécuter le programme, vous devez préalablement déplacer tous les fichiers du dossier "librairies" dans la banque de librairie de votre IDE.

Aperçu des librairies nécessaires: 
- GreenhouseLib : fonctions liées au contrôle du climat
- Timelord : pour calculer le lever/coucher du soleil et les changements d'heure
- OneWire : pour communiquer via le protocole oneWire
- Dallas Temperature : version MODIFIÉE de la librairie originale, pour communiquer avec la sonde DS18B20
- DS3231 : pour communiquer avec le module d'horloge DS3231
- LiquidCrystal_I2C : pour communiquer avec le backpack I2C de l'écran LCD
- Keypad : pour interprèter le clavier matriciel
- Keypad_I2C : pour interprèter le clavier matriciel via la chip PCF8574
- elapsedMillis : optimiser les délais

Si vous n'avez jamais téléchargé une librairie, suivez les instructions à partir de l'onglet Manual Installation :
https://www.arduino.cc/en/Guide/Libraries
