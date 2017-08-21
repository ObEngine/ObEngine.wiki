The GameObjects requirements are the parameters passed to the Local.Init function (if defined) when creating a new GameObject.

There is actually 3 different ways of passing those parameters : 
- Using the map file
- Programmatically
- Using the GameObject builder form

To understand what Local.Init is, you might want to read that first : [Scripting : Local Events](https://github.com/Sygmei/ObEngine/wiki/Scripting-:-Local-Events)

But to summarize, Local.Init is just a GameObject constructor that can takes as many parameters as you want.

For the following examples we will use this sample GameObject as reference : 

`MyObject.lua`

```lua
function Local.Init(id, number1, number2, color)
    print("My id is :", id);
    print("Sum of the two numbers :", number1 + number2);
    print("Color is : ", color.r, color.g, color.b);
end
```

# Using the map file

The map file (map.vili file) can holds contained GameObjects' requirements, here's a little example : 

```yaml
Include (Obe);
Flag (Map);
Flag (Lock);

Meta:
    name:"myMap"

View:
    size:1
    pos:Vector2<WorldUnits>(0, 0)

LevelObjects:
    myObject:
        type:"MyObject"
        Requires:
            id:"IdOfMyObject"
            number1:34
            number2:66
            color:
                r:116
                g:220
                b:54
```

The interesting part is the `Requires` ComplexNode that holds all of the MyObject parameters.

Here is a Vili to Lua translation array : 

| Vili | Lua |
| ---- | --- |
| ComplexNode | table |
| ArrayNode | table |
| DataNode\<Int\> | number |
| DataNode\<Float\> | number |
| DataNode\<String\> | string |
| DataNode\<Bool\> | boolean |

The following map file with then build a "MyObject" GameObject and use the following `Local.Init` call : 

```lua
Local.Init("IdOfMyObject", 34, 66, { r = 116, g = 220, b = 54 });
```

The `Requires` ComplexNode in the map.vili file in the map editor will be updated if you save the map. It will store the `Object.Save` result in the `Requires` ComplexNode.

# Programmatically

You might have noticed something with the previous GameObject creation method : It can't pass parameters that aren't strings, numbers or tables. That's where creating GameObject programmatically shines ! You can pass parameters of any kinds !

Here's a little sample script that shows how to create a GameObject programmatically : 

```lua
-- "MyObject" is the type of the GameObject
local myObject = Scene:createGameObject("idOfMyObject", "MyObject");
myObject:sendInitArg("id", "IdOfMyObject");
myObject:sendInitArg("number1", 34);
myObject:sendInitArg("number2", 66);
myObject:sendInitArg("color", { r = 116, g = 220, b = 54 });
myObject:initialize();
```

That will give the exact same result than the previous method !