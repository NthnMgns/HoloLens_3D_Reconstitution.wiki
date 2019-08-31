# Présentation Générale 

## Environnement Unity 

### Scène 

![Hiérarchie de la scène ](https://github.com/NthnMgns/HoloLens_3D_Reconstitution/blob/master/ImageDoc/ImageUnity2.png)

On a ici 3 objets appartenant à la scène ResearchMode_Demo : 
- Une caméra.
- Un objet Text qui permet d'afficher du texte dans la scène.
- Un objet Quad qui affiche le rendu de la caméra de profondeur. Un script SensorViewControl y est attaché.

### SensorViewControl

Ce script permet dans un premier temps de récupérer le flux de la caméra de profondeur et colorie l'image sortante de cette caméra en fonction de la profondeur : 

![main](https://github.com/NthnMgns/HoloLens_3D_Reconstitution/blob/master/ImageDoc/ImageMain.jpg)

Dans un second temps, le script reconnait les gestes de main (AirTap) et à chaque tap, il enregistre une image de la caméra de profondeur puis projette chaque pixel de cette image dans le référentiel d'origine (celui du monde où se trouve l'HoloLens) :

![ele](https://github.com/NthnMgns/HoloLens_3D_Reconstitution/blob/master/ImageDoc/ImageProjEle.png)

### Critique 

La projection des pixels dans le monde réel n'est malheureusement pas encore fonctionnelle, il existe un décalage entre les projections des différentes images que l'on capture. (voir compte rendu)