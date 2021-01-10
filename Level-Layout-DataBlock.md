# Values

### LocalIndex 
The internal zone number, always starting with 0. It will be offset by ZoneAliasStart in the [Rundown DataBlock](https://github.com/dakkhuza/DataDumper/wiki/Rundown_DataBlock) to create the ingame zone number. 
For example, if your LocalIndex is 4 and your ZoneAliasStart is 231, the zone number will be 235.
> Enum; 0-20
```json
"LocalIndex": 0,
```

### SubSeed 
The seed that the zone uses to generate rooms.
> Integer
```json
"SubSeed": 0,
```

### BulkheadDCScanSeed
The seed for the bulkhead scans to spawn at in the zone, used to prevent scans from overlapping.
> Integer
```json
"BulkheadDCScanSeed": 0,
```

### SubComplex
The complex type that the zone generates as.
> Enum; 0-Digsite 1-Refinery 2-Storage 3-Datacenter 4-Lab 5-All 6-Floodways 7-Mining_Reactor 8-Plug_SubComplex_Transition 9-Tech_Reactor
```json
"SubComplex": 5,
```

### CustomGeomorph
A custom prefab for a zone, typically used for reactors.
> String
```json
"CustomGeomorph": "Assets/AssetPrefabs/Complex/Mining/Geomorphs/Refinery/geo_64x64_mining_refinery_X_HA_03.prefab",
```

### CoverageMinMax
The size/coverage of the zone, roughly equal to ingame meters.
> Vector
```json
"CoverageMinMax": {
    "x": 40.0,
    "y": 40.0
},
```

### BuildFromLocalIndex
The zone that this zone will build off of; its parent zone.
> Enum; 0-20
```json
"BuildFromLocalIndex": 2,
```

### StartPosition
The location in the parent zone that this zone will start building from.
> Enum; 0-From_Random 1-From_Start 2-From_AverageCenter 3-From_Furthest 4-From_BetweenStartAndFurthest 5-From_IndexWeight
```json
"StartPosition": 3,
```

### StartPosition IndexWeight
The placement that StartPosition will use if value 5 (From_WeightIndex) is used (see above).
> Single
```json
"StartPosition_IndexWeight": 0.8,
```

### StartExpansion
The direction that this zone will expand to.
> Enum; 0-Towards_Random 1-Towards_Forward 2-Towards_Backward 3-Towards_Right 4-Towards_Left
```json
"StartExpansion": 4,
```

### ZoneExpansion
The generations of the subzones inside of this zone.
> Enum; 0-Random 1-Collapsed 2-Expansional 3-Directional_Forward 4-Directional_Backward 5-Directional_Right 6-Directional_Left 7-Directional_Random 
```json
"ZoneExpansion": 2,
```

### LightSettings
The lighting settings that this zone will use from the [Light Settings DataBlock](https://github.com/dakkhuza/DataDumper/wiki/Light_Settings_DataBlock).
> Persistent ID
```json
"LightSettings": 43,
```

### AltitudeData
The height data of the zone.

**AltitudeData** is the altitudes that the zone will spread across.
>Enum; 0-LowMidHigh 1-OnlyLow 2-OnlyHigh 3-OnlyMid 4-LowMid 5-MidHigh 6-LowHigh 7-Ascending 8-Descending 9-Unchanged

**ChanceToChange**
>Single
```json
"AltitudeData": {
    "AllowedZoneAltitude": 7,
    "ChanceToChange": 0.5
},
```

### EventsOnEnter
An event to play when the door to the zone (entering it) is opened.

**Delay** is how long to wait until the event is triggered. 
> Single

**Noise** will alert the enemies around the door when it is opened.
> Boolean, Single, Single

**Intel** will show warden intel on the HUD.
> Boolean, String

**Sound** is the sound that will play based on the id provided.
> Boolean, Int
```json
"EventsOnEnter": [
    {
        "Delay": 0.0,
        "Noise": {
            "Enabled": false,
            "RadiusMin": 0.0,
            "RadiusMax": 0.0
        },
        "Intel": {
            "Enabled": true,
            "IntelMessage": "Hello World",
        },
        "Sound": {
            "Enabled": true,
            "SoundEvent": 3184121378
        }
    }
],
```

### ProgressionPuzzleToEnter
The progression puzzle required for the door leading into this zone, such as a key or a cell.

**PuzzleType** is what type of puzzle is required.
> Enum; 0-None, 1-Keycard_SecurityBox, 2-PowerGenerator_And_PowerCell, 3-Locked_No_Key

**CustomText** is the text that will show before the puzzle is completed.
> String

**PlacementCount** is how many of the puzzle to spawn (like cells).
> Int 

**ZonePlacementData** is where the puzzle item spawns in (a cell or a key).

**LocalIndex** is the zone that the puzzle item spawns in.
> Enum; 0-20

**Weights** is where in the zone to put the puzzle item (closer to front or back, etc).
> Single, Single, Single

```json
"ProgressionPuzzleToEnter": {
    "PuzzleType": 2,
    "CustomText": "<color=red>://ERROR: Door in emergency lockdown, unable to operate.</color>",
    "PlacementCount": 1,
    "ZonePlacementData": [
        {
            "LocalIndex": 0,
            "Weights": {
                "Start": 0.0,
                "Middle": 0.0,
                "End": 1000.0
            }
        },
    ]
},
```
