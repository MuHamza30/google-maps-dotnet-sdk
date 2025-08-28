
# Leasing Savings

## Structure

`LeasingSavings`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `LeasesAllowed` | `bool` | Required | - |
| `LeasesSupported` | `bool` | Required | - |
| `AnnualLeasingCost` | [`AnnualLeasingCost`](../../doc/models/annual-leasing-cost.md) | Required | - |
| `Savings` | [`Savings`](../../doc/models/savings.md) | Required | - |

## Example (as JSON)

```json
{
  "leasesAllowed": true,
  "leasesSupported": true,
  "annualLeasingCost": {
    "currencyCode": "USD",
    "units": "292",
    "nanos": 731353760
  },
  "savings": {
    "savingsYear1": {
      "currencyCode": "USD",
      "units": "310"
    },
    "savingsYear20": {
      "currencyCode": "USD",
      "units": "8394"
    },
    "presentValueOfSavingsYear20": {
      "currencyCode": "USD",
      "units": "5569",
      "nanos": 946289063
    },
    "financiallyViable": true,
    "savingsLifetime": {
      "currencyCode": "USD",
      "units": "8394"
    },
    "presentValueOfSavingsLifetime": {
      "currencyCode": "USD",
      "units": "5569",
      "nanos": 946289063
    }
  }
}
```

