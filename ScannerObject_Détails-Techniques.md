# Détails techniques de l'application

## Fonctionnalité : 

### Comment construire l'application via le package Unity :

1. [Importer le package.](https://docs.unity3d.com/Manual/AssetPackages.html)
2. Sélectionner la scène ProjectionExample.
3. [Vérifier les paramètres du projet.](https://docs.microsoft.com/fr-fr/windows/mixed-reality/configure-unity-project) (+ Vérifier que Scripting Backend soit sur IL2CPP)
4. [Build le projet ](https://docs.microsoft.com/fr-fr/windows/mixed-reality/exporting-and-building-a-unity-visual-studio-solution) (🛑 Windows Store dans le tuto -> UWP dans le projet)
5. Une fois [la solution Visual Studio ouverte :](https://docs.microsoft.com/en-us/windows/mixed-reality/using-visual-studio) Choisir Release > x86 > Device. Lancer.

### Comment fonctionne l'application : 

1. Visualiser l'objet à scanner, le curseur vous aide à cibler. L'image projetée est celle que vous allez enregistrer.
2. Faire un AirTap pour enregistrer une première image. L'image projetée se fixe.
3. Patienter jusqu'à ce l'image réapparaisse avec un rayon rouge vous signalant d'où et dans quelle direction vous avez enregistré votre image précédente. 
4. Faire un AirTap pour relancer les images projetées.
5. Recommencer l'opération autant de fois que nécessaire.
6. Pour quitter, ouvrir la main devant l'appareil et fermer l'application.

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
5.(Bis) Pour un meilleur rendu, cliquer sur Shading > None : 

![Rendu](https://github.com/NthnMgns/HoloLens_3D_Reconstitution/blob/master/ImageDoc/Image6.png)

6. Associer la couleur des faces construites au fichier : [lien vidéo tuto](https://www.youtube.com/watch?v=6wP_e37t7PI) 
7. Export Mesh As...

## Technicité : 

### Objet 3D coloré : 

- [Comment un .obj classique s'écrit.](https://fr.wikipedia.org/wiki/Objet_3D_(format_de_fichier))
- Pour colorier cet objet, deux solutions : 
1. [Utilisation de fichier .MTL](https://fr.wikipedia.org/wiki/Material_Template_Library) coloriant par face.
2. Utilisation de fichier .obj étendu coloriant par point (vertice). Pour chaque point défini par v x y z, on ajoute 3 floats r, g et b  appartement à [0,1] caractérisant la couleur. Ainsi chaque point s'écrit v x y z r g b. (Lisible par MeshLab et non par Blender)
- Dans l'application la solution 2 a été choisie. 