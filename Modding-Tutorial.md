### Tutorial
Open the launcher, or run the jar if you're doing it manually. <br>
If you haven't installed the game yet or are out-of-date click Check for Updates. <br>
If you haven't downloaded the example mod and mod toolkit, click Set up Mods to install just the toolkit (the example mod will still have to be downloaded off of the GitHub). <br>
<br>
Click play to make sure everything's working. <br>
If it isn't working try to debug, if that still doesn't work get in contact with me or a_viper or someone else who knows the backend. <br>
If you haven't already, download the examplemod and put it in mods/productions. <br>
Open up the example mod, Visual Studio Code with the Java extension pack is recommended. IntelliJ also works, but you have to do a lot more work for it to build properly and is only suggested if you are experienced or have used IntelliJ before. <br>
<br>
When opening in vscode: open vscode and click File > Open Folder and navigate to the folder <br>
<br>
When opening in IntelliJ: open IntelliJ and click Open or File > Open... and navigate to the folder <br>
<br>
Vscode may not automatically recognize the folder as a project. Attempting to create a new java file should make it flag it. If not, create a new project and transfer the mod files and .vscode folder over. <br>
<br>
In IntelliJ you have to set up the module in Project Structure, if you know how, great. You have to flag assets as a resources folder and move the mod.sab file there so it is included in the jar build. Then, set up an artifact based on the module and if building it straight up doesn't work, include it in the project build and build the project. <br>
<br>
Edit the mod.sab file to your liking. <br>
Change the namespace property to something unique that represents your mod,
The icon can be any image in your mod or in the base game. <br>
Refactor (rename) the example_mod folder to the same thing as your namespace. <br>
To make sure everything has its name changed properly replace all (Ctrl+Shift+F on vscode, C+Shift+R in IntelliJ) and replace all instances of 'example_mod' with your namepace. <br>
<br>
Delete the ExampleMod.jar to avoid the Modloader loading a wrong mod or loading ExampleMod twice. <br>
<br>
Change the example mod to your liking, files are commented to explain what they do. <br>
<br>
If you know java this step should be significantly easier. <br>
If you don't, It might be a bit more difficult, but imo it's pretty intuitive, I learned java by making the original SAB and C# from making Terraria mods after all. <br>
<br>
When referencing an asset (music, sound, or image (yes music and sounds are treated different internally)) you must put your mod's namespace followed by a colon before the asset name, ex: "example_mod:poopy_man.png" (folders do not matter, the modloader ignores them). <br>
To reference a vanilla asset, look through the sab_2/assets folder and just put in the name of the image/sound/music in the method with the appropriate extension. <br>
<br>
To do more complicated things, either 1) know java or 2) download the SAB 2 source and steal code <br>
If I missed something obvious message me <br>
-------------------------------------------------- <br>
### Building <br>
In vscode <br>
In the java project, hover over the Java projects dropdown and click the |-> looking arrow that says Export Jar... <br>

It will give you the option to include the sab-mod-tools in the jar. Don't do that if you want to have a smaller file size. <br>
<br>
In IntelliJ <br>
After you've set up an artifact, build it. Again, you may want to exclude the sab-mod-tools from the library  <br>