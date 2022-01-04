Tasks are a useful primitive for state machines, cutscenes and everything that needs to await for a sequence of events.

Here is a cutscene example : 
- First of all you pan the camera 1200px down for 3 seconds
- Then, you wait for the user to trigger Action "Jump"
- Then, wait for 10 seconds, doing nothing
- Then, you wait for the user to press the Spacebar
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
    tween = obe.Animation.Tween(camera_position, camera_position + obe.Transform.UnitVector(0, 1200, obe.Transform.Units.ScenePixels), 3);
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
  print("Success");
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