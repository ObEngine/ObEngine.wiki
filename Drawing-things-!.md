# Drawing things !
You can easily draw stuff with ObEngine using `Canvas` Core Lib.

## Creating the drawing surface
First of all, you need to import `Canvas` with this line : 
```lua
Import("Core.Canvas");
```

Then you need to create the drawing surface : 
```lua
local canvas = Core.Canvas.new(200, 100);
```
- `canvas` is the name of variable were you'll store the canvas.
- `Core.Canvas.new` is the function call to the Canvas constructor.
- `200` is the width of the canvas.
- `100` is the height of the canvas.

## Adding a target
Having a surface to draw is nice but if you can't display your artwork anywhere it's pretty useless isn't it ?
You'll need to add a render target to your canvas, the render target will here be LevelSprite.
In this example we will just use the GameObject's LevelSprite : 
```lua
canvas:target(This:LevelSprite());
```

## Adding elements to the canvas
Everything should be working well now ! But you canvas is still empty, what about adding some stuff on it ?

Here is a list of things you can draw on your canvas : 

### Basic Shapes
- Rectangle
- Line
- Circle
- Curve (Soon)
- Polygon (Soon)

### Other elements
- Text
- Shader (Soon)
- Bitmap (Soon)