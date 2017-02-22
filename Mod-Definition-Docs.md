The Mod Definition is the data that ROMM uses to display, download, update and sort mods.

It's typically represented in json, this is the underlying data:

    ModDefinition
    {
        string Id
        string Name
        SemVersion Version
        SemVersion TargetGameVersion
        string Author
        string Contact
        string Description
        string Preview
        string HomePage
        string Issues
        ModCategory Category
        Dictionary<string, string> Source
        Relationships Relationships
        string[] Languages
        string Support
        DateTimeOffset Created
        string ChangeLog
    }

    enum ModCategory
    {
        Core,
        Library,
        Music,
        Gameplay,
        UI,
        Content,
        Patch,
        Overhaul,
        TotalConversion,
        Cleanup,
        Translation
    }

## Source

Source is a key-value pair representing where to obtain the mod. Currently supported sources are:

* Direct: URL to an archive containing the mod
* Github: Same as Direct, but will be downloaded using a github user token, if available, to prevent rate limiting
* Steam: The steam-Id of the mod.

Unsupported sources will be ignored.

## Relationships

Relationships is a sub key that may contain one or more of the aforementioned arrays. These contain the Ids of the mods that are afflicted. These are used for example to alert the user, sort the mods and download appropriate patches.

    Relationships
    {
        // this mod requires all of these mods and will load after them.
        string[] Requires 

        // this mod is not compatible with these mods and loading any of them will lead to problems
        string[] Conflicts 

        // load this mod before all of these mods if they are present, has precedence over required
        string[] Before 

        // load this mod after all of these mods if they are present
        string[] After 

        // load this mod after all of these mods. Additionally suggest to install them when appropriate
        string[] Translates 

        // if all of these mods are loaded, this mod should be installed and loaded after them
        string[] Patches 

        // this mod does more or less the same thing as these, suggest it when appropriate (e.g. they don't update to a newer game version, maintainer is awol, hardcore version of same mod, etc)
        string[] Alternatives 

        // this mod is recommended to Play with these other mods for the best experience
        string[] Recommends 

        // explicitly state that this mod is compatible with these other mods, use Before/After for ordering
        string[] Compatible 

        // this mod contains all of these mods, they should not be loaded when this one is (e.g. standalone mods contained in a total conversion mod)
        string[] Contains 
    }
