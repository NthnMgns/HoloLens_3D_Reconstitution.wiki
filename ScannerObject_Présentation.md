# Présentation Générale 

## Environnement Unity 

### Scène 

![Hiérarchie de la scène ](https://github.com/NthnMgns/HoloLens_3D_Reconstitution/blob/master/ImageDoc/ImageUnity.png)

On a ici deux objets appartenant à la scène ProjectionExample : 
- Une caméra à laquelle un script C# ProjectionExample est attaché.
- Un objet SpatialMapping.

### ProjectionExample

Il s'agit d'un script inspiré de [HoloLensCameraStream](https://github.com/VulcanTechnologies/HoloLensCameraStream) qui permet de récupérer le flux de la caméra RGB, la position et l'orientation du casque HoloLens. Avec ces données, il projette l'image qui entre dans la caméra holographiquement en face de l'utilisateur. 

![Proj](https://github.com/NthnMgns/HoloLens_3D_Reconstitution/blob/master/ImageDoc/Image2.png)

Afin d'obtenir un nuage de point, il suffit d'ajouter la donnée de profondeur à chaque pixel de l'image projetée. Le traitement du flux de la caméra de profondeur étant complexe à obtenir et difficile à lier spatialement et temporellement au flux de la caméra RGB, j'ai essayé d'utiliser le SpatialMapping de l'HoloLens pour contourner le problème.

### SpatialMapping 

Le [Spatial Mapping](https://docs.microsoft.com/fr-fr/windows/mixed-reality/spatial-mapping) permet à l'HoloLens de créer un maillage de la pièce qui nous entoure. Il créé donc des [colliders](https://docs.unity3d.com/Manual/CollidersOverview.html) pour le sol, les murs, le plafond et pour les objets de la pièce. Il est possible de régler les paramètres de cet objet afin de le rendre plus ou moins précis ou plus ou moins performant. Avec cela, l'application possède donc un collider de l'objet de l'on cherche à scanner.

![Ensemble d'explications](https://github.com/NthnMgns/HoloLens_3D_Reconstitution/blob/master/ImageDoc/Image3.png)

### Combinaison des différentes données 

Maintenant que l'objet à scanner possède un collider à chaque instant t, nous pouvons utiliser l'objet [Raycast d'Unity](https://blog.bfrancois.com/unity-3d-utilisation-des-raycast/). Il prend en entrée un point et une direction et retourne notamment le point d'intersection entre un collider et la droite formée par la direction et le point. En prenant comme point celui de la position du casque et comme direction celle d'un pixel de l'image projetée, le point d'intersection obtenu correspond alors à un point de l'objet dont l'on connait sa position et également sa couleur grâce au pixel.

![Final](https://github.com/NthnMgns/HoloLens_3D_Reconstitution/blob/master/ImageDoc/Image4.png)

En répétant cela pour tous les pixels on obtient un nuage de point coloré de notre objet.