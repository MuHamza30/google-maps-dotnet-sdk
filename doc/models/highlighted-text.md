
# Highlighted Text

## Structure

`HighlightedText`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Text` | `string` | Required | - |
| `HighlightedTextRanges` | [`List<HighlightedTextRange>`](../../doc/models/highlighted-text-range.md) | Optional | - |

## Example (as JSON)

```json
{
  "text": "\"Although it's kinda spicy.\"",
  "highlightedTextRanges": [
    {
      "startIndex": 21,
      "endIndex": 26
    }
  ]
}
```

