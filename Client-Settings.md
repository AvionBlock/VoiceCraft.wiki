# Client Settings

## Locating Settings
In the main home screen of the VoiceCraft application. You will see a ⚙ icon on the
- Top right of the application(PC)
- Bottom bar of the application(Mobile)

Clicking on this icon will pop up with the settings screen.

On PC your settings page will look like this:
![VoiceCraftSettingsPC](https://github.com/SineVector241/VoiceCraft-MCBE_Proximity_Chat/assets/69619913/62e4b6d3-1be6-4357-9563-d90db2bbc4b6)

On Mobile your settings page will look like this:
![VoiceCraftSettingsMobile](https://github.com/SineVector241/VoiceCraft-MCBE_Proximity_Chat/assets/69619913/43c74c8f-34ce-4a18-91dc-67afe00b49f5)


## The Settings
### Input Device (PC)
The input device is the microphone that will be used when you have successfully connected and binded to a VoiceCraft server. Keeping this as default will choose the device that your windows OS will select.

### Output Device (PC)
The output device is the speakers that will be used to play audio from other clients when they are speaking. Keeping this as default will choose the device that your windows OS will select.

### Directional Hearing(Experimental)
This setting enables directional audio that takes into account your player rotation and adjusts audio panning depending on where the audio source is coming from. This setting only works when you are connected via server sided login.

### Pinpoint Player Accuracy(Experimental)
This setting enables audio calculations that takes into account your latency and velocity and tries to adjust/correct the audio source location to match your client. THIS SETTING DOES NOT DO ANYTHING YET!!

### SoftLimiter Enabled
Enables or disables the SoftLimiter that increases volume of quiet audio and clips any loud/clipping audio. This takes into effect after audio has been mixed when multiple people are talking.

### Client Sided Positioning
Enables or disables client sided positioning which uses a communication between the Minecraft Game and the VoiceCraft application to then send to the VoiceCraft server about your position. This is very experimental and new and may not work until Mojang realises MCWSS is a thing to consider supporting more. Enabling this setting will limit you to only connect to servers that have this feature enabled.

### Websocket Port
This setting sets the port that it will use when logging into a VoiceCraft server via client side. This setting only accepts values between **1025 - 65535**. Make sure you remember the port you set for this setting as it is used to link your minecraft game and the VoiceCraft application to communicate with each other.

### SoftLimiter Gain
This setting sets the gain to increase quiet volume by in decibels.