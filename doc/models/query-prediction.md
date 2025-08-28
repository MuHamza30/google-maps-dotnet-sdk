
# Query Prediction

## Structure

`QueryPrediction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Text` | [`Text`](../../doc/models/text.md) | Required | - |
| `StructuredFormat` | [`StructuredFormat`](../../doc/models/structured-format.md) | Required | - |

## Example (as JSON)

```json
{
  "text": {
    "text": "pizza",
    "matches": [
      {
        "endOffset": 5
      }
    ]
  },
  "structuredFormat": {
    "mainText": {
      "text": "pizza",
      "matches": [
        {
          "endOffset": 5
        }
      ]
    }
  }
}
```

