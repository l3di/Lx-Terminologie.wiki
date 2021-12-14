## OBJECTIF
Vous introduire à la logique et terminologie de base d'écriture de code.
Comprendre les concepts de classe, instances, variables, méthodes, paramètres, valeurs de retour,...

## CLASSES vs INSTANCES

Une classe, indiqué par le mot clé `class`, est comme un plan d'architecte ou un plan technique d'une machine. Il décrit un concept, un fonctionnement, les spécifications d'une machine mais n'est pas fonctionnel. Ainsi une classe n'a donc pas d'existence dans notre monde 3D.

Pour que notre machine, décrit dans notre plan technique, existe, pour qu'elle soit fonctionnelle, nous devons la produire, l'usiner. En code, nous allons suivre le même principe. Pour pouvoir utiliser ce que nous avons décrit dans une classe, nous allons devoir la "produire". Cette version "produite" de la classe s'appelle une `instance`.

Une classé décrit donc notre machine, et une instance est notre machine fonctionnelle.
Tout comme nous pouvons produire plusieurs copies de la même machine à partir d'un plan, nous pouvons avoir plusieurs instances d'une même classe.

`public class NomDeMaClasse`<br>
`{`

`}`

## VARIABLES & MÉTHODES
Dans une classe, nous décrivons ses spécifications (propriétés et fonctionnalités) à l'aide de **variables** et de **méthodes**.
Dans l'exemple de notre machine:
- les variables décriraient des fait, des données sur la machine (son voltage, ses dimensions, son nom, sa taille,...)
- les méthodes correspondraient à ses fonctionnalités, les actions que la machine peut effectuer.

Une variable est une donnée, une information.
Une méthode est une action.


### UNE VARIABLE
Comme évoqué, une variable est une information, une donnée.
En informatique, une donnée est stocké en mémoire. 

On peut imaginer notre mémoire comme un parking géant, qui accueil toute taille de véhicule. Il n'a cependant qu'une seule taille d'emplacement. Selon la taille de notre véhicule (twingo, break, camionette, camion, semi-remoque, ...) nous allons donc devoir occuper un ou plusieurs emplacements.

Vu que le parking est gigantesque, pour pouvoir facilement retrouver notre véhicule, chaque emplacement a un numéro unique.
En informatique, ce numéro unique permettant d'identifier un emplacement s'appel **une adresse mémoire**.

Utiliser directement une adresse mémoire dans notre code ne serait cognitivement pas pratique, car il faudrait se souvenir à quoi correspond chaque adresse mémoire. De plus, à chaque utilisations de notre application, les emplacements mémoires disponibles ne sont jamais les mêmes, ce serait donc impossible. Ainsi, nous pouvons donner à chaque données que nous voulons stocker, un identifiant, **un nom** de notre choix.
Et c'est le programme qui associera ce nom avec l'emplacement de mémoire qui aura été réservé parmi les emplacements disponibles au moment voulu.

Comme dans notre exemple, en code nous devons également indiquer quelle taille de mémoire nous souhaitons réserver pour pouvoir stocker notre donnée. Cette indication de taille se fait en déclarant le **type de donnée** _(int, float, string, bool, GameObject, Transform, ...)_ que nous souhaitons y stocker. A partir de ce `**type**`, le programme sera en mesure de réserver l'espace mémoire nécessaire.

En code, une variable est donc représenté par un **type** et un **nom** ex. `int nombreDePersonnes`

Le **type** permet ainsi de réserver précisément la mémoire nécessaire pour stocker ce que l'on souhaite.
Le **nom** nous permet de facilement accéder à ce que nous avons stocké.

### LES METHODES (en cours)
Les méthodes sont la description des actions qu'une instance de notre classe peut mener. Ces actions peuvent être des ordres à accomplir ou des questions.