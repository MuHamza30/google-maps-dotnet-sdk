
# Step 2

## Structure

`Step2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DistanceMeters` | `int` | Required | - |
| `StaticDuration` | `string` | Required | - |
| `Polyline` | [`Polyline2`](../../doc/models/polyline-2.md) | Required | - |
| `StartLocation` | [`StartLocation4`](../../doc/models/start-location-4.md) | Required | - |
| `EndLocation` | [`EndLocation4`](../../doc/models/end-location-4.md) | Required | - |
| `NavigationInstruction` | [`NavigationInstruction`](../../doc/models/navigation-instruction.md) | Required | - |
| `LocalizedValues` | [`LocalizedValues`](../../doc/models/localized-values.md) | Required | - |
| `TravelMode` | `string` | Required | - |

## Example (as JSON)

```json
{
  "distanceMeters": 61,
  "staticDuration": "13s",
  "polyline": {
    "encodedPolyline": "y`nlFtgeuMTW@EBI?s@AYAG"
  },
  "startLocation": {
    "latLng": {
      "latitude": 38.9071651,
      "longitude": -77.036915
    }
  },
  "endLocation": {
    "latLng": {
      "latitude": 38.9070545,
      "longitude": -77.0362754
    }
  },
  "navigationInstruction": {
    "maneuver": "DEPART",
    "instructions": "Head southeast on Scott Cir NW toward Rhode Island Ave NW"
  },
  "localizedValues": {
    "distance": {
      "text": "200 ft"
    },
    "staticDuration": {
      "text": "1 min"
    }
  },
  "travelMode": "DRIVE"
}
```

