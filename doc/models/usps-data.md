
# Usps Data

## Structure

`UspsData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `StandardizedAddress` | [`StandardizedAddress`](../../doc/models/standardized-address.md) | Required | - |
| `DeliveryPointCode` | `string` | Required | - |
| `DeliveryPointCheckDigit` | `string` | Required | - |
| `DpvConfirmation` | `string` | Required | - |
| `DpvFootnote` | `string` | Required | - |
| `DpvCmra` | `string` | Required | - |
| `DpvVacant` | `string` | Required | - |
| `DpvNoStat` | `string` | Required | - |
| `CarrierRouteIndicator` | `string` | Required | - |
| `PostOfficeCity` | `string` | Required | - |
| `PostOfficeState` | `string` | Required | - |
| `FipsCountyCode` | `string` | Required | - |
| `County` | `string` | Required | - |
| `ElotNumber` | `string` | Required | - |
| `ElotFlag` | `string` | Required | - |
| `AddressRecordType` | `string` | Required | - |
| `DpvNoStatReasonCode` | `int` | Required | - |
| `DpvDrop` | `string` | Required | - |
| `DpvThrowback` | `string` | Required | - |
| `DpvNonDeliveryDays` | `string` | Required | - |
| `DpvNoSecureLocation` | `string` | Required | - |
| `DpvPbsa` | `string` | Required | - |
| `DpvDoorNotAccessible` | `string` | Required | - |
| `DpvEnhancedDeliveryCode` | `string` | Required | - |

## Example (as JSON)

```json
{
  "standardizedAddress": {
    "firstAddressLine": "1600 AMPHITHEATRE PKWY",
    "cityStateZipAddressLine": "MOUNTAIN VIEW CA 94043-1351",
    "city": "MOUNTAIN VIEW",
    "state": "CA",
    "zipCode": "94043",
    "zipCodeExtension": "1351"
  },
  "deliveryPointCode": "00",
  "deliveryPointCheckDigit": "0",
  "dpvConfirmation": "Y",
  "dpvFootnote": "AABB",
  "dpvCmra": "N",
  "dpvVacant": "N",
  "dpvNoStat": "Y",
  "carrierRouteIndicator": "D",
  "postOfficeCity": "MOUNTAIN VIEW",
  "postOfficeState": "CA",
  "fipsCountyCode": "085",
  "county": "SANTA CLARA",
  "elotNumber": "0103",
  "elotFlag": "A",
  "addressRecordType": "S",
  "dpvNoStatReasonCode": 5,
  "dpvDrop": "N",
  "dpvThrowback": "N",
  "dpvNonDeliveryDays": "N",
  "dpvNoSecureLocation": "N",
  "dpvPbsa": "N",
  "dpvDoorNotAccessible": "N",
  "dpvEnhancedDeliveryCode": "Y"
}
```

