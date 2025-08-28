
# Geolocaterequest

## Structure

`Geolocaterequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `HomeMobileCountryCode` | `string` | Required | - |
| `HomeMobileNetworkCode` | `string` | Required | - |
| `RadioType` | `string` | Required | - |
| `Carrier` | `string` | Required | - |
| `ConsiderIp` | `string` | Required | - |
| `CellTowers` | [`List<CellTower>`](../../doc/models/cell-tower.md) | Required | - |
| `WifiAccessPoints` | [`List<WifiAccessPoint>`](../../doc/models/wifi-access-point.md) | Required | - |

## Example (as JSON)

```json
{
  "homeMobileCountryCode": "<integer>",
  "homeMobileNetworkCode": "<integer>",
  "radioType": "<string>",
  "carrier": "<string>",
  "considerIp": "<string>",
  "cellTowers": [
    {
      "cellId": "<integer>",
      "locationAreaCode": "<integer>",
      "mobileCountryCode": "<integer>",
      "mobileNetworkCode": "<integer>",
      "age": "<integer>",
      "signalStrength": "<number>",
      "timingAdvance": "<number>"
    },
    {
      "cellId": "<integer>",
      "locationAreaCode": "<integer>",
      "mobileCountryCode": "<integer>",
      "mobileNetworkCode": "<integer>",
      "age": "<integer>",
      "signalStrength": "<number>",
      "timingAdvance": "<number>"
    }
  ],
  "wifiAccessPoints": [
    {
      "macAddress": "<string>",
      "signalStrength": "<integer>",
      "signalToNoiseRatio": "<integer>",
      "age": "<integer>",
      "channel": "<integer>"
    },
    {
      "macAddress": "<string>",
      "signalStrength": "<integer>",
      "signalToNoiseRatio": "<integer>",
      "age": "<integer>",
      "channel": "<integer>"
    }
  ]
}
```

