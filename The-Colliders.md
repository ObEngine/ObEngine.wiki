There is currently one kind of Colliders in ÖbEngine that covers most of the needs : PolygonalColliders

As you can guess it's a polygon, now we will see how to manipulate them in the MapEditor.

Once again start again start the Map Editor and select the previously created Map "MyFirstMap".

If you saved the map during the previous chapter, the fabulous eggplant should still be here.

In this tutorial the eggplant won't be here but don't worry, it doesn't change anything !

# Entering Collision Edition Mode

It's almost like entering LevelSprite Edition mode

![EnteringCollisionMode](https://raw.githubusercontent.com/Sygmei/ObWiki/master/GettingStarted/enteringcollisionmode.png)

Now you should be able to create a collider by right clicking anywhere on the screen : 

![CreatingCollider](https://raw.githubusercontent.com/Sygmei/ObWiki/master/GettingStarted/createcollider.png)

That's it ! Now you have the simpliest possible Collider : A Triangle ! 

When selecting a Collider (By clicking on any of its points), the colors will change, the point in the middle (known as Centroid) will go blue and one of the point of the Collider (The point at index 0) will go green.

![SelectingCollider](https://raw.githubusercontent.com/Sygmei/ObWiki/master/GettingStarted/selectingcollider.png)

What about moving that cute little triangle ? That's really simple ! Just click and hold the left mouse button on the orange point in the collider and move the cursor around ! 

![MovingCollider](https://raw.githubusercontent.com/Sygmei/ObWiki/master/GettingStarted/movingcollider.gif)

Now you moved your Collider you wonder "Yeah triangles are cool, but can I have a square ? A pentagon ? AN OCTOGON MAYBE ?"

Of course you can fella ! Just right click anywhere on the screen with a Collider selected and it will add a new point !

Your point will be created on the line highlighted in green (the closest line).

You can also move any of the collider points by left-clicking, holding the left mouse button and moving your cursor around.

![CreatingPoints](https://raw.githubusercontent.com/Sygmei/ObWiki/master/GettingStarted/creatingcolliderpoint.gif)

To delete a Point, click and hold it (as if you were about to move it) and press "Delete" button.

If you delete a point from a triangle it will disappear as a Collider should ALWAYS has 3 points or more !

To delete an entire collider, do the same with the centroid point (the blue one).

Now you know how to manipulate Colliders, let's learn how to do some precise edition using the [EditorGrid](https://github.com/Sygmei/ObEngine/wiki/EditorGrid) !
