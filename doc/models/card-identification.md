
# Card Identification

Card identification details.

*This model accepts additional fields of type Object.*

## Structure

`CardIdentification`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `scheme` | [`CardScheme`](../../doc/models/card-scheme.md) | Optional | - |
| `funding_type` | [`FundingType`](../../doc/models/funding-type.md) | Optional | - |
| `country` | `String` | Optional | **Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{2}$` |
| `issuing_bank` | `String` | Optional | - |
| `category` | [`Category`](../../doc/models/category.md) | Optional | - |
| `level` | `String` | Optional | **Constraints**: *Maximum Length*: `50` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "fundingType": "CREDIT",
  "issuingBank": "CITIBANK N.A.",
  "category": "CONSUMER",
  "level": "Infinite",
  "scheme": "DISCOVER",
  "country": "country0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

