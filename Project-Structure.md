The project structure is all the folders created when you create a new Workspace, let's examine it.

Go in Workspace/MyFirstProject (The project you created during [My first project](https://github.com/Sygmei/ObEngine/wiki/My-first-project)).

The folder tree should looks like that : 

```yaml
📂 MyFirstProject
├───📂 Data
│   ├───📂 GameObjects
│   ├───📂 GameScripts
│   └───📂 Maps
│       └───📄 MyFirstMap.map.vili
├───📂 Sprites
│   ├───📂 GameObjects
│   └───📂 LevelSprites
└───📄 Mount.vili
```

Let's give some more details on each element : 
 

# 📂 MyFirstProject

It's obviously the Workspace folder containing all the elements

## 📂 Data

This folder will contains all Data related stuff, mostly maps and scripts

### 📂 GameObjects

This folder will contain all the created GameObjects

### 📂 GameScripts

This folder will contain all scripts not related to GameObjects

### 📂 Maps

This folder will contains all maps of the project

#### 📄 MyFirstMap.map.vili

This is the map you created during this tutorial [My first map](https://github.com/Sygmei/ObEngine/wiki/My-first-map)

## 📂 Sprites

This folder contains all the sprites of the game

### 📂 GameObjects

Will contains textures / animations for the GameObjects

### 📂 LevelSprites

Will contains textures that you can directly place in the map

## 📄 Mount.vili

This file is really important, you will discover why later :)

If you remember well, you created a map previously, but it's still empty, what about adding some stuff in it ?

That's what we gonna see in the next chapter : [LevelSprites](https://github.com/Sygmei/ObEngine/wiki/The-LevelSprites)