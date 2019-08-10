# Bienvenue

Vous trouverez sur cette page wiki, la documentation des deux applications qui ont été créées lors d'un stage de 2 mois au LIFAT.

# Mission

- A partir des flux des différentes caméras, construire un nuage de points (c-à-d un objet 3D) de l'environnement que l'on souhaite scanner. Ces points doivent appartenir au bon référentiel afin de pouvoir les projeter avec précisions sur l'HoloLens. 
- La finalité serait de pouvoir scanner un objet de plusieurs centimètres avec une précision au millimètre. 

# Applications

Les deux applications ont été réalisées sous Unity 2018.4.2 (🛑 Il est fortement conseillé de conserver cette version)

## ScannerObject

Application fonctionnelle s'appuyant sur les plugins de [MixedRealityToolkit](https://github.com/microsoft/MixedRealityToolkit-Unity) et de [HoloLensCameraStream](https://github.com/VulcanTechnologies/HoloLensCameraStream) pour construire un nuage de points colorés.
Fonctionnelle pour des objets de plusieurs dizaines de centimètre avec une précision non suffisante.

## ScannerObject2

Application UWP (_Universal Windows Platform_) non fonctionnelle utilisant l'[API Microsoft] (https://docs.microsoft.com/en-us/windows/uwp) pour construire un nuage de point. Elle utilise directement les données du flux de la caméra de profondeur, ainsi que les données de position et d'orientation du casque. 

## SensorStreamViewer.zip

Fichers à insérer/remplacer dans HoloLensForCV\Samples\SensorStreamViewer. Ils permetent d'extraire la sortie de la fonction MapImagePointToUnitPlane disponible qu'en C++. Ces données peuvent ensuite servir à identifier cette fonction et la reproduire en C#.