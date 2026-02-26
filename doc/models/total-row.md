
# Total Row

*This model accepts additional fields of type Object.*

## Structure

`TotalRow`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `title` | `String` | Required | Text to show the buyer, informing them of the title of the row with the total sum of taxes or fees. |
| `amount` | [`Amount`](../../doc/models/amount.md) | Required | The amount an item costs. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "title": "Total Taxes and Fees",
  "amount": {
    "currency": "USD",
    "value": 101,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

