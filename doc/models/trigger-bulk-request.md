
# Trigger Bulk Request

Request object for triggering bulk payments.

*This model accepts additional fields of type Object.*

## Structure

`TriggerBulkRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bulk_actions` | [`Array[TransactionAction]`](../../doc/models/transaction-action.md) | Required | List of actions to be performed in bulk. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "bulkActions": [
    {
      "transactionId": "123456",
      "orderId": "123456",
      "amount": {
        "currency": "USD",
        "value": 101,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "type": "CANCEL",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

