The GameObjects requirements are the parameters passed to the Local.Init function (if defined) when creating a new GameObject.

There is actually 3 different ways of passing those parameters : 
- Using the map file
- Programmatically
- Using the GameObject builder form

To understand what Local.Init is, you might want to read that first : [Scripting : Local Events](https://github.com/Sygmei/ObEngine/wiki/Scripting-:-Local-Events)

But to summarize, Local.Init is just a GameObject constructor that can takes as many parameters as you want.

For the following examples we will use this sample GameObject as reference : 

```lua
function Local.Init(id, filename, color)
    print("My id is :", id);
end
```

# Using the map file

The map file (.map.vili file) can holds contained GameObjects' requirements, here's a little example