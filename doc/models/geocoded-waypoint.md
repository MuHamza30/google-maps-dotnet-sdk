
# Geocoded Waypoint

## Structure

`GeocodedWaypoint`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `GeocoderStatus` | `string` | Required | - |
| `PlaceId` | `string` | Required | - |
| `Types` | `List<string>` | Required | - |

## Example (as JSON)

```json
{
  "geocoder_status": "OK",
  "place_id": "ChIJwZNMti1fawwRO2aVVVX2yKg",
  "types": [
    "locality",
    "political"
  ]
}
```

