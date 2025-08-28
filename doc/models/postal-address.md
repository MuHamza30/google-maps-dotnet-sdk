
# Postal Address

## Structure

`PostalAddress`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `RegionCode` | `string` | Required | - |
| `LanguageCode` | `string` | Required | - |
| `PostalCode` | `string` | Required | - |
| `AdministrativeArea` | `string` | Required | - |
| `Locality` | `string` | Required | - |
| `AddressLines` | `List<string>` | Required | - |

## Example (as JSON)

```json
{
  "regionCode": "US",
  "languageCode": "en",
  "postalCode": "94043-1351",
  "administrativeArea": "CA",
  "locality": "Mountain View",
  "addressLines": [
    "1600 Amphitheatre Pkwy"
  ]
}
```

