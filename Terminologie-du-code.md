# OBJECTIF
Vous introduire à la logique et terminologie de base d'écriture de code.
Comprendre les concepts de classe, instances, variables, méthodes, paramètres, valeurs de retour,...

# CLASSES
## CONCEPT & DÉCLARATION
Une classe, indiqué par le mot clé `class`, est comme un plan d'architecte ou un plan technique d'une machine. Il décrit un concept, un fonctionnement, les spécifications d'une machine mais n'est pas fonctionnel. Ainsi une classe n'a donc pas d'existence dans notre monde 3D.

La déclaration d'une classe est composé de 4 éléments:
- son accessibilité
- le mot clé class
- le nom que l'on souhaite lui donner
- son corps = son contenu
```csharp
public class NomDeMaClasse
{

}
```
### ACCESSIBILITÉ
Nous reviendrons plus tard sur la notion d'accessibilité.

### NOM DE LA METHODE
Selon le langage de programmation utilisé, nous suivons d'autres conventions de nomenclature.
En C#, une classe commence toujours par une majuscule `class Player`. Si elle est composée de plusieurs mots, tous les mots sont attachés, mais chaque première lettre d'un mot est en majuscule `class PlayerController`.

Cette écriture s'appel le **PascalCase**.

### CORPS DE LA CLASSE
Le corps de la classe est déclaré entre parenthèses suivant son nom. Elle contiendra toutes ses données et actions.

# INSTANCES
Pour que notre machine, décrit dans notre plan technique, existe, pour qu'elle soit fonctionnelle, nous devons la produire, l'usiner. En code, nous allons suivre le même principe. Pour pouvoir utiliser ce que nous avons décrit dans une classe, nous allons devoir la "produire". Cette version "produite" de la classe s'appelle une `instance`.

Une classe décrit/défini donc notre machine, et une instance est notre machine fonctionnelle.
Tout comme nous pouvons produire plusieurs copies de la même machine à partir d'un plan, nous pouvons avoir plusieurs instances d'une même classe.

# VARIABLES & MÉTHODES
Dans une classe, nous décrivons ses spécifications (propriétés et fonctionnalités) à l'aide de **variables** et de **méthodes**.
Dans l'exemple de notre machine:
- les variables décriraient des fait, des données sur la machine (son voltage, ses dimensions, son nom, sa taille,...)
- les méthodes correspondraient à ses fonctionnalités, les actions que la machine peut effectuer.

Une variable est une donnée, une information.
Une méthode est une action.


## UNE VARIABLE
Comme évoqué, une variable est une information, une donnée.
En informatique, une donnée est stocké en mémoire. 

On peut imaginer notre mémoire comme un parking géant, qui accueil toute taille de véhicule. Il n'a cependant qu'une seule taille d'emplacement. Selon la taille de notre véhicule (twingo, break, camionette, camion, semi-remoque, ...) nous allons donc devoir occuper un ou plusieurs emplacements.

Vu que le parking est gigantesque, pour pouvoir facilement retrouver notre véhicule, chaque emplacement a un numéro unique.
En informatique, ce numéro unique permettant d'identifier un emplacement s'appel **une adresse mémoire**.

Utiliser directement une adresse mémoire dans notre code ne serait cognitivement pas pratique, car il faudrait se souvenir à quoi correspond chaque adresse mémoire. De plus, à chaque utilisations de notre application, les emplacements mémoires disponibles ne sont jamais les mêmes, ce serait donc impossible. Ainsi, nous pouvons donner à chaque données que nous voulons stocker, un identifiant, **un nom** de notre choix.
Et c'est le programme qui associera ce nom avec l'emplacement de mémoire qui aura été réservé parmi les emplacements disponibles au moment voulu.

L'utilisation permet donc de référencer ce que nous avons stocker en mémoire

