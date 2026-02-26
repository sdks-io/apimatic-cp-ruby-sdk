
# Payments V1 Schemes Response

*This model accepts additional fields of type Object.*

## Structure

`PaymentsV1SchemesResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `card_schemes` | [`Array[CardScheme]`](../../doc/models/card-scheme.md) | Optional | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "cardSchemes": [
    "VISA",
    "UATP"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

