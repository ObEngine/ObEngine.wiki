Now you have create GameObjects, it would be great to add them on the map !

There is basically three different ways to add a GameObject on a Scene : 

## Using the LevelEditor

This one is probably the most common and simple way to add a GameObject to a map.

Just start the LevelEditor, go to the Editor Menu in "Objects" tab. You'll see a list of all GameObjects available in your Workspace : 

![GameObject](https://raw.githubusercontent.com/Sygmei/ObWiki/master/GettingStarted/objects.png)

Just click on the GameObject to add it to the Scene.

If you need to pass some parameters to the GameObject, just check the next chapter to see how to use the [GameObject Builder Form](https://github.com/Sygmei/ObEngine/wiki/GameObjects-:-GameObjects-requirements).

## By modifying the .map.vili file

In .map.vili files you have a dedicated section to add GameObjects, without any surprises the section is called "GameObjects".

The correct syntax is the following one : 

```yaml
GameObjects:
    idOfObject:
        type:"MyObject"
    anotherId:
        type:"MyObject"
```

## Programatically from a GameScript or another GameObject
