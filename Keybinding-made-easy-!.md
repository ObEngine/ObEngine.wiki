# Keybinding in ÖbEngine

## Mapping a key to an action

With ÖbEngine, you won't directly do something like this in the code : 

```lua
function Local.Update(P)
  if keyboard.pressed("S") then
    print("S key has been pressed");
    goDown();
  end
end
```

And this, for one main reason : The user won't be able to change the keybinding without modifying the code.
That's why ÖbEngine uses an intermediary tool named "Actions".

In the config file of the game you'll be able to define something like : `goDownAction : "S"`

Then in the code, using the lib [Actions](https://github.com/Sygmei/ObEngine/blob/master/engine/Lib/GameLib/Actions.lua), you'll be able to use those actions : 

```lua
Actions = require("Lib/GameLib/Actions");

function Actions.Press.goDownAction()
    print("Down Action has been pressed");
end
```

Just by defining the function, you'll bind an action to a function !