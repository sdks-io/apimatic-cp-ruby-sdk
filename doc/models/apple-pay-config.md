
# Apple Pay Config

Configuration for Apple Pay.

*This model accepts additional fields of type Object.*

## Structure

`ApplePayConfig`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchant_id` | `String` | Required | Merchant identifier to be used for the payment |
| `supported_schemes` | [`Array[CardScheme]`](../../doc/models/card-scheme.md) | Required | Card Schemes(without configuration) supported for payment |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "merchantId": "merchant.app.companyname.api.payments.test",
  "supportedSchemes": [
    "UNION_PAY",
    "VISA"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

