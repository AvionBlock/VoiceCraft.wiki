THIS PAGE IS STILL IN PROGRESS!

# Index
PACKETS TODO!

## MCCommPacket

|Name    |Type  |Description                                 |
|--------|------|--------------------------------------------|
|PacketId|byte  |The ID that defines the packet.             |
|Token   |string|The session token used to verify the sender.|

## Login

|Name    |Type  |Description                                    |
|--------|------|-----------------------------------------------|
|LoginKey|string|The key from the server to get a session token.|

## Accept

|Name|Type|Description|
|----|----|-----------|

## Deny

|Name  |Type  |Description               |
|------|------|--------------------------|
|Reason|string|The reason for the denial.|

## Bind

|Name     |Type  |Description                                           |
|---------|------|------------------------------------------------------|
|PlayerId |string|The Id of the ingame player.                          |
|PlayerKey|short |The key to bind to displayed on the VoiceCraft client.|
|Gamertag |string|The gamertag of the ingame player.                    |

## Update

|Name   |Type    |Description                                            |
|-------|--------|-------------------------------------------------------|
|Players|[Player]("#player")[]|An array of players to update in the VoiceCraft server.|

## AckUpdate

|Name|Type|Description|
|----|----|-----------|

## GetChannels

|Name|Type|Description|
|----|----|-----------|

## GetChannelSettings

|Name|Type|Description|
|----|----|-----------|

## SetChannelSettings

|Name|Type|Description|
|----|----|-----------|

## GetDefaultSettings

|Name|Type|Description|
|----|----|-----------|

## SetDefaultSettings

|Name|Type|Description|
|----|----|-----------|

## GetParticipants

|Name|Type|Description|
|----|----|-----------|

## DisconnectParticipant

|Name|Type|Description|
|----|----|-----------|

## GetParticipantBitmask

|Name|Type|Description|
|----|----|-----------|

## SetParticipantBitmask

|Name|Type|Description|
|----|----|-----------|

## MuteParticipant

|Name|Type|Description|
|----|----|-----------|

## UnmuteParticipant

|Name|Type|Description|
|----|----|-----------|

## DeafenParticipant

|Name|Type|Description|
|----|----|-----------|

## UndeafenParticipant

|Name|Type|Description|
|----|----|-----------|

## ANDModParticipantBitmask

|Name|Type|Description|
|----|----|-----------|

## ORModParticipantBitmask

|Name|Type|Description|
|----|----|-----------|

## XORModParticipantBitmask

|Name|Type|Description|
|----|----|-----------|

## ChannelMove

|Name|Type|Description|
|----|----|-----------|

# Classes

## Player
|Name       |Type   |Description                                                                 |
|-----------|-------|----------------------------------------------------------------------------|
|PlayerId   |string |The player Id to update.                                                    |
|DimensionId|string |The dimension/environment that the player is in.                            |
|Location   |Vector3|The location of the player.                                                 |
|Rotation   |float  |The rotation of the player (head rotation).                                 |
|CaveDensity|float  |Used as a factor for calculating how much echo minus by per player distance.|
|IsDead     |bool   |If the player is dead.                                                      |
|InWater    |bool   |If the player is in water, used to produce muffle sounds.                   |