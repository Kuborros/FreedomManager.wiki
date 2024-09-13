This mod manager installs any BepInEx mod as long as it has a proper directory structure, as recommended by BepInEx devs and Gamebanana.
Supported BepInEx directory structures:

**Recommended:**
```
   BepInEx
      > plugins
          > ModName   
              > ModName.dll 
              > modinfo.json (Optional)
```
Other options (not recommended, meant for universal BepInEx mods):
```
BepInEx
   > plugins
       > ModName.dll
```
```
plugins
	> ModName
		> ModName.dll 
```
```
plugins
	> ModName.dll
```

Recommended path, and one supported in 1-Click install is:
./BepInEx/plugins/modname/modname.dll

**modinfo.json** is _very recommended_, but _not required_. Read more about it [HERE](https://github.com/Kuborros/FreedomManager/wiki/3\)-About-modinfo.json-format)

MelonLoader mods can be supported, if they have proper directory structure. 
>Please be aware that with the last MelonLoader mod becoming abandoned, this support is now considered **DEPRECATED** and might be dropped in future release.

It will load mods that have the structure of _./mods/Modname.dll_:
```
mods
    > Modname.dll
```
and will set them up to work with [BepInEx MelonLoader Plugin](https://https//github.com/BepInEx/BepInEx.MelonLoader.Loader) (if such is installed by the user).
**Loose .dll files will not be installed as there is no way to decode which loader they belong to easily.**

1-Click integration uses URL handler of "fp2mm:" with format of:

`fp2mm:[DOWNLOAD LINK],[Type],[MODID]`

Example link:

`fp2mm:https://gamebanana.com/dl/874999,Mod,405948`