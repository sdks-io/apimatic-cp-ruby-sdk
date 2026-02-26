
# Refund Order Group Post 201 Response

Response containing the refunds created.

*This model accepts additional fields of type Object.*

## Structure

`RefundOrderGroupPost201Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `refunds` | [`Array[RefundItem]`](../../doc/models/refund-item.md) | Required | - |
| `custom` | `Object` | Required | Custom data associated with the refund. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "refunds": [],
  "custom": {
    "customField": "customFieldValue"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

