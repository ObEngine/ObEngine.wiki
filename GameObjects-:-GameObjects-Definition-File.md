When you create a GameObject Class, there is only one mandatory file : The GameObject Defintion File (GODF), its file extension is .obj.vili

Here's the minimal GODF content for a GameObject Class named "SampleObject" :

`SampleObject.obj.vili`

```qml
SampleObject:
```

The location of that file must be : `Data/GameObjects/SampleObject/SampleObject.obj.vili`

There is currently 4 components available for GameObjects : 

```
(A)nimator Component :
    String (path) : Path to the Animator root directory
(C)ollider Component :
    Unit<?> (unit) : Unit of all the points of the polygon Collider
    List<Float> (points) : All the points position of the polygon Collider
    String (tag) : Tag of the Collider
    List<String> (tags) : All the tags of the Collider (Ignored if tag is set)
    String or List<String> (exclude) : All the tags the Collider won't detect
    String or List<String> (accept) : All the tags the Collider will detect (Excluding all others)
(L)evelSprite Component :
    String (path) : If Animator Component not used, path of the image used
    String (position) : Either "absolute" or "relative" (Linked or not to Collider Component position)
    Int (layer) : Layer of the LevelSprite
    Int (z-depth) : Z-depth of the LevelSprite
(S)cript Component :
    Int (priority) : Priority of script execution (Biggest is first executed)
    String (source) : Source code of the GameObject to load (It's a path to a .lua file)
    List<String> (sources) : List of source code of the GameObject to load (Ignored if source is set)
```