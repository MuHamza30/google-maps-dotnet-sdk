
# Financed Purchase Savings

## Structure

`FinancedPurchaseSavings`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AnnualLoanPayment` | [`AnnualLoanPayment`](../../doc/models/annual-loan-payment.md) | Required | - |
| `RebateValue` | [`RebateValue1`](../../doc/models/rebate-value-1.md) | Required | - |
| `LoanInterestRate` | `double` | Required | - |
| `Savings` | [`Savings`](../../doc/models/savings.md) | Required | - |

## Example (as JSON)

```json
{
  "annualLoanPayment": {
    "currencyCode": "USD",
    "units": "257",
    "nanos": 73425293
  },
  "rebateValue": {
    "currencyCode": "USD"
  },
  "loanInterestRate": 0.0349,
  "savings": {
    "savingsYear1": {
      "currencyCode": "USD",
      "units": "346"
    },
    "savingsYear20": {
      "currencyCode": "USD",
      "units": "9107"
    },
    "presentValueOfSavingsYear20": {
      "currencyCode": "USD",
      "units": "6073",
      "nanos": 933593750
    },
    "financiallyViable": true,
    "savingsLifetime": {
      "currencyCode": "USD",
      "units": "9107"
    },
    "presentValueOfSavingsLifetime": {
      "currencyCode": "USD",
      "units": "6073",
      "nanos": 933593750
    }
  }
}
```

