The custom grids of WipEout Pulse are simple XML files and use the same format as the Race Campaign grids.  
To edit a custom grid save file (GRID.BIN), it must be decrypted using PPSSPP with the _EncryptSave_ setting set to **False** in `ppsspp.ini` and saved in game afterwards.  
It is recommended to re-enable the _EncryptSave_ setting after editing the grids, as the PSP can only read encrypted saves.

## Grid diagram :
![Diagram](https://user-images.githubusercontent.com/62298614/100485090-17431c80-30ff-11eb-8381-3a3c0a2d288b.png)

## Cell template :
```
  <PI_Cell name="%s_%d_%d">
     <Values track="%s" mode="%s" class="%s" Weapons="%s" Locked="%s" damage="%s" AICount="%d" skill="0" laps="%d" ship="None" ShipChoice="Yes"></Values>
     <Gold Target="%d" ></Gold>
     <Silver Target="%d" ></Silver>
     <Bronze Target="%d" ></Bronze>
     <TournamentTrack size="%d"  track="%s"  ></TournamentTrack>
     <Save Achieved="%d" Time="%d" SkillLevel="%d" Medal="%d"></Save>
  </PI_Cell>
```

## Details of each variable :

### PI Cell
`name` : The grid's name, up to 15 characters (officially 10).  
Horizontal position, from **0** to **6**.  
Vertical position, from **0** to **4** (_even_ H value) / **3** (_odd_ H value).

### Values
`track` : The internal name of the track, from **01_Track** to **32_Track**. See [here](https://github.com/NR74W/WipEout-Mods/wiki/WipEout-Pulse:-Custom-Grid#tracks-track) for the list of tracks.

`mode` : The event type. See [here](https://github.com/NR74W/WipEout-Mods/wiki/WipEout-Pulse:-Custom-Grid#event-types-mode) for the list of event types.

`class` : The speed class, **Venom**, **Flash**, **Rapier**, **Phantom**. If the value is invalid / absent, Venom will be used by default. Ignored for Zone events.

`Weapons` : Enables or disables the weapon pads. Only affects Single Race / Tournament events. **true** / **false** or **on** / **off**.

`Locked` : Defines if the cell should be _unlocked_, or _locked_ until a nearby cell is completed. If it is not present, the event is _locked_ by default. **true** / **false** or **on** / **off**.

`damage` : Makes the player' ship able to suffer from weapon and collision damages. Enabled by default for all events except for Time Trial and Speed Lap.  
Has no effect for Zone / Eliminator / Speed Lap events. **true** / **false** or **on** / **off**.

`AICount` : The number of AI ships present on the track. The range is **0** to **7**, and must not exceed **7**.  
Unused feature, value is **7** for _Full Grid_ and **3** for _Half Grid_. Ignored for Head to Head and events without AI.

`skill` : The skill scale value of the AI, for _Medium_ difficulty. Default is **0**, can be negative.  
For _Easy_ : `skillEasy`; for _Hard_ : `skillHard`  
Feature used in Race Campaign, ignored for custom grids. The game will reset this value to default when the grid is saved in game.

`laps` : The number of laps for the event. Default is **3** for Venom, **4** for Flash / Rapier, **5** for Phantom class; **7** for Speed Lap and **-1** for Zone and Eliminator events.  
Can be any value for any mode (high value or infinite), however the default one **must not** be altered for Zone (the event cannot be completed) and Single Race / Time Trial / Tournament (the records will be messed up).  
If a **finite** number of laps is set for an Eliminator event, after the final lap, the event will end even if the target has not been reached.  
**-1** (infinite) for a Speed Lap event will make this event identical to the Free Play mode of WipEout Pure.

`ship` : If set to a **team**'s name, a predefined ship will be selected in the Team Select screen, **Suggested** if _ShipChoice=Yes_, **Forced** if _ShipChoice=No_.  
See [here](https://github.com/NR74W/WipEout-Mods/wiki/WipEout-Pulse:-Custom-Grid#teams-ship) for the list of teams. Default is **None**.  
Unused feature, grants the player a x2 team loyalty multiplier for completing an event with a suggested ship. The game will reset this value to default when the grid is saved in game.

`ShipChoice` : If disabled, it will force the player to use a predefined ship and the value 'ship' must be set. **Yes** / **No**, default is **Yes**.  
Unused feature, the game will reset this value to default when the grid is saved in game.

### Gold/Silver/Bronze
`Target` : The value required to earn one of the medals.  
For position, **1** to **8**.  
For time, value is in **1/100th second**.  
For zone and elimination, **any value** (official limit is **50** for `Zones` and **25** for `Kills`).

### TournamentTrack
Present only for Tournament events.

`size` : The number of tracks for the tournament. Possible value between **1** and **12**.

`track` : The [track](https://github.com/NR74W/WipEout-Mods/wiki/WipEout-Pulse:-Custom-Grid#tracks-track) to be used for the tournament. One variable per track, there must the same number of tracks as the size specified, and must not exceed **12**.

### Save
`Achieved` : The player's record for the event. Default is **-1**.

`Time` : The player's time record for the event, in **1/100th second**. Stays at **-1** for Zone and Eliminator events. Default is **-1**.

`SkillLevel` : The difficulty the event was completed with. **0** for Easy, **1** for Medium, **2** for Hard. If not completed, default is **255**.

`Medal` : The medal obtained for the event. **0** for Gold, **1** for Silver, **2** for Bronze. If no medal, default is **255**.

## Event types (mode)

`Race` _(Single Race)_  
`Tournament`  
`Time Trial`  
`Zone`  
`Elimination` _(Eliminator)_  
`Head2Head` _(Head to Head)_  
`Speed Lap`  
`Custom Grid`  
`AI Race`  

## Tracks (track)

`16_Track` : **Talon's Junction White**  
`32_Track` : **Talon's Junction Black**

`03_Track` : **Moa Therma White**  
`19_Track` : **Moa Therma Black**

`18_Track` : **Metropia White**  
`02_Track` : **Metropia Black**

`10_Track` : **Arc Prime White**  
`26_Track` : **Arc Prime Black**

`21_Track` : **de Konstruct White**  
`05_Track` : **de Konstruct Black**

`04_Track` : **Tech De Ra White**  
`20_Track` : **Tech De Ra Black**

`25_Track` : **The Amphiseum White**  
`09_Track` : **The Amphiseum Black**

`30_Track` : **Fort Gale White**  
`14_Track` : **Fort Gale Black**

`17_Track` : **Basilico White**  
`01_Track` : **Basilico Black**

`13_Track` : **Platinum Rush White**  
`29_Track` : **Platinum Rush Black**

`06_Track` : **Vertica White**  
`22_Track` : **Vertica Black**

`07_Track` : **Outpost 7 White**  
`23_Track` : **Outpost 7 Black**

`11_Track` : **Edgewinter White**  
`27_Track` : **Edgewinter Black**

`24_Track` : **Vostok Reef White**  
`08_Track` : **Vostok Reef Black**

`28_Track` : **Gemini Dam White**  
`12_Track` : **Gemini Dam Black**

`15_Track` : **Orcus White**  
`31_Track` : **Orcus Black**

## Teams (ship)

`Assegai`  
`Qirex`  
`Feisar`  
`AG_Systems` _(AG Systems)_  
`EGX` _(EG-X)_  
`Goteki` _(Goteki 45)_  
`Triakis`  
`Piranha`  
`Mantis` _(Mirage)_  
`Icaras`  
`Harimau`  
`Auricom`
