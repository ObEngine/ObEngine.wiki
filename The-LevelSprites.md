The sprites in a 2D game are one of the most important element, without them you couldn't even play !

We will check here how to import sprites in your map.

Remember the project structure ? We had a LevelSprite/ folder !

That's where you need to put all your sprites you want to add in the maps of your project :) 

Of course no need to stay at the root of this folder, you can organize the sprites the way you want !

For example let's imagine your project is a Terraria-like game, your folder could look like this : 

- LevelSprites
  - Tiles
    - Rock
    - Dirt
    - Grass
  - Objects
    - Coins
    - Potions
  - Weapons
    - Swords
    - Bows

LevelSprites supports the following image formats : 
- bmp
- png (Except 8-bits PNGs)
- tga
- jpg (No progressive JPEG support)
- gif (No animated GIF support)
- psd
- hdr
- pic

Now you know everything about the LevelSprite, what about learning about the [Colliders](https://github.com/Sygmei/ObEngine/wiki/The-Colliders)