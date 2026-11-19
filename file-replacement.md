
Files replacement essentially work by making the game looks for your mod's files instead of trying to load the files in the game folder. This means the game files are never edited or replaced directly, the game will simply load your own mod files instead.

Two methods exist so far to do it, the second one is recommended for better mods compatibility.

If you have [[set up your mod|set-up-your-mod]], you should have a mod folder now. <br>

# Basic file replacement

First, create a `game` folder in your mod's folder if you don't have one already, then do the following:

1. Copy the file you want to edit
2. Edit it using the tool of your choice
3. Place the edited file in your mod's game folder, it must be named the same as the file you are replacing. For example if you are editing `GAMEPATH\game\character\shadow.one`, the edited file will be in `GAMEPATH\mods\YOURMOD\game\character\shadow.one`.

The mod loader then links files on startup.

# Individual File Replacement

Individual file replacement is a powerful feature that allow you to replace a specific asset of an archive such as `.one` or `.afs` without replacing the entire archive, in other word, modA can replace for example the `.dff` file of Shadow.one, while modB will replace the .txd file of Shadow.one, none of the mods will replace the full archive which maximize compatibility.
This method also allows you to replace a bunch of assets in many `.one` at once, useful for victory animation since each stage and mission clear is its own event.

## How Individual File Replacement Work

Create a `replace.ini` file in your mod folder and open it with your favorite text editor.
This file should contains the path of the archive you are editing, the name of the assets you want to replace, and the path of your modded asset.

### Example 1 - DFF Replacement inside a `.one`:
Say I want to replace only Shadow's model, I'd do:

<img width="421" height="56" alt="image" src="https://github.com/user-attachments/assets/1ad91f59-6213-4f38-8711-9c0609a897fe" />

`[character/Shadow.one]` <br>
`SHADOW!LOCATOR.DFF=model/MyCustomDff.DFF` <br>

Basically:<br>
`[character/Shadow.one]` = Path of the `.one` <br>
`SHADOW!LOCATOR.DFF` = name of the dff I want to replace inside the .one <br>
`model/MyCustomDff.DFF` = path of my custom dff file <br>

The path of your custom assets can be whatever as long as it's in your mod folder, you are free to create as many sub directories as you want for organization purpose.

Once you added all the files change needed, save your `replace.ini` and the loader should automatically pick your change as long as all the information are correct.

### Example 2 - Add / Replace Textures inside a `.txd`:

TXD are different, rather than having raw textures replacement like direct `png` or `dds` link, the Mod Loader allow to append one or more TXDs into an existing one.
This method also allows you to replace a texture inside the parent TXD that you are targeting. In order to do that, one of your TXD has to have a texture name that match the one you want to replace, if that happens, the game will skip the original texture and load yours instead.
Say I want to replace or add texture for shadow's model, I'd do:

`[character/Shadow.one]` <br>
`SHADOW.TXD+=textures/MyCustomTex.TXD` <br>

Basically:<br>
`[character/Shadow.one]` = Path of the `.one` <br>
`SHADOW.TXD` = name of the TXD I want to append inside the original parent txd <br>
`textures/MyCustomTex.TXD` = path of my custom txd file <br>



That's it.
