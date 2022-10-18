# Modinfo

modinfo.json is an optional file included in the archive, right next to the mod's .dll.
It contains basic information about the mod, used to display its proper name and version within the loader.

If the file is not present, the name shown in the loader will be the **directory name**, or **.dll name** (for loose .dll in plugins folder).
_MelonLoader mods are not currently supported, however format is already made with possible addition in mind._

```json
{
	"ManifestVer":1,
	"Name":"Mod name",
	"Author":"Author",
	"Version":"1.0.0",
	"Loader":"bepinex/melonloader",
	"HasAssets":false
}
```

for example:

```json
{
	"ManifestVer":1,
	"Name":"Merga Music Replacer",
	"Author":"Kubo",
	"Version":"1.2.0",
	"Loader":"bepinex",
	"HasAssets":true
}
```