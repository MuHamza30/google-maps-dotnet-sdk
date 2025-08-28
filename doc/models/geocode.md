
# Geocode

## Structure

`Geocode`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Location` | [`Location`](../../doc/models/location.md) | Required | - |
| `PlusCode` | [`PlusCode`](../../doc/models/plus-code.md) | Required | - |
| `Bounds` | [`Bounds`](../../doc/models/bounds.md) | Required | - |
| `PlaceId` | `string` | Required | - |
| `PlaceTypes` | `List<string>` | Required | - |

## Example (as JSON)

```json
{
  "location": {
    "latitude": 37.422535,
    "longitude": -122.0847281
  },
  "plusCode": {
    "globalCode": "849VCWF8+24"
  },
  "bounds": {
    "low": {
      "latitude": 37.422535,
      "longitude": -122.0847281
    },
    "high": {
      "latitude": 37.422535,
      "longitude": -122.0847281
    }
  },
  "placeId": "ChIJF4Yf2Ry7j4AR__1AkytDyAE",
  "placeTypes": [
    "street_address"
  ]
}
```

