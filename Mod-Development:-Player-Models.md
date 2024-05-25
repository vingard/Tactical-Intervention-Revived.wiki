This guide is meant to help when creating model replacements to be used with Tactical Intervention Revived.
> [!NOTE]
> This guide assumes moderate knowledge of Source Engine player model creation and previous experience using **ALL** of the prerequisite tools.

> [!NOTE]
> Currently, the process is very tacky, untested and confusing, more feedback is welcome!

# Prerequisites
This tutorial requires **ALL** of these tools for it to work!  

[Blender](https://www.blender.org/): Used for general modelling  
[Plumber](https://github.com/lasa01/Plumber): Used for importing the Tactical Intervention models properly  
[Crowbar](https://steamcommunity.com/groups/CrowbarTool): Used to decompile the model you want to replace with  
[Blender Source Tools](http://steamreview.org/BlenderSourceTools/): Used to import the decompiled model you want to replace with  
[Visual Studio Code](https://code.visualstudio.com/): Used to edit .qc files, any non-rich text editor should work as well  
[Garry's Mod](https://store.steampowered.com/app/4000/Garrys_Mod/): Contains tools used to compile working tactical intervention models (studiomdl.exe)  
  
  
# Preparation
### Create a work directory (You will store temporary stuff here) and its folder structure
  * Create a folder in it called `original` (will hold the non-decompiled model to be replaced)
  * Create a folder in it called `original_decompiled` (will hold the decompiled model to be replaced)
  * Create a folder in it called `new` (will hold the decompiled .smd and .qc of the new model, and all of its materials)
  * Create a folder in it called `final_to_compile` (will hold all of the files needed to compile the final model)
  * Create a folder in it called `final_compiled` (will hold the compiled final model)

### File setup for model to be replaced
  * Think of what you want to be replaced (ex. the VIP mafia boss model)
  * Look for the model path for the model you want to be replaced (use the map kit model browser)
  * Locate the model file in the base content (base content root is `Tactical Intervention Revived/_revived/base_content`)
  * Copy the `.dx90.vtx, .mdl, .phy, .vvd` files to the `original` folder

### File setup for model to replace with
  * Think of what you want to replace the model with (ex. a Garry's Mod workshop model of a police officer)
  * Decompile it (in case of a GMod addon, download off workshop with GMPublisher and decompile it with Crowbar)
  * Copy all of the decompiled texture / model files to the `new` folder


# Process
1. Create a new blender file
2. Delete everything
3. Import the base Tactical Intervention model into blender **using Plumber**
4. Rotate the skeleton of the imported model by -90º on the Z axis
5. Scale the skeleton of the imported model by 100 units
6. Import the model to replace with **using Blender Source Tools**
7. Delete the skeleton from the new model
8. Align up the new model to the skeleton of the old model, **make sure to NOT touch the skeleton of the model to be replaced**
9. Delete the old visual model of the model to be replaced
10. Delete the old physics model of the model to be replaced (we will use it, we don't need to modify it)
11. Rig the new model to the skeleton of the old model (using auto vertex weights or manually doing it)
12. Setup your Blender Source Tools scene settings:
* Export Path: The `final_to_compile` folder
* Export Format: SMD
* Target Up Axis: Z
* Target Engine: Source Engine
13. Export the model (File > Export > Source Engine > Scene Export)
14. Rename the exported blender .smd model to whatever the filename is for the model to be replaced
15. Decompile the original model **using Crowbar** to the `original_decompiled` folder
16. Copy **all** of the decompiled original model files to the `final_to_compile` **without replacing**
17. Update the `.qc` file to use the materials of the new model:
* Copy the `$cdmaterials` line from the `new` folder .qc to it
18. Compile the model **using Crowbar** to the `final_compiled` folder
* Use the Garry's Mod model tools to compile it
* If everything went well, you should get a `models` folder inside of the `final_compiled` folder

# Mod Setup
1. [Create a new Tactical Intervention Revived Mod](https://github.com/vingard/Tactical-Intervention-Revived/wiki/Mod-Development:-Creating-a-Mod)
2. Open its directory
3. Copy the models folder from the `final_compiled` folder to it
4. Copy the materials folder from the `new` folder to it
5. Sync files in Tactical Intervention Revived
6. Make sure it works


# Uploading the mod
Refer to [this](https://github.com/vingard/Tactical-Intervention-Revived/wiki/Mod-Development:-Creating-a-Mod#publishing-a-mod)