
# Financial Details

## Structure

`FinancialDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `InitialAcKwhPerYear` | `double` | Required | - |
| `RemainingLifetimeUtilityBill` | [`RemainingLifetimeUtilityBill`](../../doc/models/remaining-lifetime-utility-bill.md) | Required | - |
| `FederalIncentive` | [`FederalIncentive`](../../doc/models/federal-incentive.md) | Required | - |
| `StateIncentive` | [`StateIncentive`](../../doc/models/state-incentive.md) | Required | - |
| `UtilityIncentive` | [`UtilityIncentive`](../../doc/models/utility-incentive.md) | Required | - |
| `LifetimeSrecTotal` | [`LifetimeSrecTotal`](../../doc/models/lifetime-srec-total.md) | Required | - |
| `CostOfElectricityWithoutSolar` | [`CostOfElectricityWithoutSolar`](../../doc/models/cost-of-electricity-without-solar.md) | Required | - |
| `NetMeteringAllowed` | `bool` | Required | - |
| `SolarPercentage` | `double` | Required | - |
| `PercentageExportedToGrid` | `int` | Required | - |

## Example (as JSON)

```json
{
  "initialAcKwhPerYear": 1959.802,
  "remainingLifetimeUtilityBill": {
    "currencyCode": "USD",
    "units": "5578"
  },
  "federalIncentive": {
    "currencyCode": "USD",
    "units": "2114"
  },
  "stateIncentive": {
    "currencyCode": "USD",
    "units": "1233"
  },
  "utilityIncentive": {
    "currencyCode": "USD",
    "units": "320"
  },
  "lifetimeSrecTotal": {
    "currencyCode": "USD"
  },
  "costOfElectricityWithoutSolar": {
    "currencyCode": "USD",
    "units": "19826"
  },
  "netMeteringAllowed": true,
  "solarPercentage": 99.8461,
  "percentageExportedToGrid": 0
}
```

