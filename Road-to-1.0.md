This page will list all things to do before ÖbEngine reaches version 1.0 (stable).
🎃 icon means that Hacktoberfest's PR are welcomed ! (You can also try to solve other issues but it can be harder).

:hammer: Build system tasks : 
- [x] Cleaning all CMakeLists.txt

:file_folder: Engine files tasks : 
- [ ] Add an embedded official font and remove Fonts/ folder
  - Issue : [#153](https://github.com/Sygmei/ObEngine/issues/153)
- [ ] Remove GUI folder (when Qt transition is over)
- [ ] Remove Shaders folder

:moon: Lua files tasks : 
- [ ] Remove / Rework PenLight integration
- [ ] Remove useless StdLib files
- [ ] Remove / Rework Toolkit (Related to Qt rework)

:3rd_place_medal: Third-party libraries tasks
- [ ] Update dependencies
  - [#154](https://github.com/Sygmei/ObEngine/issues/154)
- [ ] Replace minizip + elzip with another modern compression format ?
  - 🎃 Issue : [#155](https://github.com/Sygmei/ObEngine/issues/155)
- [ ] Replace Vili with another data format ? :cry: (Or give Vili a nice lifting ?)

:eggplant: ÖbEngineCore tasks :
- [ ] Add possibility to check maximum framerate of current screen
- [ ] Rework whole exception / error system
  - 🎃 Issue : [#156](https://github.com/Sygmei/ObEngine/issues/156)
- [ ] Rework whole Package / Workspace system
  - 🎃 Issue : [#157](https://github.com/Sygmei/ObEngine/issues/157)
- [ ] Rework Animation System
  - 🎃 Issue : [#158](https://github.com/Sygmei/ObEngine/issues/158)
- [ ] Add spritesheet support
  - 🎃 Issue : [#159](https://github.com/Sygmei/ObEngine/issues/159)
- [ ] Add a Path system for SceneNodes / Trajectories
  - 🎃 Issue : [#160](https://github.com/Sygmei/ObEngine/issues/160)
- [ ] Complete Component system
- [ ] Complete new Scene system
- [ ] Add missing elements to Canvas
  - 🎃 Issue : [#161](https://github.com/Sygmei/ObEngine/issues/161)
  
- [ ] Remove / Rework network system (postponed to 1.1 ?)
- [ ] New Camera system
- [ ] Add support for different ratios (letterboxing / stretching / fitting etc.)

:computer: ÖbEngineDev tasks : 
- [ ] Complete rework the UI with Qt

:heavy_check_mark: ÖbEngine tests tasks : 
- [ ] Add unit tests on all testable code of ÖbEngineCore
- [ ] Add unit tests on all testable code of ÖbEnginePlayer
- [ ] Add unit tests on all testable code of ÖbEngineDev

:interrobang: Various tasks : 
- [ ] Work on documentation / comments
- [ ] Generate Lua documentation
- [ ] Complete wiki
- [ ] Add examples and tutorials
  - 🎃 Issue [#162](https://github.com/Sygmei/ObEngine/issues/162)

+ Fixing all existing and known issues
