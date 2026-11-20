This tutorial covers the creation of an empty mod. <br>
You need this for any kind of mod you are making.
1. Open the Mod Manager
2. Click `Add Mod`
3. Select `New Mod`
4. Fill in the required informations.

<img src="https://i.imgur.com/LJxnO2H.png" alt="drawing" width="500"/>  <br>
<img src="https://i.imgur.com/o4Xta8T.png" alt="drawing2" width="500"/>

This will create a folder in the `mods\` folder containing a `mod.ini` file. <br>
It will be **your mod folder**. This is where you will put replacement files, your dll, etc.

The `mod.ini` config file has other parameters, but we will cover them in their appropriate tutorials. <br> Here is a list of them:

```
UpdateUrl= (FTP Update)
ChangelogUrl= (FTP Update)
GitHubRepo= (GitHub Update)
GitHubAsset= (GitHub Update)
GameBananaItemType= (Game Banana Update)
GameBananaItemId= (Game Banana Update)
```

Now you can do one of the following:
* [basic-file-replacement](https://github.com/ShadowTheHedgehogHacking/RecompDocumentation/wiki/file-replacement)
* [[Add options to your Mod|Setting-up-a-Mod-Config-File]]
* [[Add Mod Dependencies|Mod-Dependencies]]