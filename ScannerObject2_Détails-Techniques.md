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


### Projection d'un pixel dans le référentiel du monde : 

![proj](https://user-images.githubusercontent.com/13748721/46889136-8e31d400-ce17-11e8-8df6-b60f4c13d52a.png)

### Obtention des différentes matrices de transformations 

### SensorStreamViewer, pourquoi ? 

