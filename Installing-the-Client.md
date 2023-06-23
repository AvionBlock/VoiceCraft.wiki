# Installing the Client

## Downloading the client
Navigate to the [Releases](https://github.com/SineVector241/VoiceCraft-MCBE_Proximity_Chat/releases) page and select the latest available version. Then download the appropriate file for your device. File Descriptions below...

- VoiceCraft.Windows_x64.zip: Packaged zip file for x64 windows version of VoiceCraft.
- VoiceCraft.Windows.zip: Non packaged zip file for windows version of VoiceCraft. **REQUIRES YOU TO INSTALL .NET 7.0 DRIVERS.**
- VoiceCraft.Mobile.apk: Packaged app to install the android version of VoiceCraft.

Once downloaded, if you have downloaded the android version, navigate to the VoiceCraft.Mobile.apk file, then click on the file and click on install. If you have downloaded the windows version, navigate to the downloaded zip file then right click and extract all.

## Starting the client
Once you have done the steps above. To start the application:

- Navigate to the app on your home screen and click on the app (Android).
- Navigate into the extracted folder and double click on VoiceCraft.Windows.exe (PC).

## Adding a server
To add a server. Click on the top right + button of the application and fill in the required parameters as explained below:

- `Name:` The name of the server you want to display in your server list.
- `Server IP:` The server IP that you want it to connect to. Hoster must provide this information.
- `Port:` The server's open port. Hoster must provide this information.
- `Client Sided Positioning:` The optional value to tick whether you want your minecraft game to communicate directly with the VoiceCraft application. It is recommended to keep this off unless the server you are connecting to requires you to turn this on!

Once you are done. Click on **Add Server**.

## Connecting to the server
To connect to the server. Click on **View**. This will display a new screen with information about the server if it successfully is able to ping it. If not, then the server is either outdated, not running or the port isn't open on the server. Click on **Connect** to connect to the server. If you are not able to connect the most likely issue is the Voice Port is not open which then you could pretty much blame the Hoster for that issue.

## Binding (Server Sided Positioning)
Once you are connected to the server the status bar will display something similar to **Connected - Key: 0 Waiting for binding...**. You must then open minecraft and connect to the minecraft server that the VoiceCraft server is linked to (Hoster must provide this information). Once you are logged in, use the key given to you in the application to type the following command in the minecraft chat. `!bind <YourKey>`. In the case for the example status message above it would be `!bind 0`. Once you have successfully binded you will now be able to chat with other players!

## Binding (Client Sided Positioning)
Once you are connected to the server the status bar will display something similar to **Voice Connected Waiting for MCWSS connection...**. You must then open minecraft and load a single player world (MUST BE A SINGLEPLAYER WORLD AS WE ARE USING A SPECIFIC SINGLEPLAYER ONLY COMMAND!). Once you are loaded into the world, Open up chat and type the following command. `/connect 127.0.0.1:8080`. This will connect the minecraft game to the VoiceCraft application. If connection is successful then you are able to communicate with other players even on realms, other singleplayer worlds or servers! If for some reason you are unable to successfully connect then you have either

- Input the incorrect port if you have changed the WebsocketPort in the voicecraft settings.
- Are trying to connect an external minecraft game to the VoiceCraft application.

NOTE: IT IS NOT RECOMMENDED TO USE CLIENT SIDED POSITIONING AS CROSS WORLD TALKING IS AN ISSUE THAT CANNOT BE PREVENTED DUE TO MCWSS LIMITATIONS. ONLY USE THIS FEATURE IF THE SERVER ENFORCES IT OR YOU ARE ABLE TO HOST A PRIVATE VOICECRAFT SERVER. THIS METHOD CAN ALSO BE EXPLOITED SO BE BEWARE THAT PEOPLE COULD LISTEN TO YOUR CONVERSATIONS ON HYBRID OR CLIENT SIDED MODE SERVERS!