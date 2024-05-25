## Host a multiplayer game
To host a Tactical Intervention Revived server you just need to select the 'Create a server' option in the server browser. Then, install and setup [playit.gg](https://playit.gg/) to make the server visible to other players.

If you can't use playit.gg, you could port-forward the relevant ports or use Hamachi but this is considerably more complicated.

## Advanced hosting
For more advanced hosting setups you can run the 'Tactical Intervention Revived.exe' launcher and start a server automatically (see below):
`./'Tactical Intervention Revived.exe' --serverPort 27015 --serverCfg myServer.cfg`

If you are trying to run Tactical Intervention Revived with these arguments on startup, you will have issues as administrator permissions are required. In this case, uninstall the normal client and use the [1.2.0-SERVER-SPECIAL-fb](https://github.com/vingard/Tactical-Intervention-Revived/releases/download/v1.2.0/Tactical.Intervention.Revived.Setup.1.2.0-SERVER-SPECIAL-fb.exe) version instead.

The `1.2.0-SERVER-SPECIAL-fb` version cannot be installed in an administrator protected directory. It's best to install it in a directory on your C: drive. For example `C:/tacint_revived_server`.

Please note that you should right click and run as administrator when installing, setting up and manually using this version. But for simply hosting the server you can execute it without admin permissions.

### Future dedicated server client
A future cross-platform dedicated server client is planned, which will allow for a more seamless dedicated server hosting.