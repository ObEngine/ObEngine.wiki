Playing sounds and musics in ÖbEngine is quite easy !

First of all, you need to understand what the difference between sound and music is.

A sound will be completely loaded in RAM whereas a music will be streamed from disk.

That's why using Sound class is appropriate for short audio files and Music class is better for long or voluminous audio files.

When you play a sound or a music, it is multithreaded, you don't have to wait for the playback to be over to resume script execution.

## Sound class

Here is a minimal example to play a sound in ÖbEngine : 

```lua
local sound = obe.Sound("hello.ogg");
sound.play();
```

Remember that paths used in Sound and Music class works exactly like System::Path class, it will look in every mounted paths.

If you want to load a sound after the object creation, you can also use the :load() method.

```lua
local sound = obe.Sound();
sound:load("hello.ogg");
sound:play();
```

## Music class

Music class works exactly the same : 

```lua
local music = obe.Music("song.ogg");
music:play();
```

Don't forget that the file is being streamed and must stay available during playback.

Also the Music class has a :getDuration() method that is not available on Sound class.

