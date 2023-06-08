# Installation

To install the manager, copy the .exe from the downloaded zip to the main game directory.
You can find it from Steam, by right clicking on the game on the list, and then pressing "**Manage** > **Browse local files**".

![](https://i.imgur.com/xqB3yB7.png)

.NET framework 4.8 is required for the loader to function. It is included by default in Windows 10 and above, and can be installed on Windows 7 as well.
_Windows Vista and XP will not work, as they lack TLS 1.2 support needed to download mods._

# Usage

On initial startup, you will be prompted to install BepInEx - simply click on the `Install BepInEx` button to download, and install, recommended version of the loader. The file is securely downloaded from the official GitHub repository over https://.  

From there you can use `Install Mod` button to select a zipfile to install.  
The files are checked for basic validity (containing a BepInEx folder in its root, A MelonLoader Mods folder or a mod manifest json).  
Mods using mod_overrides are also properly extracted.  
If you wish to install an old MelonLoader compatible mod instead, you must install the MelonLoader compatibility layer with the `Install MelonLoader Compat` button before running any MelonLoader mods. You do **NOT** need it for normal use. 

Loader also offers a list of currently installed mods, enabling or disabling of them, support for enabling a debug console and 1-click integration on GameBanana!    
![image](https://github.com/Kuborros/FreedomManager/assets/22860063/9793599a-8221-4a55-8161-5119f36f53cd)  

Mod manager supports automatic updates for itself, as well as its support library [FP2Lib](https://github.com/Kuborros/FP2Lib).
