# Server Properties

## Locating and Understanding ServerProperties.json
Your ServerProperties.json file will get generated in the same directory as the VoiceCraft.Server.exe file when you start the VoiceCraft server for the first time. Once generated it will look like this.
```json
{
  "SignallingPortUDP": 9050,
  "VoicePortUDP": 9051,
  "MCCommPortTCP": 9050,
  "PermanentServerKey": "",
  "ConnectionType": 0,
  "ProximityDistance": 30,
  "ProximityToggle": true,
  "ServerMOTD": "VoiceCraft Proximity Chat!"
}
```

## SignallingPortUDP
SignallingPortUDP is the port the Signalling Socket will start on that allows people to connect/login to the server. This setting will only accept values between **1025 - 65535**. This port is required to be port forwarded via firewall and/or router if you want people over the internet to connect to your server (MAKE SURE ITS PORT FORWARDED VIA UDP TYPE OTHERWISE PEOPLE WILL NOT BE ABLE TO CONNECT!).

## VoicePortUDP
VoicePortUDP is the port the Voice Socket will start on that allows people to speak to each other. This setting will only accept values between **1025 - 65535**. This port is required to be port forwarded via firewall and/or router if you want people over the internet to connect to your server (MAKE SURE ITS PORT FORWARDED VIA UDP TYPE OTHERWISE PEOPLE WILL NOT BE ABLE TO CONNECT!).

## MCCommPortTCP
MCCommPortTCP is the port the Server to Server communication Socket will start on that the VoiceCraft and Minecraft server to communicate and sync with each other. This setting will only accept values between **1025 - 65535**. This port is required to be port forwarded via firewall and/or router if you want an external minecraft server on a different machine to connect and link successfully. (MAKE SURE ITS PORT FORWARDED VIA TCP TYPE OTHERWISE THE SERVER LINKING WILL FAIL!).

## PermanentServerKey
PermanentServerKey is the key that is used for linking the minecraft server and VoiceCraft server together. Leaving this blank or null will prompt the MCComm Socket to generate a random temporary key automatically. Setting this value to something will prompt the MCComm Socket to use the key that was set. This setting only accepts string or null values.

## ConnectionType
ConnectionType is the setting that defines whether the server will only accept server sided logins, client sided logins or both. This setting will only accept values between **0 - 2**:

0. Server Sided Logins Only
1. Client Sided Logins Only.
2. Hybrid Mode. Accept both types of logins.

WARNING: Setting to client sided mode only or hybrid mode will allow clients to be able to communicate with each other across worlds or servers due to the limitations MCWSS gives. It is recommended to not use these settings unless you are hosting the server as a private VoiceCraft server.

## ProximityDistance
ProximityDistance is the setting that defines how far away players can hear each other (in blocks) when proximity chat is enabled. This setting will only accept values between **1 - 60**.

## ProximityToggle
ProximityToggle is the setting that defines whether proximity chat is enabled by default. This value only accepts **true** or **false** values.

## ServerMOTD
ServerMOTD is the setting that defines what message you want people to see before connecting to the server. This value only accepts a string value with a maximum of 30 characters.