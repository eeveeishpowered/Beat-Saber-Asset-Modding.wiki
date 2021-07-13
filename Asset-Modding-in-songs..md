This guide assumes you are modding the Oculus Quest version.

Programs/Things required:

[UABE](https://github.com/DerPopo/UABE) (latest version)

[AssetStudio](https://github.com/Perfare/AssetStudio) (so we can generate full sharedassets files to modify since modifying the split files doesn't work.)

Any zip extractor/creator

[APK Easy Tool](https://forum.xda-developers.com/t/tool-windows-apk-easy-tool-v1-59-2-2021-04-03.3333960/) (to sign the newly created apk file, any apk signing method will do but I prefer to use apk easy tool since, as in the name, it's easy to use)

Beat Saber songe-unconverter (this is to ensure that the map will work 100% when modded into beat saber, you can find a version of it in the Beat Saber Legacy Group discord server)

The game's dlls (either can be grabbed from quest with il2cppdumper, or if you own the pc version of the game, download 1.7.0 using conventional means and use the dlls in the Managed folder.)

The actual game of course! (You can grab the 1.7.0 apk from ComputerElite's apk downloader website, make sure to log into oculus on the oculus website beforehand so you'll be able to download the apk)

Extra note: This method is not suitable for those new to asset modding, or have completely no idea what they are doing.

# Part 1: Setting things up
After obtaining all the things you need, you need to set things up.

Ideally, you should create a new folder holding all of the things you need. Create it, name it anything, then drop the required things into the folder.

Unzip anything required into their own folders. Then, open AssetStudio (The executable can be found in the folder it was extracted to).

# Part 2: Generating the full sharedassets files
Since modifying the .split# files doesn't work, we need to generate full sharedassets files. Luckily, AssetStudio automatically does this to any game with the android structure when imported into the application. However, the drawback to this is that loading times (including the load time for the songs in game) are increased. If you are not happy with this, then you'll be unable to continue.
With AssetStudio open, drag and drop the folder that the Beat Saber apk was extracted to. After a few seconds, AssetStudio should have fully loaded all of the assets, which means you can now close it.

# Part 3: Creating a test level asset
This is not required but to save you the hassle that future you has when the level asset doesn't work, I'm now going to teach you how to add a Level asset to a Level Collection.
First, we should prepare our dll files so UABE can read them when we import our sharedassets files. Grab the dll files, then drop them into the
Managed folder (this is in the root of the data folder).
Now open UABE, click File then Open, then navigate to sharedassets0.assets inside the games Data folder. UABE should then import the asset file, and opens with a window that looks like this
![](https://cdn.upload.systems/uploads/FSRcQTSl.png)

Now we will add in a test level asset to a level collection.
First, navigate to your desired level collection monobehaviour (I usually use ExtrasLevelCollection), click on it, then click dump.
Save this dump to any location you want, then open it.

It should look similar to this:

![](https://cdn.upload.systems/uploads/JdXTlbLA.png)

(your level collection won't have the same amount of assets since I've already modified mine)

What you want to do now is to go to the value next to Array Array and increase it by 1. Then, go to the bottom of the asset, copy paste the last entry and paste it again (by entry I mean the things under the numbers. Make sure to copy them along with the entries too!). You should then have an extra one at the bottom. Inside the entry, there is a value next to m_PathID. Change this to any number that is higher then 4800000 and remember it. Save the modified text dump, then go to UABE, make sure you still have the level collection you want to modify selected, then click Import Dump. This should open a prompt that allows you to chose a text dump. Navigate to the directory your text dump is in, click the text dump then click open.
If all goes well, a star should show up next to the modified asset to show that it has been modified. Now, click on file then click on Add.

A box should show up similar to this.

![](https://cdn.upload.systems/uploads/bNk2fVQx.png)

Click on the box that says Custom, then click on MonoBehaviour. Then, click on Class Name and type in BeatmapLevelSO. Select the top result in the list and click Add.

The test level has now been created. Simply save the modified sharedassets file and overwrite the original one in the game's Data folder, then zip all of the files and folders in the root folder, rename the .zip to .apk, then use APK Easy Tools to sign it. Then, sideload it to your quest. If all goes well, you can open the game and go to your playlist that you modified to see that a blank level has been listed.
