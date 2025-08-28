
# Savings

## Structure

`Savings`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `SavingsYear1` | [`SavingsYear1`](../../doc/models/savings-year-1.md) | Required | - |
| `SavingsYear20` | [`SavingsYear1`](../../doc/models/savings-year-1.md) | Required | - |
| `PresentValueOfSavingsYear20` | [`PresentValueOfSavingsYear20`](../../doc/models/present-value-of-savings-year-20.md) | Required | - |
| `FinanciallyViable` | `bool` | Required | - |
| `SavingsLifetime` | [`SavingsLifetime`](../../doc/models/savings-lifetime.md) | Required | - |
| `PresentValueOfSavingsLifetime` | [`PresentValueOfSavingsLifetime`](../../doc/models/present-value-of-savings-lifetime.md) | Required | - |

## Example (as JSON)

```json
{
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
```

