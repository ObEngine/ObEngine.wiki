Tasks are a useful primitive for state machines, cutscenes and everything that needs to await for a sequence of events.

## Example

Here is a cutscene example : 
- First of all you pan the camera 1200px down for 3 seconds
- Then, you wait for the user to trigger Action "Jump"
- Then, wait for 10 seconds, doing nothing
- Then, you wait for the user to press the Spacebar, doing so will create a projectile
- Then, you wait for the GameObject projectile to disappear
- Finally, you print "Success !"

Using only events, the implementation could look like this : 

```lua
local pressed_jump = false;
function Event.Actions.Jump(evt)
  pressed_jump = true;
end

local pressed_space = false;
function Event.Keys.Space(evt)
  if evt.state == obe.Input.InputButtonState.Pressed then
    pressed_space = true;
  end
end

local step = 1;

local tween;
function Step1(evt)
  local camera = Engine.Scene:getCamera();
  if tween == nil then
    local camera_position = camera:getPosition();
    tween = obe.Animation.Tween(
      camera_position,
      camera_position + obe.Transform.UnitVector(0, 1200, obe.Transform.Units.ScenePixels),
      3
    );
    tween:start();
  else
    local new_position = tween:step(evt.dt);
    if tween:done() then
      step = 2;
    else
      camera:setPosition(new_position);
    end
  end
end

function Step2(evt)
  pressed_jump = false; -- Reset in case the Action was triggered before Step 2
  if pressed_jump then
    step = 3;
  end
end


local sleep_time = 0;
function Step3(evt)
  sleep_time = sleep_time + evt.dt;
  if sleep_time > 10 then
    step = 4;
  end
end

function Step4(evt)
  pressed_space = false; -- Reset in case the Action was triggered before Step 4
  if pressed_space then
    step = 5;
    -- We spawn a GameObject "Projectile" that deletes itself when colliding with something
    Engine.Scene:createGameObject("Projectile", "projectile") {
      velocity = 5,
      angle = 90
    }
  end
end

function Step5(evt)
  if not Engine.Scene:doesGameObjectExists("projectile") then
    step = 6;
  end
end

function Step6(evt)
  print("Success !");
  step = 7;
end

function Event.Game.Update(evt)
  if step == 1 then
    Step1(evt);
  elseif step == 2 then
    Step2(evt);
  elseif step == 3 then
    Step3(evt);
  elseif step == 4 then
    Step4(evt);
  elseif step == 5 then
    Step5(evt);
  elseif step == 6 then
    Step6(evt);
  end
end
```

As you can see, the code is quite big for what we want to achieve and it is not very readable.

We encounter this problem because of the what we call "the game loop" : A game can not have blocking code in the main thread otherwise the screen will not refresh, events will not be handled and the program will hang (after a few seconds).

ÖbEngine provides a way to keep this kind of code elegant while keeping the game loop smooth : Tasks.

Let's rewrite the code above using tasks : 

```lua
function Task.PanCameraDown(ctx)
  local camera = Engine.Scene:getCamera();
  local camera_position = camera:getPosition();
  local tween = obe.Animation.Tween(
    camera_position,
    camera_position + obe.Transform.UnitVector(0, 1200, obe.Transform.Units.ScenePixels),
    3
  );
  tween:start();
  ctx:wait_for(function()
    local new_position = tween:step(evt.dt);
    camera:setPosition(new_position);
    return tween:done();
  end);
end

function Task.Success(ctx)
  print("Success !");
end

function Task.CutScene(ctx)
  -- Step 1
  ctx:wait_for(Task.PanCameraDown);
  -- Step 2
  ctx:wait_for("Event.Actions.Jump");
  -- Step 3
  ctx:wait_for(10);
  -- Step 4
  ctx:wait_for(Event.Keys.Space, function(evt)
    return evt.state == obe.Input.InputButtonState.Pressed
  end);
  Engine.Scene:createGameObject("Projectile", "projectile") {
    velocity = 5,
    angle = 90
  };
  -- Step 5
  ctx:wait_for(function()
    return not Engine.Scene:doesGameObjectExists("projectile");
  end);
  -- Step 6
  return Task.Success();
end

function Local.Init()
  Task.CutScene();
end
```

Much more readable isn't it ? Let's dive a bit into details.

## Creating a Task

Creating a Task is really easy, all you have to do is to define a function in the `Task` table (just like you do with Events in the `Event` table) and ÖbEngine will magically turn this function into a Task.

```lua
function Task.MyTask(ctx)
  print("I am a task now");
end
```

Don't want to put the function into the `Task` table ? No problem, you can define it anywhere, just wrap the function with a call to the `Task` function (yes, it is both a table to store tasks and a function to create free tasks).

```lua
local MyFreeTask = Task(function(ctx)
  print("I am a free task");
end);
```

As you may have noticed, all Tasks take **at least** a parameter named `ctx`.

`ctx` provides a bunch of useful functions such as `wait_for` or `wake`, you can see it as a helper object with methods to manipulate the Task flow.