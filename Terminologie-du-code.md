## OBJECTIF
Vous introduire à la logique et terminologie de base d'écriture de code.
Comprendre les concepts de classe, instances, variables, méthodes, paramètres, valeurs de retour,...

## CLASSES vs INSTANCES

Une classe, indiqué par le mot clé `class`, est comme un plan d'architecte ou un plan technique d'une machine. Il décrit un concept, un fonctionnement, les spécifications d'une machine mais n'est pas fonctionnel. Ainsi une classe n'a donc pas d'existence dans notre monde 3D.

Pour que notre machine, décrit dans notre plan technique, existe, pour qu'elle soit fonctionnelle, nous devons la produire, l'usiner. En code, nous allons suivre le même principe. Pour pouvoir utiliser ce que nous avons décrit dans une classe, nous allons devoir la "produire". Cette version "produite" de la classe s'appelle une `instance`.

Une classé décrit donc notre machine, et une instance est notre machine fonctionnelle.
Tout comme nous pouvons produire plusieurs copies de la même machine à partir d'un plan, nous pouvons avoir plusieurs instances d'une même classe.


## VARIABLES vs MÉTHODES
Dans une classe, nous décrivons ses spécifications (propriétés et fonctionnalités) à l'aide de **variables** et de **méthodes**.
Dans l'exemple de notre machine:
- les variables décriraient des fait, des données sur la machine (son voltage, ses dimensions, son nom, sa taille,...)
- les méthodes correspondraient à ses fonctionnalités, les actions que la machine peut effectuer.

Une variable est une donnée, une information.
Une méthode est une action.


## UNE VARIABLE (en cours)
Comme évoqué juste avant, une variable est une information, une donnée.
En informatique, une donnée est stocké en mémoire. Et chaque byte de mémoire a une adresse afin que nous puissions retrouver là ou se trouve la donnée.
Un peu comme une place de parking dans les grand complexes de parkings, ont une numéro
Pour accéder à cette donnée en mémoire il nous faut donc avoir une adresse vers cet espace mémoire


En code, une variable est représenté par un type et un nom.
ex. `int nombreDePersonnes`
Le type permet de réserver précisément la mémoire nécessaire pour stocker ce que l'on souhaite.
Le nom nous permet de facilement utiliser cette information dans notre code.

Nous venons de présenter une variable comme une donnée, une information.
C# est un langage strict, cela signifie qu'il est attendu de notre part que nous indiquions pour chaque variable le type d'info