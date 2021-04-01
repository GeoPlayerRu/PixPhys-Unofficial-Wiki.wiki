The Modification class is a class containing the variables and some functions of your modified object.  

# Functions  
## Constructor
**Class constructor** takes name of item and name of original item:  
```C#
Modification ModItem = new Modfication("Something","Brick");   
```
## Loading resources
Modification class has some functions related to loading resources from the outside.  
```C#
ModItem.LoadSprite(string Path, int PixelsPerUnit = 10, FilterMode filterMode = FilterMode.Point); // Used for loading sprite
ModItem.LoadTexture(string Path, FilterMode filterMode = FilterMode.Point); // Used for loading texture
ModItem.LoadSound(string path); //Used for loading sound (AudioClip)
// Note that arguments with '=' sign can be omitted.
```
## Instantiating  
Something
# Data
See [SpawnableData](https://github.com/GeoPlayerRu/PixPhys-Unofficial-Wiki/wiki/SpawnableData-Class)