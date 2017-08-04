In the following chapter : [GODF](hthttps://github.com/Sygmei/ObEngine/wiki/Scripting-%3A-Access-Components/_edit#tps://github.com/Sygmei/ObEngine/wiki/GameObjects-:-GameObjects-Definition-File)
, you learned to add different components to your GameObject !

Now it's time to learn how to access and use them in Lua !

| Component | Code | C++ API |
| --------- | ---- | ------- |
| Animator | `This:Animator()` | [Animation API](http://obengine.io/doc/classobe_1_1_animation_1_1_animator.html) |
| Collider | `This:Collider()` | [Collider API](http://obengine.io/doc/classobe_1_1_collision_1_1_polygonal_collider.html) |
| LevelSprite | `This:LevelSprite()` | [LevelSprite API](http://obengine.io/doc/classobe_1_1_graphics_1_1_level_sprite.html) |
| Script | `This:State()` | No exposed API |

For example if you want to change the Animation Key : 

```lua
This:Animator():setKey("Idle_Right");
```

This is as simple as that !

Now it's time to learn about [Requirements and Parameters](https://github.com/Sygmei/ObEngine/wiki/Scripting-:-Requirements-and-parameters)