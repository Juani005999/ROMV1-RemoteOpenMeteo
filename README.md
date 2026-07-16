# ROM : Remote Open Meteo
Station météo DIY sur base arduino avec driver ASCOM.<br />

La station vous permet d'obtenir les données de température, pression et d'humidité.

Elle peut fonctionner de manière autonome via un écran oled ou être reliée en USB à un ordinateur et remonter les données pour exploitation dans les logiciels type N.I.N.A.

Il est à noter que N.I.N.A inscrit les valeurs dans les entêtes des fichiers images, vous pourrez donc consulter à postériori les conditions de shoot de votre session.

Il est possible de réaliser la station de deux manières :
- ROM V1 : BME280 (coût estimé environ 30€)
- ROM V1 : BMP280 + DHT (coût estimé environ 15€)

![ROM_V1](images/ROMV1.png)

![ROM_V1_bis](images/ROMV1_Scope.png)

## Matériel
- carte arduino D1 mini + pcb minni : obligatoire si utilisation des 3D du boîtier fourni
- capteur bme280 ou bmp280 + DHT
- bouton poussoir
- écran oled 0,96" i2c
- câbles dupont
- boîtier imprimé 3d

## Assemblage
L'écran et les capteurs (bme280 ou bmp280) se connectent sur les pins SDA/SCL de la carte arduino : SDA = D2, SCL = D1
Dans le cas de l'utilisation d'un DHT, vous pouvez connecter la pin Data sur la pin D7 de la carte arduino

Souder la carte D1 mini sur la carte PCB mini, connecter les capteurs comme indiqué précédemment.

![ROM_cablage](images/ROMV1_Cablage.jpg)


## Firmware :
Dans l'environnement de développement arduino IDE, ajouter les bibliothèques suivantes :
Adafruit BME280 library
 ou
Adafruit BMP280 library et DHT sensor library
(ces bibliothèques sont directement disponibles de puis le gestionnaire de bibliothèque.)

Dans votre Arduino IDE, installez la librairie "ROM_V1_LIB.zip" via l'installation de librairies ZIP
![Arduino_Install_Lib](images/Firmware_Install_Lib.png)

Pour utiliser la librairie, sélectionnez votre board, puis ouvrez les exemples et sélectionnez le sketch correspondant à votre modèle
![Arduino_Use_Lib](images/Firmware_Use_Lib.png)

Renseigner les pins associées au bouton et au capteur DHT si utilisé
![ROM_V1_pins](images/Firmware_Pins.png)


Téléverser le code sur la carte.
> [!Tip]
> le bouton sert allumer/éteindre l'écran pour limiter la pollution lumineuse de celui-ci.

## Driver ASCOM
Lancez l'installeur "Remote Open Meteo Setup.exe" pour installer le driver ASCOM sur votre poste.\
Une fois l'installation effectuée, vous pourrez utiliser le module ROM dans vos applications habituelles.

## Utilisation
Dans N.I.N.A, aller dans "Weather" et sélectionner "Remote Open Meteo" puis dans paramètres, sélectionner le port COM auquel est relié la station
![ROM_V1_nina](images/ROMV1_Nina.png)

Appuyer sur ***Connecter***
