
# Cash Purchase Savings

## Structure

`CashPurchaseSavings`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `OutOfPocketCost` | [`OutOfPocketCost`](../../doc/models/out-of-pocket-cost.md) | Required | - |
| `UpfrontCost` | [`UpfrontCost`](../../doc/models/upfront-cost.md) | Required | - |
| `RebateValue` | [`RebateValue`](../../doc/models/rebate-value.md) | Required | - |
| `PaybackYears` | [`CashPurchaseSavingsPaybackYears`](../../doc/models/containers/cash-purchase-savings-payback-years.md) | Required | This is a container for one-of cases. |
| `Savings` | [`Savings`](../../doc/models/savings.md) | Required | - |

## Example (as JSON)

```json
{
  "outOfPocketCost": {
    "currencyCode": "USD",
    "units": "7369",
    "nanos": 200195313
  },
  "upfrontCost": {
    "currencyCode": "USD",
    "units": "3701"
  },
  "rebateValue": {
    "currencyCode": "USD",
    "units": "3668",
    "nanos": 370117188
  },
  "paybackYears": 5.75,
  "savings": {
    "savingsYear1": {
      "currencyCode": "USD",
      "units": "603"
    },
    "savingsYear20": {
      "currencyCode": "USD",
      "units": "14249"
    },
    "presentValueOfSavingsYear20": {
      "currencyCode": "USD",
      "units": "6006",
      "nanos": 564453125
    },
    "financiallyViable": true,
    "savingsLifetime": {
      "currencyCode": "USD",
      "units": "14249"
    },
    "presentValueOfSavingsLifetime": {
      "currencyCode": "USD",
      "units": "6006",
      "nanos": 564453125
    }
  }
}
```

