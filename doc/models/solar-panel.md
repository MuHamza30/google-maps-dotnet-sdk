
# Solar Panel

## Structure

`SolarPanel`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Center` | [`Center`](../../doc/models/center.md) | Required | - |
| `Orientation` | `string` | Required | - |
| `YearlyEnergyDcKwh` | `double` | Required | - |
| `SegmentIndex` | `int` | Required | - |

## Example (as JSON)

```json
{
  "center": {
    "latitude": 40.7484044,
    "longitude": -73.9856702
  },
  "orientation": "LANDSCAPE",
  "yearlyEnergyDcKwh": 590.1452,
  "segmentIndex": 23
}
```

