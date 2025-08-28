
# Roof Segment Summary

## Structure

`RoofSegmentSummary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PitchDegrees` | `double` | Required | - |
| `AzimuthDegrees` | [`RoofSegmentSummaryAzimuthDegrees`](../../doc/models/containers/roof-segment-summary-azimuth-degrees.md) | Required | This is a container for one-of cases. |
| `PanelsCount` | `int` | Required | - |
| `YearlyEnergyDcKwh` | `double` | Required | - |
| `SegmentIndex` | `int` | Required | - |

## Example (as JSON)

```json
{
  "pitchDegrees": 109.5,
  "azimuthDegrees": 124,
  "panelsCount": 60,
  "yearlyEnergyDcKwh": 178.12,
  "segmentIndex": 254
}
```

