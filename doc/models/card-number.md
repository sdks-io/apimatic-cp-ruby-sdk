
# Card Number

*This model accepts additional fields of type Object.*

## Structure

`CardNumber`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `minimum_digits` | `Integer` | Required | Minimum number of digits allowable for the card number.<br><br>**Constraints**: `>= 9`, `<= 19` |
| `maximum_digits` | `Integer` | Required | Maximum number of digits allowable for the card number.<br><br>**Constraints**: `>= 9`, `<= 19` |
| `visual_formats` | `Hash[String, String]` | Required | How the card number should be visually displayed for a given number of digits.<br><br>Example:<br><br>```<br>  "16": "4,4,4,4"<br>```<br><br>Would say that for card numbers with 16 digts, show the numbers in 4,4,4,4 chunks.<br><br>So the number 1234123412341234 should show as:<br>1234-1234-1234-1234 |
| `bin_ranges` | `String` | Required | Location of file to retrieve bin ranges for this card scheme.<br><br>These bin ranges can be used to identify the card. |
| `luhn_verifiable` | `TrueClass \| FalseClass` | Required | If numbers for this card scheme are verifiable using Luhn's algorithm or not. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "minimumDigits": 16,
  "maximumDigits": 19,
  "visualFormats": {
    "16": "4,4,4,4"
  },
  "binRanges": "https://api.cellpointdigital.com/storage/binRanges/VISA/VISA-1691574983.csv",
  "luhnVerifiable": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

