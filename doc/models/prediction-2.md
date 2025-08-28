
# Prediction 2

## Structure

`Prediction2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Description` | `string` | Required | - |
| `MatchedSubstrings` | [`List<MatchedSubstring>`](../../doc/models/matched-substring.md) | Required | - |
| `PlaceId` | `string` | Required | - |
| `Reference` | `string` | Required | - |
| `StructuredFormatting` | [`StructuredFormatting2`](../../doc/models/structured-formatting-2.md) | Required | - |
| `Terms` | [`List<Term>`](../../doc/models/term.md) | Required | - |
| `Types` | `List<string>` | Required | - |

## Example (as JSON)

```json
{
  "description": "Paris, France",
  "matched_substrings": [
    {
      "length": 5,
      "offset": 0
    }
  ],
  "place_id": "ChIJD7fiBh9u5kcRYJSMaMOCCwQ",
  "reference": "ChIJD7fiBh9u5kcRYJSMaMOCCwQ",
  "structured_formatting": {
    "main_text": "Paris",
    "main_text_matched_substrings": [
      {
        "length": 5,
        "offset": 0
      }
    ],
    "secondary_text": "France"
  },
  "terms": [
    {
      "offset": 0,
      "value": "Paris"
    },
    {
      "offset": 7,
      "value": "France"
    }
  ],
  "types": [
    "locality",
    "political",
    "geocode"
  ]
}
```

