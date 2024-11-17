# Install UE4SS
Install the latest [experimental](https://github.com/UE4SS-RE/RE-UE4SS/releases/tag/experimental) UE4SS version into `Steam\steamapps\common\Grounded\Maine\Binaries\Win64\` folder (if you have the Steam version of the game).  
[zDEV-UE4SS_v3.0.1-189-g15085ad.zip](https://github.com/UE4SS-RE/RE-UE4SS/releases/download/experimental/zDEV-UE4SS_v3.0.1-189-g15085ad.zip) should work.

# Install mods
Install these mods in the `Mods` folder: `InitMod`, `YetAnotherCheatMod`, `TestsMod`.  
Install these shared mods in the `shared` folder: `LuaUnit`, `lua-mods-libs`.  
One way to install them is to clone these repositories:
```console
git clone https://github.com/orax-Grounded-mods/InitMod.git ue4ss/Mods/InitMod
git clone https://github.com/orax-Grounded-mods/YetAnotherCheatMod.git ue4ss/Mods/YetAnotherCheatMod
git clone https://github.com/orax-Grounded-mods/TestsMod.git ue4ss/Mods/TestsMod
git clone https://github.com/orax-Grounded-mods/LuaUnit.git ue4ss/Mods/shared/LuaUnit
git clone https://github.com/0-F/lua-mods-libs.git ue4ss/Mods/shared/lua-mods-libs
```

# Edit mods.txt
Delete the `enabled.txt` file if you created it.  
Edit `ue4ss/Mods/mods.txt` to add InitMod, YetAnotherCheatMod, TestsMod. The order is important.
```ini
﻿KismetDebuggerMod : 1
CheatManagerEnablerMod : 1
ActorDumperMod : 0
ConsoleCommandsMod : 1
ConsoleEnablerMod : 1
SplitScreenMod : 0
LineTraceMod : 1
BPML_GenericFunctions : 1
BPModLoaderMod : 1
jsbLuaProfilerMod : 0

InitMod : 1
YetAnotherCheatMod : 1
TestsMod : 1

; Built-in keybinds, do not move up!
Keybinds : 1
```

# Install a game save or create your own
## Install a game save
Download and extract the game save into `%userprofile%\Saved Games\Grounded\`.  
https://mega.nz/file/00FEzThA#G9YqKwhpL8yMZw2fHqdSiHjkLl097IBl7czBFKAZodw
```
C:\Users\<user_name>\Saved Games\Grounded
└── (ID-CEBF4AF94DD7D83ECA2F1EB3B2D0AB25)(GameTime-3d, 11m, 5s)(Area-Oak Hill)
    ├── HostPlayer.csav
    ├── Options.csav
    ├── Player_FBC6763A7AE01AD6.75EFD6A299958CAE.2535466890243747.csav
    ├── SaveGameHeaderData.savheader
    ├── SaveGameScreenshot.jpg
    └── World.csav
```

## Create your own (alternative)
Instead of downloading the game save, you can create a new game or load an existing.
In this game, you must have these buildings:
* Zipline Anchor https://grounded.fandom.com/wiki/Zipline_Anchor
* Stem Pallet https://grounded.fandom.com/wiki/Stem_Pallet
* Plank Pallet https://grounded.fandom.com/wiki/Plank_Pallet
* Spinning Wheel (or another production utility) https://grounded.fandom.com/wiki/Category:Storage_%26_Utilities/Production

# Run the tests
The TestsMod mod will automatically run the tests 5 seconds after loading a game.  
If the tests were successful, the UE4SS console should display:
```
[Lua] ##### Final result: ALL TESTS PASSED SUCCESSFULLY.
[Lua] #####
```