The music playlist of WipEout Pure can be replaced with ease.  

WipEout Pulse can also be modded, but since this game supports custom music it is not necessary. The MP3 playback issue on PPSSPP was fixed in v1.12.3-805.

## Information
**WipEout Pure** and **WipEout Pulse** uses the **Atrac3+ 128kbps / 44.1KHz** format for the music tracks. at3tool can encode `WAV > AT3`, and decode `AT3 > WAV`

All game files are stored in WipEout .wad archives.  
The game tries to find files on the UMD if they don't exist in `FE.wad` and `FEData.wad`. `Data.wad` contains everything, the other two are much smaller and only contains the essential files for the frontend. Only `Data.wad` is necessary.  
Removing `FE.wad` and `FEData.wad` will make modding much easier.

**WipEout Pure** has `19` music tracks. Using the **WipEout Pure: Special Edition** mod, there are `56` in total.  
Each track can be replaced with a custom one, the frontend music can also be replaced.  
The 19 music track folders are sorted alphabetically in the playlist, except for Naks Acid (it is the last track).

Since the music files are stored in `Data.wad`, they can be replaced by adding custom music on the UMD in a Data folder without editing any WAD file.  
To edit the track and artist names from the playlist, additional files and modifications are required.  
PPSSPP can launch games extracted to a folder, this is quite convenient to test a mod before / without rebuilding the .iso.

To edit the track and artist names shown in-game, the file `Definition.xml` in `Data/Plugins/PI001` from `FE.wad` must be modified.  
The game stores the playlist in the savedata, adding / editing any PI_Music name will add new data in the save file. This is unsafe for the savedata.  
To work around this issue, we can simply hide the track info names in-game using a modified `Data/Plugins/PI001/GUI/InGame_Definition.xml`

The custom music texture is from WipEout Pulse, used for the custom tracks. It is still not possible to edit / create a .mip texture.

To create a correct frontend music, the loop option / number of samples from the beginning for the loop **Start** and **End** points must be specified.  
The audio editor and recording application software _Audacity_ can be used to determine the number of samples to use for the Start / End loop points.  
S and E must satisfy under condition: **0 <= S < S + 6143 <= E < number of samples in source file**  
Command: `at3tool.exe -e -br 128 -loop S E "input.wav" "output.at3"`

Two programs and an archive are required:
- To extract / rebuild the .iso: **UMDGen** - http://www.romhacking.net/utilities/1218/
- To convert music from .wav to .at3: **at3tool** - https://www.mediafire.com/file/upjlp9cbaazaad3/at3tool.zip/file  
Alternative: **ATRACTool Reloaded** - https://github.com/XyLe-GBP/ATRACTool-Reloaded
- To replace the track / artist names and pictures: https://mega.nz/file/BBBASBiC#2C5sGk5cN9GKXZbvBKMMwO2INJPDvciAR2pH_iV4Pys

## Modification

### Step 1 - Preparing files
- Extract the .iso using **UMDGen** to a folder.
- Copy the `Data` folder from the archive to `/(folder)/PSP_GAME/USRDIR`
- Delete `FE.wad` and `FEData.wad` in `/(folder)/PSP_GAME/USRDIR`

### Step 2 - WAV to AT3
- Copy your music tracks in `.wav` format to the `WAVE` folder of **at3tool**.
- With **at3tool**, execute the encode.bat file to convert music to `.at3`.
- Move each of the converted tracks in `ATRAC3` to the folders in `/(folder)/PSP_GAME/USRDIR/Data/Music`. Rename each file to `music.at3`
- To replace the frontend music, copy a track to `/(folder)/PSP_GAME/USRDIR/Data/Music` and rename it to `frontend.at3`

### Step 3 - Optional
- Edit the text `String="Custom Track #"` in the `stringtable.xml` file from each folder to replace the name of the track with the new one.
- Edit the text `string=""` in the `screen.xml` file from each folder to add the names of the artist and label.
- In **UMDGen**: Open the .iso > Go to `/PSP_GAME/USRDIR` > Drag and drop the `Data` folder from the extracted game folder to the **UMDGen** window.  
Delete `FE.wad` and `FEData.wad`
- Rebuild the game: `Save` > `Uncompressed (*.iso)`