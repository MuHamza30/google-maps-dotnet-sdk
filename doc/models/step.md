
# Step

## Structure

`Step`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Distance` | [`Distance`](../../doc/models/distance.md) | Required | - |
| `Duration` | [`Duration`](../../doc/models/duration.md) | Required | - |
| `EndLocation` | [`EndLocation`](../../doc/models/end-location.md) | Required | - |
| `HtmlInstructions` | `string` | Required | - |
| `Polyline` | [`Polyline`](../../doc/models/polyline.md) | Required | - |
| `StartLocation` | [`StartLocation`](../../doc/models/start-location.md) | Required | - |
| `TravelMode` | `string` | Required | - |
| `Maneuver` | `string` | Optional | - |

## Example (as JSON)

```json
{
  "distance": {
    "text": "64 m",
    "value": 64
  },
  "duration": {
    "text": "1 min",
    "value": 9
  },
  "end_location": {
    "lat": 27.7550564,
    "lng": -18.0089896
  },
  "html_instructions": "Head <b>northeast</b> on <b>C. el Rumbaso</b> toward <b>C. Cruz Alta</b>/<wbr/><b>C. Frontera Dos</b>",
  "polyline": {
    "points": "ozkhDxn|lBIWi@{A"
  },
  "start_location": {
    "lat": 27.7548015,
    "lng": -18.0095701
  },
  "travel_mode": "DRIVING",
  "maneuver": "maneuver8"
}
```

