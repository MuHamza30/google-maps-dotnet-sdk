
# Solar Panel Config

## Structure

`SolarPanelConfig`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PanelsCount` | `int` | Required | - |
| `YearlyEnergyDcKwh` | [`SolarPanelConfigYearlyEnergyDcKwh`](../../doc/models/containers/solar-panel-config-yearly-energy-dc-kwh.md) | Required | This is a container for one-of cases. |
| `RoofSegmentSummaries` | [`List<RoofSegmentSummary>`](../../doc/models/roof-segment-summary.md) | Required | - |

## Example (as JSON)

```json
{
  "panelsCount": 78,
  "yearlyEnergyDcKwh": 85.08,
  "roofSegmentSummaries": [
    {
      "pitchDegrees": 89.76,
      "azimuthDegrees": 50,
      "panelsCount": 242,
      "yearlyEnergyDcKwh": 97.62,
      "segmentIndex": 180
    }
  ]
}
```

