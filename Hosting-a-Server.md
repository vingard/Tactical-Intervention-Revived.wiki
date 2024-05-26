## Host a multiplayer game
* Install and setup [playit.gg](https://playit.gg/) to make the server visible to other players.
* When prompted by playit.gg, create a TCP+UDP connection on port 27015 (or whatever port you want your server on, 27015 is the default for Source engine games)
* In Tactical Intervention Revived, press 'Play' to open the server browser and select 'Create a server'.
* Configure your server options however you want to and select 'Create'.
* That's it! - Once the server starts it may take up to a minute for it to appear on the list.

> [!NOTE]
> * If it's still not visible make sure playit.gg is running correctly.
> * If you can't use playit.gg, you could port-forward the relevant ports or use Hamachi but this is considerably more complicated.


### Useful commands
* `changelevel <MAP_NAME>` - Changes the server map
* `kick "<USERNAME or USER_ID>"` - Kicks a player by username (or UserID)
* `banid <USER_ID>` - Bans a player by UserID
* `removeid <USER_ID>` - Un-bans a player by UserID
* `status` - Prints all players, with their UserID's
* `bot_add` - Adds a bot
* `bot_kickall` - Removes all bots
* `bot_killall` - Kills all bots
* `bot_accuracy <ACCURACY>` - Changes bot accuracy (0-100) defaults to 75
* `ti_gamemode_override <GAMEMODE_ID>` - Mission 0, TDM 1, FFA 2, INT 3
* `ti_tdm_fraglimit <FRAG_COUNT>` - Sets the frag limit before a game of TDM is finished
* `ti_vehicle_authmode <AUTH_MODE>` - Server authorative driving full 0, Server authorative with client prediction 1, Client authorative driving 3 (smooth but can be abused)

## Advanced hosting
For more advanced hosting setups you can run the 'Tactical Intervention Revived.exe' launcher and start a server automatically (see below):
`./'Tactical Intervention Revived.exe' --serverPort 27015 --serverCfg myServer.cfg`

If you are trying to run Tactical Intervention Revived with these arguments on startup, you will have issues as administrator permissions are required. In this case, uninstall the normal client and use the [1.2.0-SERVER-SPECIAL-fb](https://github.com/vingard/Tactical-Intervention-Revived/releases/download/v1.2.0/Tactical.Intervention.Revived.Setup.1.2.0-SERVER-SPECIAL-fb.exe) version instead.

The `1.2.0-SERVER-SPECIAL-fb` version cannot be installed in an administrator protected directory. It's best to install it in a directory on your C: drive. For example `C:/tacint_revived_server`.

Please note that you should right click and run as administrator when installing, setting up and manually using this version. But for simply hosting the server you can execute it without admin permissions.

### Future dedicated server client
A future cross-platform dedicated server client is planned, which will allow for a more seamless dedicated server hosting.