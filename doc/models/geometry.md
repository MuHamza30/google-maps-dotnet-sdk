
# Geometry

## Structure

`Geometry`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Bounds` | [`Bounds2`](../../doc/models/bounds-2.md) | Required | - |
| `Location` | [`Location2`](../../doc/models/location-2.md) | Required | - |
| `LocationType` | `string` | Required | - |
| `Viewport` | [`Viewport`](../../doc/models/viewport.md) | Required | - |

## Example (as JSON)

```json
{
  "bounds": {
    "northeast": {
      "lat": 50.86038139999999,
      "lng": 0.596206
    },
    "southwest": {
      "lat": 50.8558471,
      "lng": 0.5904904
    }
  },
  "location": {
    "lat": 50.8584228,
    "lng": 0.5926006
  },
  "location_type": "GEOMETRIC_CENTER",
  "viewport": {
    "northeast": {
      "lat": 50.86038139999999,
      "lng": 0.596206
    },
    "southwest": {
      "lat": 50.8558471,
      "lng": 0.5904904
    }
  }
}
```

