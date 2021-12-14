# Conventions de nommage
## PascalCase
Toute première lettre d'un nouveau mot est en majuscule, le reste en minuscule.
ex. `BeauMaisFroidMaisBeau`

## camelCase
Toute première lettre d'un nouveau mot est en majuscule, le reste en minuscule**, sauf la toute première lettre du nom.**
ex. `beauMaisFroidMaisBeau`

## snake_case
Tous les mots sont séparés par un underscore et tout est en minuscule.
ex. ex. `beau_mais_froid_mais_beau`

# Conventions en C# dans Unity
## Classes
**Convention**: PascalCase.<br>
**Vocabulaire**: Noms/substatifs, pas de verbes.<br>
ex. Player, PlayerController, Spawner, ...<br>
_éviter: ControlPlayer, Spawn_
## Méthodes
**Convention**: PascalCase. <br>
**Vocabulaire**: Verbes, car il s'agit d'actions.<br>
_ex. Jump(), Run(), Take(), Shoot(), Move(), Launch()..._<br>

! Pour les paramètres d'une méthode, utilisez le camelCase.
```csharp
void Jump(float height)
{
}
void ApplyDamage(int damagePoints)
{
}
void MoveBetween(Vector3 startPosition, Vector3 endPosition)
{
}

```

/!\ Pour des méthodes retournant un booléen (réponse oui/non), il faut que le nom de la méthode pose la question.<br>
_ex. IsJumping, HasWeapon, IsShooting, AnyWarriorAlive(),..._

## Variables
**Convention**: camelCase.
**Vocabulaire**: PAS de verbes, sinon libre.

/!\ Pour des variable booléennes (true/false), il faut que le nom de la variable établi le fait.<br>
_ex. isJumping, hasWeapon, isShooting,..._

## Constantes
**Convention**: PascalCase.
**Vocabulaire**: Noms/substatifs, pas de verbes.