# Client Settings

## Locating Settings
In the main home screen of the VoiceCraft application. You will see a ⚙ icon on the
- Top right of the application(PC)
- Bottom bar of the application(Mobile)

Clicking on this icon will pop up with the settings screen.

On PC your settings page will look like this:
![VoiceCraftSettingsPC](https://github.com/SineVector241/VoiceCraft-MCBE_Proximity_Chat/assets/69619913/62e4b6d3-1be6-4357-9563-d90db2bbc4b6)

On Mobile your settings page will look like this:
![Screenshot_2023-06-21-13-44-22-91_eef80440bd0f7b49044aa2c60ff4eb12](https://github.com/SineVector241/VoiceCraft-MCBE_Proximity_Chat/assets/69619913/9e996e23-c309-4707-b927-a58c5957abbf)


## The Settings
### Input Device (PC)
The input device is the microphone that will be used when you have successfully connected and binded to a VoiceCraft server. Keeping this as default will choose the device that your windows OS will select.

### Output Device (PC)
The output device is the speakers that will be used to play audio from other clients when they are speaking. Keeping this as default will choose the device that your windows OS will select.

### Directional Hearing(Experimental)
This setting enables directional audio that takes into account your player rotation and adjusts audio panning depending on where the audio source is coming from. This setting only works when you are connected via server sided login.

### Pinpoint Player Accuracy(Experimental)
This setting enables audio calculations that takes into account your latency and velocity and tries to adjust/correct the audio source location to match your client. THIS SETTING DOES NOT DO ANYTHING YET!!

### Websocket Port
This setting sets the port that it will use when logging into a VoiceCraft server via client side. This setting only accepts values between **1025 - 65535**. Make sure you remember the port you set for this setting as it is used to link your minecraft game and the VoiceCraft application to communicate with each other.