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

For example here is the minimal code to create a canvas, drawing a circle on it and rendering it : 
```cpp
Import("Core.Canvas");

canvas:Circle("yellow"):init({
  color = { r = 255, g = 255, b = 0, a = 255 },
  radius = 7, x = 217, y = 5
});

canvas:target(This:LevelSprite());
canvas:render();
```

The interesting function here is canvas:Circle, to create an element just use Canvas method : 
```lua
canvas:ElementName("id"):init({ parameters... });
```

- `ElementName` is the type of the element you want to create (See list above).
- `"id"` is the id you want to give to the element (so you can modify it later).
- `init()` is a common method for all Elements, it creates the element and initialize parameters.

## Configuring elements

Creating elements is good, but now we'll learn to configure them.
We saw the `init()` method which take an unique parameter : A map containing some parameters for the element.

Here are all the available parameters for all existing elements : 

```yaml
<Abstract> Element : 
- <string> id : id of the Element

<Abstract> Drawable(Element) : 
- <int> layer : layer of the Element (1 is in front of 2)

<Abstract> Colorable(Drawable) : 
- <table> color : Color of the element, a table containing 4 elements : r, g, b, a
  - <int> r : Red component of the color
  - <int> g : Green component of the color
  - <int> b : Blue component of the color
  - <int> a : Alpha component of the color (Transparency)

<Abstract> Transformable(Element) : 
- <float> x : Position x of the element
- <float> y : Position y of the element
- <float> width : Width of the element
- <float> height : Height of the element
- <float> rotation : Rotation of the element
- <table> origin : Origins of the element
  - <table> translation : Translation origin
    - <float> x : Position x of the translation origin
    - <float> y : Position y of the translation origin
  - <table> rotation : Rotation origin
    - <float> x : Position x of the rotation origin
    - <float> y : Position y of the rotation origin

<Element> Line(Colorable) : 
- <int> x1 : Position x of the first point of the line
- <int> y1 : Position y of the first point of the line
- <int> x2 : Position x of the second point of the line
- <int> y2 : Position y of the second point of the line

<Element> Rectangle(Transformable, Colorable) : 

<Element> Text(Transformable, Colorable) : 
- <string> text : Text to display
- <string> font : Path to the font to use
- <int> size : Size of the font

<Element> Circle(Transformable, Colorable) : 
- <float> radius : Radius of the circle
```