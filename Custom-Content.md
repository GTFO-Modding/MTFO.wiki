# Adding
Place a folder named "Custom" inside your game data folder

Available custom content

## Welcome Screen
- welcome.txt
  - Uses default gtfo markdown

## Tier Names
- TierNames.json

```json
{
    "Tier1": "A",
    "Tier2": "B",
    "Tier3": "C",
    "Tier4": "D",
    "Tier5": "E"
}
```

## Scans
- PuzzleTypes.json
```json
{
    "Scans": [
      {
        "Name": "",
        "BaseScan": 0,
        "PersistentID": 0,
        "RequireAll": false,
        "ScanRadius": 0,
        "PlayersInScanMulti": [0, 0, 0, 0],
        "ReduceSpeed": 0.0,
        "ReduceWhenNoPlayer": false,
        "ScanSpeedDecline": 0.0,
        "BioScanGraphics": {
          "Radius": 2.0,
          "colorModeColor": [
            { "mode": 2, "r": 1.0, "g": 1.0, "b": 1.0, "a": 1.0 },
            { "mode": 5, "r": 1.0, "g": 1.0, "b": 1.0, "a": 1.0 },
            { "mode": 1, "r": 1.0, "g": 1.0, "b": 1.0, "a": 1.0 },
            { "mode": 4, "r": 1.0, "g": 1.0, "b": 1.0, "a": 1.0 }
          ]
        }
      }
    ],
    "Clusters": [
      {
        "Name": "",
        "BaseCluster": 0,
        "PersistentID": 0,
        "ClusterCount": 0,
        "BioscanID": 0,
        "DistanceBetweenScans": 0.0,
        "RevealWithHoloPath": true
      }
    ]
  }
  
```

## Glowsticks
- Glowsticks.json
```json
{
  "Glowsticks": [
    {
      "Name": "",
      "r": 0.5,
      "g": 0.5,
      "b": 0.5
    }
  ]
}
```
