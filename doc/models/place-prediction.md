
# Place Prediction

## Structure

`PlacePrediction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Place` | `string` | Required | - |
| `PlaceId` | `string` | Required | - |
| `Text` | [`Text`](../../doc/models/text.md) | Required | - |
| `StructuredFormat` | [`StructuredFormat1`](../../doc/models/structured-format-1.md) | Required | - |
| `Types` | `List<string>` | Required | - |

## Example (as JSON)

```json
{
  "place": "places/ChIJDXnVx4NZwokRv595PRboTQk",
  "placeId": "ChIJDXnVx4NZwokRv595PRboTQk",
  "text": {
    "text": "PizzArte, West 55th Street, New York, NY, USA",
    "matches": [
      {
        "endOffset": 5
      }
    ]
  },
  "structuredFormat": {
    "mainText": {
      "text": "PizzArte",
      "matches": [
        {
          "endOffset": 5
        }
      ]
    },
    "secondaryText": {
      "text": "West 55th Street, New York, NY, USA"
    }
  },
  "types": [
    "point_of_interest",
    "italian_restaurant",
    "food",
    "establishment",
    "restaurant",
    "pizza_restaurant"
  ]
}
```

