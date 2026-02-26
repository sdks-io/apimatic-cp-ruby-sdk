
# Payments V1 Refunds Closures Request

*This model accepts additional fields of type Object.*

## Structure

`PaymentsV1RefundsClosuresRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `note` | `String` | Optional | Optional note to attach to the refund closure. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "note": "Closing the refund",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

