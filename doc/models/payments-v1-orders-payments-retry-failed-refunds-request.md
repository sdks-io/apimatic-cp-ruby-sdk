
# Payments V1 Orders Payments Retry Failed Refunds Request

*This model accepts additional fields of type Object.*

## Structure

`PaymentsV1OrdersPaymentsRetryFailedRefundsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `note` | `String` | Optional | Optional note to attach to the refund retry. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "note": "Retrying refund due to previous failure",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

