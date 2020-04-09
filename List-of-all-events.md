Here is a list of all ÖbEngine Triggers

# Event.Game
## Event.Game.Start

When the game starts

## Event.Game.Update

When the game is updated (ran at every game loop)

- `float dt` Delta time, amount a seconds from the last game loop

## Event.Game.Render

When the game is rendered

## Event.Game.End

When the game is exited

# Event.Keys

## Event.Keys.{KeyName}

When a key changes its state

- `InputButtonState previousState` previous state of the key
- `InputButtonState state` new state of the key

# Event.Actions

## Event.Actions.{ActionName}

When an Action is triggered
`InputActionEvent event` object containing some event information
- `InputAction getAction()` retrieves the Action object that was triggered
- `InputCondition getCondition()` retrieves the InputCondition that triggered the InputAction

# Event.Network

## Event.Network.Connected

When a client connects to ÖbEngine server

- `string IP` IP of the client

## Event.Network.Disconnected

When a socket disconnects from ÖbEngine server

## Event.Network.DataReceived

When the server receives some data from a client

- `string content` Content the client just sent to the server

# Event.Scene

## Event.Scene.Loaded

When a Scene is done loading a file

- `string name` path to the file the Scene just loaded

# Event.Cursor

## Event.Cursor.Move

When the cursor moves

- `int x` x position of the cursor
- `int y` y position of the cursor
- `int oldX` previous x position of the cursor
- `int oldY` previous y position of the cursor

## Event.Cursor.Press

When a mouse button is pressed

- `int x` x position of the cursor
- `int y` y position of the cursor

## Event.Cursor.Release

When a mouse button is released

- `int x` x position of the cursor
- `int y` y position of the cursor

## Event.Cursor.Hold

When a mouse button is hold

- `int x` x position of the cursor
- `int y` y position of the cursor