Comme nous devons indiquer le gabarit de notre véhicule dans notre exemple, en code nous devons également indiquer quelle taille de mémoire nous souhaitons réserver pour pouvoir stocker notre donnée. Cette indication de taille se fait en déclarant le **type de donnée** _(int, float, string, bool, GameObject, Transform, ...)_ que nous souhaitons y stocker. A partir de ce **type**, le programme sera en mesure de réserver l'espace mémoire nécessaire.

En code, une variable est donc représenté par un **type** et un **nom** ex. `int nombreDePersonnes`

Le **type** permet ainsi de réserver précisément la mémoire nécessaire pour stocker ce que l'on souhaite.
Le **nom** nous permet de facilement accéder à ce que nous avons stocké.

## LES METHODES
Les méthodes sont la description des actions qu'une instance de notre classe peut mener.
La déclaration d'une méthode est composée de 4 parties:
- un type de retour
- un nom
- des paramètres (ou non)
- un corps



### TYPE DE RETOUR (return type)
<br>Les actions que l'on peut effectuer sont soit:
- des ordres à accomplir, ou
- des questions.

La différence entre une question et un ordre, est l'attente d'une réponse. Dans le cas d'un ordre, aucune réponse n'est attendu. Tandis que pour une question, l'objectif est bien de recevoir une réponse à notre question.
Cette différence se fait par l'indication du type de retour. Ce type de retour attendu est indiqué devant le nom de la méthode.

exemple d'un ordre: Saute! 
```csharp
void Jump()
``` 
lit. `néant Saute()`. **Aucune réponse** n'est attendue, d'où le **void** (_néant_) qui précède le nom de la méthode lors de sa déclaration

exemple d'une question: A sauté? 
```csharp
bool HasJumped()
```
lit. 'booléen A_Sauté()'. **Une réponse oui/non** est attendue, d'où le **bool** (_booléen_) qui précède le nom de la méthode lors de sa déclaration

### NOM DE LA METHODE
Selon le langage de programmation utilisé, nous suivons d'autres conventions de nomenclature.
En C#, une méthode commence toujours par une majuscule `Jump()`. Si elle est composée de plusieurs mots, tous les mots sont attachés, mais chaque première lettre d'un mot est en majuscule `HasJumped()`.

Cette écriture s'appel le **PascalCase**.

### PARAMETRES
Pour certaines méthodes, il peut également être nécessaire de fournir des précisions pour l'exécution de l'action.
On pourrait reprendre notre exemple du saut, mais pour lequel on devrait préciser à quelle hauteur le saut doit être effectué.

exemple d'un ordre: Saute à 0.5 mètres!

Les précisions, appelés paramètres, sont indiqué entre les parenthèses qui suivent le nom de la méthode.
L'appel d'une telle méthode avec des paramètres se ferait de la manière suivante:
```csharp
Jump(0.5);
``` 
La déclaration/définition de cette méthode devrait alors être comme suit:
```csharp
void Jump(float height)
``` 
lit. néant Saute(hauteur en virgule flottante)
Mais on peut très bien avoir plusieurs paramètres:
```csharp
void Jump(float height, float distance)
``` 

### CORPS DE LA METHODE (method body)
Le corps de la méthode défini le contenu d'une méthode, les actions concrètes qui seront menées quand cette méthode est appelée. Ce corps de méthode est indiqué entre parenthèses, à la suite de sa signature.
```csharp
//ORDRE
void Jump()
{
    //Corps de ma méthode
}

//QUESTION
bool HasJumped()
{
    return false;
}
```
Quand une méthode a un type de retour différent de `void`, il doit obligatoirement renvoyer une réponse et donc contenir la commande `return`.
Ce mot clé mets fin à la méthode et renvoi une réponse. Dans notre exemple, elle répondra toujours `false`.

Dans une méthode ayant un retour `void`, ce mots clé peut également être utiliser pour mettre prématurément fin à la méthode, mais elle ne sera suivi de rien.
```csharp
void Jump()
{
    // Partie du corps de la méthode qui sera exécuté à l'appel de Jump()
    return;
    // Partie du corps de la méthode qui ne sera jamais exécuté, car le return mets fin à la méthode à la ligne précédente
}
```

