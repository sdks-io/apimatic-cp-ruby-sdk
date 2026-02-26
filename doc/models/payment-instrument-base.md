
# Payment Instrument Base

The payment instrument that is being used in the transaction.

*This model accepts additional fields of type Object.*

## Structure

`PaymentInstrumentBase`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`PaymentMethod`](../../doc/models/payment-method.md) | Required | Payment method type. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "method": "CARD",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

