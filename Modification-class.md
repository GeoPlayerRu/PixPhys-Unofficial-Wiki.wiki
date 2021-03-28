The Modification class is a class containing the variables and some functions of your modified object.

# Class variables and functions

***
Class constructor inputs name and original object of your modificated object

`
Modification mod = new Modification(string itemName, string originalItemName);
`
***

# Data

***

## Variables

> **CategoryName** is responsible for in-game category of your object
>
> `
> string someString = "Props";
> Modification Mod = new Modification("Metal Cube","Metal Cube");
> Mod.Data.CategoryName = someString;
> `
>
> **Description** is responsible for in-game description of your object
>
> `
> string someString = "Metal cube, nothing special"

> Modification Mod = new Modification("Metal Cube","Metal Cube");
>
> Mod.Data.Description = someString;
> `

> **Thumbnail** is responsible for in-game icon of your object
>
> `
> Modification Mod = new Modification("Metal Cube","Metal Cube");

> Mod.Data.Thumbnail = mod.LoadSprite("someSprite.png");
> `
>
> **SpawnAction** is responsible for in-game actions of your object

***
