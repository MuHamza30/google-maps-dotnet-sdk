
# Structured Formatting

## Structure

`StructuredFormatting`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MainText` | `string` | Required | - |
| `MainTextMatchedSubstrings` | [`List<MainTextMatchedSubstring>`](../../doc/models/main-text-matched-substring.md) | Required | - |
| `SecondaryText` | `string` | Required | - |
| `SecondaryTextMatchedSubstrings` | [`List<SecondaryTextMatchedSubstring>`](../../doc/models/secondary-text-matched-substring.md) | Required | - |

## Example (as JSON)

```json
{
  "main_text": "pizza",
  "main_text_matched_substrings": [
    {
      "length": 5,
      "offset": 0
    }
  ],
  "secondary_text": "near Paris, France",
  "secondary_text_matched_substrings": [
    {
      "length": 3,
      "offset": 5
    }
  ]
}
```

