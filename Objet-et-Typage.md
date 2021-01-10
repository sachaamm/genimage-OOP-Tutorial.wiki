## Qu'est ce qu'un objet
Si on veut parler d'objet en langage informatique, il est nécessaire de parler d'abord de la notion de primitive. Pour parler de la notion de primitive il est nécessaire de parler de la notion de type. 

## Type : type primitif et objet
On peut facilement définir ce qu'est un type via une déclaration de variable. Une déclaration de variable s'effectue ainsi si on reste dans le cadre du langage C#

```cs
int uneVariable;
```
Ma déclaration de variable est effectuée ici par 3 éléments
**int**: le type de ma variable
**uneVariable**: le nom que je donne à cette variable de type int
**;**: le séparateur pour terminer ma déclaration
Ma variable est donc de type int. On distingue les types primitifs des objets. Tout d'abord, laissez moi revenir sur ce qu'est un type primitif. Un type primitif est un 
type élémentaire, c'est à dire que si on fait l'analogie d'un langage informatique à un langage conventionnel, une bonne analogie serait de faire correspondre aux primitifs les lettres d'un langage, quand les objets correspondraient à des mots.
Un mot est composé de lettres, c'est à dire qu'un objet est composé de primitifs, ou de sous objets. Un type primitif est le type le plus élémentaire qui soit, c'est à dire qu'il n'est consitué d'aucun sous objet. 
Voici un exemple de type prmitifs dans le langage C# : 
- **int** : un nombre entier ( ex : -1,0,1,2,3,4... )
- **float** : un nombre à virgule ( ex : 3.14f )
- **byte** : un nombre entier allant de 0 à 255 ( ex : 3 )
- **bool** : un booléen qui correspond à deux statuts possible, vrai ou faux ( ex: true )
- **char** : un caractère ( ex : 'c' )
- **string** : une chaine de caratère ( ex : "Bonjour" )
L'exemple du type primitif string peut être confusant puisqu'une string est une chaîne de caractères, elle est donc une primitive comportant d'autres primitives ! 
En Java par exemple, String est un objet. Pourtant en C#, une string est bien un type primitif. 
A savoir : un type primitif commence toujours par une minuscule. Un objet quant à lui, commence usuellement par une majuscule, et il est fortement déconseillé de définir des objets sans respecter cette règle. La coloration syntaxique de votre IDE ( comme par exemple Visual Studio ) vous permet également via la coloration syntaxique de différencier un type "primitif" d'un objet. 
Si on résume : 
- Les types primitifs sont les types élémentaires, contrairement aux objets qui sont des agglomérats de primitifs / sous-objets.
- Un objet commence par une majuscule quant un type primitif commence par une minuscule
- La coloration syntaxique de certains IDE permettent de distinguer les types primitifs des objets.
- La notion de type regroupe les types primitifs et les objets