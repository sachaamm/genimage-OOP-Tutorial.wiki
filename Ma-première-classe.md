## Ma première classe et mon premier objet avec un cas pratique, le type Humain

Je peux donc créer un objet en utilisant le mot clé class
```cs
// Ma classe
class Humain {
  string nom;
  int age;
}

Humain toto; // Mon objet toto de type Humain
```

Comme on peut le voir, la déclaration d'un objet peut se faire via le mot clé class.
Je viens donc créer une classe que je pourrais utiliser à ma guise. J'ai donc créer ici un nouveau Type intitulé "Humain". Ma classe **Humain** contient deux variables, une variable de type primitif **string** intitulé **"nom"** et une variable de type primitif de type **int** intitulé **"age"**. 
J'ai crée plus bas une variable de type **Humain** avec la classe que j'ai crée, intitulé "toto". On peut donc dire que "toto" est un "Humain". Pour reprendre les analogies, la classe Humain serait donc en quelque sorte un objet représentant une notion abstraite, comme par exemple une carte d'identité. La carte d'identité donne les caractéristiques d'un Humain: nom, age, etc... toto lui, est une personne réelle. Donc une classe est à voir comme un modèle, une structure englobant des caractéristiques regroupées autour d'un ensemble constituant ( ici les caractéristique propres à chaque humain ).

## Le constructeur
Nous nous sommes contentés de déclarer notre variable toto de type **Humain** sans lui assigner de valeur. Nous allons lui assigner maintenant une valeur, et pour cela nous allons déclarer dans la classe un constructeur pour pouvoir assigner une valeur à **toto**.

```cs
class Humain {
  string nom;
  int age;
  
  public Humain(string _nom, int _age){
    nom = _nom;
    age = _age;
  }
}

Humain toto = new Humain("TOTO", 15); // toto a maintenant pour variable nom = "TOTO" et age = à 15
```

Le constructeur est utilisé pour assigner les valeur des variables au sein de notre classe **Humain**. Notez que le constructeur est précédé du mot clé **public** qui nous permet d'appeler le constructeur en dehors de la classe 
