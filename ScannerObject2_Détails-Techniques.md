# Détails techniques de l'application

## Fonctionnalité : 

### Comment construire l'application via le package Unity :

1. [Importer le package.](https://docs.unity3d.com/Manual/AssetPackages.html)
2. Sélectionner la scène ResearchMode_Demo.
3. [Vérifier les paramètres du projet.](https://docs.microsoft.com/fr-fr/windows/mixed-reality/configure-unity-project) (+ Vérifier que Scripting Backend soit sur IL2CPP)
4. [Build le projet ](https://docs.microsoft.com/fr-fr/windows/mixed-reality/exporting-and-building-a-unity-visual-studio-solution) (🛑 Windows Store dans le tuto -> UWP dans le projet)
5. Une fois la solution Visual Studio ouverte : ouvrir l'explorateur de solutions, cliquer droit sur Package.appxmanifest et l'ouvrir avec un éditeur XML. Ajouter les [lignes 6, 7 et 31](https://github.com/microsoft/HoloLensForCV/blob/master/Samples/ComputeOnDevice/Package.appxmanifest) à votre fichier. Enregistrer.
6. Choisir Release > x86 > Device. Lancer.

### Comment fonctionne l'application : 

1. Visualiser l'objet à scanner. L'image projetée est celle que vous allez enregistrer.
2. Faire un AirTap pour enregistrer une première image. L'image projetée se fixe. Le mot "Scan" apparaît.
3. Patienter jusqu'à ce l'image redevienne dynamique et que le mot "Done" apparaisse. 
4. Recommencer l'opération autant de fois que nécessaire.
5. Pour quitter, ouvrir la main devant l'appareil et fermer l'application.

### Comment récupérer le fichier 3D .obj : 

1. Se connecter au [Windows Device Portal](https://docs.microsoft.com/fr-fr/windows/uwp/debug-test-perf/device-portal-hololens).
2. Suivre : System > File Explorer > AppData > nom_de_l'application > LocalState.
3. Enregistrer screen.obj.

### Comment transformer ce nuage de point en objet avec des surfaces : 

1. [Télécharger MeshLab.](http://www.meshlab.net/)
2. Lancer MeshLab. Fichier > Import Mesh > screen.obj
3. Filters > Remeshing, Simplification, Reconstruction > Surface Reconstruction : Ball Pivoting.
4. Une petite fenêtre s'ouvre, incrémenter une fois world unit. Cliquer sur Apply.
5. Fermer la petite fenêtre.


## Technicité : 

### Récupérer le flux de profondeur : 

Afin de récupérer le flux de profondeur, le casque a été activé en [mode Research](https://docs.microsoft.com/en-us/windows/mixed-reality/research-mode). Pour se faire, on utilise dans le script SensorViewControl l'API de Microsoft pour programmer des applications UWP. On utilise notamment l'interface [_windows.media.capture.frames_](https://docs.microsoft.com/en-us/uwp/api/windows.media.capture.frames) qui permet d'obtenir et d'analyser chaque frame.
Le script est commenté afin de comprendre la démarche.

### Projection d'un pixel dans le référentiel du monde : 

Une fois le flux de profondeur obtenu, il faut ensuite le traiter. Pour chaque coordonnées (i,j) des pixels de l'image, il faut réaliser une transformation pour obtenir le point (x, y, z) correspondant à ce pixel dans le référentiel de la caméra. Il s'agit sur le schéma de la projection _CameraProjectionTransform_.
Une fois ce point calculé, il faut effectuer un changement de référentiel pour obtenir le point dans le référentiel du monde (autrement dit dans celui de l'application). Il s'agit des deux transformations _CameraViewTransform_ et _Transform from SpatialCoordinateSystem_.

![proj](https://user-images.githubusercontent.com/13748721/46889136-8e31d400-ce17-11e8-8df6-b60f4c13d52a.png)

### Obtention des différentes matrices de transformations 

Mathématiquement, un changement de référentiel peut se modéliser par une [matrice de transformation](https://en.wikipedia.org/wiki/Transformation_matrix). On va donc chercher à construire les différentes matrices qui nous permettront de projeter correctement les pixels en points dans le référentiel du monde. 

Certaines données nécessaires pour construire ces matrices sont fournies indirectement via l'HoloLens. En effet, ces données sont enregistrés dans la mémoire de l'appareil qui nous est ensuite permis d'obtenir grâce à ce qu'on appelle des [GUID] (https://fr.wikipedia.org/wiki/Globally_Unique_Identifier). Tous les GUID disponibles pour une image enregistrée par l'HoloLens sont répertoriés dans l'objet _MediaFrameReference_ d'une frame via sa méthode _Properties_.

_Transform from SpatialCoordinateSystem_ : Pour l'obtenir, on capture le référentiel d'origine via une fonction Unity (voir script). Il se caractérise par un objet [_Spatial Coordinate System_](https://docs.microsoft.com/en-us/uwp/api/windows.perception.spatial.spatialcoordinatesystem). On capture ensuite le référentiel à l'instant t du casque via un GUID qui nous renvoie le _Spatial Coordines System_ correspondant. Via la méthode _TryGetTransformTo(SpatialCoordinateSystem)_ on obtient alors la matrice de transformation entre les deux référentiels.

_CameraViewTransform_ : Celle ci est obtenu presque directement par un GUID. Le GUID en question nous retourne un tableau de Bytes qu'il faut convertir en matrice 4x4.

_CameraProjectionTransform_ : Elle a été la plus technique et difficile à obtenir (voir compte rendu hebdomadaire pour retrouver la démarche). En effet, elle n'est pas accessible directement ou indirectement en C#. Néanmoins en C++, la méthode _MapImagePointToCameraUnitPlane_ de la classe _CameraInstinct_ présente dans [HoloLensForCV](https://github.com/microsoft/HoloLensForCV/tree/master/Shared/HoloLensForCV) joue le même rôle et transforme les pixels en points. J'ai donc analysé cette fonction pour obtenir ses caractéristiques et ainsi la reconstruire en C#. (Voir dans les comptes rendus les résultats).

### SensorStreamViewer, pourquoi ? 

Ces fichiers correspondent à ceux de HoloLensForCV et ils permettent d'écrire sur l'HoloLens les résultats de la fonction _MapImagePointToCameraUnitPlane_. Les principales modifications se font des lignes 237 à 283 de FrameRenderer.cpp où je crée un objet _cameraIntrinsics_ me permettant d'appeler la méthode qui nous intéresse. Ensuite, j'écris le résultat de la fonction pour une multitude de points dans un fichier .csv.

### Liens sur lesquels je me suis appuyé : 

#### Documentation Microsoft : 

* https://docs.microsoft.com/en-us/windows/mixed-reality/locatable-camera
* https://docs.microsoft.com/en-us/uwp/api/windows.media.capture.frames

#### Forums : 

* https://github.com/microsoft/HoloLensForCV/issues/38
* https://github.com/microsoft/HoloLensForCV/issues/74
* https://github.com/microsoft/HoloLensForCV/issues/63
* https://github.com/microsoft/HoloLensForCV/issues/64

#### Ainsi que les codes suivants : 

* https://github.com/VulcanTechnologies/HoloLensCameraStream/blob/master/HoloLensCameraStream/Plugin%20Project/VideoCaptureSample.cs 
* https://github.com/akihiro0105/HoloLensResearchmodeDemoWithUnity
* https://github.com/qian256/HoloLensARToolKit/blob/master/ARToolKitUWP-Unity/Scripts/ARUWPVideo.cs 
* https://books.google.fr/books?id=aJZGDwAAQBAJ&pg=PA38&lpg=PA38&dq=MediaFrameSource+hololens&source=bl&ots=RFE5_fnixa&sig=ACfU3U3wECQfewp1RkUf97zFQYTMxJ2sVw&hl=fr&sa=X&ved=2ahUKEwiTh-D1o73jAhUEhRoKHQaGD1IQ6AEwAnoECAkQAQ#v=onepage&q&f=false