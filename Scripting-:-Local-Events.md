❗️ This part of the guide will use a feature we didn't see yet ❗️ 

But don't worry, I'll try by best to explain the concept in a simple way.

Each GameObject Script Component does have 4 default Local Triggers which are the following ones : 

| Trigger | Description | Permanent |
| ------- | ----------- | --------- |
| Init | Called when the GameObject is being created | No |
| Update | Called at every update in the Game Loop | Yes |
| Save | Called when the GameObject is being dumped | No |
| Delete | Called when the GameObject is deleted | No |

> Of course you can use more Local Triggers using GameObject extensions (and we will see that later) or create your own Local Triggers !

Let's check the Triggers Parameters of these 4 Local Triggers we already saw : 

| Trigger | Parameters |
| ------- | ---------- |
| Init | `Dynamic Parameters` |
| Update | `dt` |
| Save | |
| Delete | |

While Save and Delete doesn't take any parameters, Update takes one parameter named "dt" which is the DeltaTime (We will learn what is DeltaTime in a future chapter don't worry).

But the most interesting one here is obviously the Init Trigger, what does `Dynamic Parameters` means ?

Well, the Init trigger works like a constructor, it's up to you to choose what do you want to ask for Constructor Parameters !

Let's imagine we have a `Sum` GameObject, the code could looks like that : 

```lua
function Local.Init(number1, number2)
    print(number1 + number2);
end
```