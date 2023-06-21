# Server Properties

## Locating and Understanding ServerProperties.json
Your ServerProperties.json file will get generated in the same directory as the VoiceCraft.Server.exe file when you start the VoiceCraft server for the first time. Once generated it will look like this.
```json
{
  "SignallingPortUDP": 9050,
  "VoicePortUDP": 9051,
  "MCCommPortTCP": 9050,
  "PermanentServerKey": "a",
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