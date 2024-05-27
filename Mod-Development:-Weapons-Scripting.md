## Basics
If you view your game directory, and look inside the tacint folder, you will see lots of `txt` files. These are scripts. Any of these files can be editied in a mod. When editing scripts it is important to remember, the server and the client will both need to have the same script files for most edits to work. This depends on what the script does, for example, you can still edit most sound scripts on the client only. However weapons, must also be edited on the server for all properties to be applied correctly.

## Weapon scripts
Weapon scripts can be found in the `scripts` folder of the tacint directory. They are prefixed with `weapon_`. To get started, copy the script of the weapon you wish to edit/replace and make a new mod. Create a `scripts` folder and paste the script inside. **Do not edit the `tacint` directory directly.**

Now inside your mod, feel free to edit the weapon script, any changes you make will be applied once you mount/sync your mod and restart your game. To start with, try decreasing the `CycleTime` value (fire-rate value) to make the weapon fire super fast.