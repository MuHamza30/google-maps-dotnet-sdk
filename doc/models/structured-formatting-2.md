
# Structured Formatting 2

## Structure

`StructuredFormatting2`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MainText` | `string` | Required | - |
| `MainTextMatchedSubstrings` | [`List<MainTextMatchedSubstring>`](../../doc/models/main-text-matched-substring.md) | Required | - |
| `SecondaryText` | `string` | Required | - |

## Example (as JSON)

```json
{
  "main_text": "Paris",
  "main_text_matched_substrings": [
    {
      "length": 5,
      "offset": 0
    }
  ],
  "secondary_text": "France"
}
```

