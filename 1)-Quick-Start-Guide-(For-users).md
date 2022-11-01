# Installation

To install the manager, copy the .exe from the downloaded zip to the main game directory.
You can find it from Steam, by right clicking on the game on the list, and then pressing "**Manage** > **Browse local files**".

![](https://i.imgur.com/xqB3yB7.png)

.NET framework 4.8 is required for the loader to function. It is included by default in Windows 10 and above, and can be installed on Windows 7 as well.
_Windows Vista and XP will not work, as they lack TLS 1.2 support needed to download mods._

# Usage

On initial startup, you will be prompted to install BepInEx - simply click on the "Install BepInEx" button to download, and install, recommended version of the loader. The file is securely downloaded from the official GitHub repository over https://.

From there you can use "Install Mod" button to select a zipfile to install.
The files are checked for basic validity (containing a BepInEx or plugins folder in its root).
Mods using mod_overrides are also properly extracted.

All of my mods, as well as other BepInEx mods like Unity Explorer are supported.

Loader also offers a basic list of currently installed mods.

![](https://user-images.githubusercontent.com/33236735/198375013-8b22fc3e-3289-4663-9f09-666083393670.png)

MelonLoader mods will be listed as well, and can be used when [BepInEx MelonLoader Plugin](https://https//https//github.com/BepInEx/BepInEx.MelonLoader.Loader) is installed.  The loader offers a dedicated option for managing it.

_MelonLoader mods require proper directory structure within the zipfile to work._