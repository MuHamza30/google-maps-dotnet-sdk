
# Address Component

## Structure

`AddressComponent`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ComponentName` | [`ComponentName`](../../doc/models/component-name.md) | Required | - |
| `ComponentType` | `string` | Required | - |
| `ConfirmationLevel` | `string` | Required | - |
| `Inferred` | `bool?` | Optional | - |

## Example (as JSON)

```json
{
  "componentName": {
    "text": "1600",
    "languageCode": "languageCode8"
  },
  "componentType": "street_number",
  "confirmationLevel": "CONFIRMED",
  "inferred": false
}
```

