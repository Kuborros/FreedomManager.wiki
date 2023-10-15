# Modinfo

modinfo.json is an optional file included in the archive, right next to the mod's .dll.
It contains basic information about the mod, used to display its proper name and version within the loader.

If the file is not present, the name shown in the loader will be the **directory name**, or **.dll name** (for loose .dll in plugins folder).
_MelonLoader mods are not currently supported, however format is already made with possible addition of other loaders in mind._

Example file:
```json
{
	"ManifestVer":1,
	"Name":"Mod name",
	"Author":"Author",
	"Version":"1.0.0",
	"Loader":"bepinex",
	"HasAssets":false,
        "GBID": 123456,
        "GitHub":"https://github.com/Author/Repo"
}
```
Most fields are self-explanatory, however for the remaining ones:

`ManifestVer` - Future-proofing the format to allow for new fields in the future if need arises. Version number allows the loader to detect legacy mods.

`Loader` - If format is extended for other loaders, their name will be put here. Allows for different handling of mods for other loaders.

`HasAssets` (OPTIONAL|OBSOLETE) - In old versions it used to tell if mod needs any files outside it's mod directory, for example if they use 'mod_overrides' folder placed in main game directory. No longer has any function, as this feature is being reworked.

`GBID` (OPTIONAL|DEPRECATED) - GameBanana mod ID. Lets user see the mod page easily.

`GitHub` (OPTIONAL) - Link to GitHub repo - used for updates, pulling changelog, and other update related details.
**Required for automatic mod updates**

Working example from [Merga Music Replacer Mod](https://gamebanana.com/mods/405948):

```json
{
	"ManifestVer":1,
	"Name":"Merga Music Replacer",
	"Author":"Kubo",
	"Version":"1.2.1",
	"Loader":"bepinex",
	"HasAssets":true,
        "GBID": 405948,
        "GitHub":"https://github.com/Kuborros/MergaMusicReplacer"
}
```