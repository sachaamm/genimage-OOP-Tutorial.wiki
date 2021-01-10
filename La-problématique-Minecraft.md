## L'utilité de la Programmation Orientée Objet illustré par un cas concret : "la problématique Minecraft"
Nous sommes en droit de nous demander l'utilité de l'approche de la Programmation orientée objet. Nous pouvons aborder l'exemple de **la problématique Minecraft**. Minecraft est un jeu de type sandbox, où le joueur façonne l'environnement bloc par bloc. Le joueur vient modifier cet environnement de bloc existant, et le jeu doit donc stocker cet environnement de bloc en considérant chaque l'existence de chacun des blocs à une position donnée.

... On aura une méthode pour ajouter un bloc en mettant la valeur du booléen à la position 3D correspondante pour signaler la présence d'un bloc à un endroit



On peut donc considérer cet environnement de blocs enregistré sommairement comme une liste de Vector3

```cs
// Vector3 commence par une majuscule, il ne s'agit pas d'un type primitif !
List<Vector3> blocs = new List<Vector3>(); 
```
Cette méthode à l'avantage d'être concise et simple à utiliser. Lorsqu'on rajoutera un bloc dans l'environnement, on ajoutera un Vector3 qui correspondra a la position x,y et z du bloc en question.

En revanche, l'utilisation d'un Vector3 n'est pas optimal quand on sait qu'un Vector3 est un objet contenant une position x,y et z flottante. Or, les blocs dans Minecraft sont positionnés sur des valeurs discrètes, ( comme dans une grille ou le nombre de possibilités est restreint, contrairement à un nombre flottant qui peut venir se positionner sur des positions flottantes c'est à dire n'importe ou ). Heureusement il existe pour nous une solution, il s'agit du Vector3Int. 
On aura donc 
```cs
// Vector3Int commence par une majuscule, il ne s'agit pas d'un type primitif !
List<Vector3Int> blocs = new List<Vector3Int>(); 
```

Pour avoir des performances plus effectives, on peut également utiliser un tableau en plusieurs dimensions plutôt qu'une liste.
On peut donc considérer cet environnement de blocs enregistré comme un tableau de int à 3 dimensions, puisque comme expliqué précedemment les blocs dans Minecraft sont positionnés sur des valeurs discrètes, ( comme dans une grille ou le nombre de possibilités est restreint ).
On pourrait donc résumer les blocs ainsi:
```cs
// int et bool sont quant à eux des types primitifs
int worldSideSize = 256;
bool[,,] blocs = new bool [worldSideSize,worldSideSize,worldSideSize];
```

La variable **blocs** est donc un tableau en 3 dimensions, où chaque dimension du tableau enregistre **worldSideSize** valeurs de booléen. 
L'utilisation du booléen détermine la présence ou l'absence d'un bloc à un point. La variable blocs contiendra donc 256 * 256 * 256 possibilités soit un total de
**16777216 entrées**.

Le tableau **blocs** enregistre chaque bloc via un booléen correspondant à la présence ou l'absence d'un bloc à une position 3D ( x,y,z ). On souhaite que par défaut aucun bloc ne soit présent, c'est à dire que toutes les valeurs soit égales à false. 
On va donc itérer au sein de ce tableau dans ces 3 dimensions pour initialiser chaque valeur du tableau et initialiser sa valeur pour la mettre à false.
```cs
for(int x=0; x < worldSideSize; x++){
  for(int x=0; x < worldSideSize; x++){
    for(int x=0; x < worldSideSize; x++){
      blocs[x,y,z] = false;
    }
  }
}
```

Je peux imaginer également une fonction d'ajout de blocs à une position donnée. Supprimer un bloc à une position reviendrait à définir la valeur de l'entrée de blocs à la position x,y,z à false, quand la création de bloc reviendrait à mettre la valeur de cette entrée x,y,z à true.

```cs
void CreateBlockAtPosition(int x, int y, int z){
  blocs[x,y,z] = true;
}

void RemoveBlockAtPosition(int x, int y, int z){
  blocs[x,y,z] = false;
}
```

Imaginons maintenant que je souhaite attribuer une couleur à un bloc, je vais devoir également définir un tableau à 3 dimensions intitulées **blocsColors**
```cs
int worldSideSize = 256;
bool[,,] blocs = new bool[worldSideSize,worldSideSize,worldSideSize];
Color[,,] blocsColors = new Color[worldSideSize,worldSideSize,worldSideSize];
```

J'ai maintenant 2 tableaux à 3 dimensions à gérer parallèlement. Un contient l'existence ou non d'un bloc à une position (blocs) et un autre correspond aux couleurs des blocs de mon univers. Ce principe crée plusieurs problèmes et n'est pas une bonne approche pour plusieurs raisons. Je vais devoir gérer en parallèle 2 tableaux et des erreurs peuvent ainsi se produire. Laissez moi illustrer ce principe avec un cas d'usage. 
Je souhaite récupérer la couleur d'un cube à une position pour l'afficher. Mais, suite à un oubli, je n'ai pas encore défini la valeur de la couleur du bloc à cette position. 
Quand j'essaierai d'afficher un cube et d'accéder à sa valeur, je vais donc avoir un NullPointerException.

```cs
Color GetBlockColorAtPosition(int x, int y, int z){
  return blocsColors[x,y,z]; 
  // Comme la valeur n'a encore jamais été initialisée, elle renverra sa valeur par défaut
  // c'est à dire pour ce cas : null !!!...
}
```

Donc si je souhaite afficher une couleur non définie donc nulle, je risque d'avoir des erreurs plus tard.
Je n'ai donc pas obéit à une règle de programmation, **la règle de non-divergence**. Utiliser plusieurs tableaux ou variables pour représenter un même objet ( ici les blocs: leur présence à une position et leur couleur ) doit être **centralisé dans un contexte commun pour éviter de créer de la complexité accidentelle** au sein du code et se trouver dans un stade où des bugs/incohérences se produiront quand certaines variables auront été mises à jour quand d'autres ne l'auront pas été. Cette non centralisation va donc créer une perte de cohérence. (leurs états vont évoluer dans un état différé alors qu'on devait se garantir synchronisé) 
Ce contexte commun va être **un objet que nous allons définir** pour centraliser la complexité. **Et dans cette optique de centralisation de la complexité, la programmation orientée objet va venir à notre rescousse.**