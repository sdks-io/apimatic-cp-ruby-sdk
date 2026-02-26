
# Payment Processor

Acquirer or Payment Service Provider (PSP) that processed the payment.

*This model accepts additional fields of type Object.*

## Structure

`PaymentProcessor`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `String` | Required | Name of the payment processor.<br><br>**Constraints**: *Maximum Length*: `100` |
| `mid` | `String` | Optional | Merchant Id (MID) used with the payment processor. |
| `external_transaction_id` | `String` | Optional | Transaction Identifer in the external payment processor's system. |
| `authorization_code` | `String` | Optional | Authorization code received from payment processor. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "name": "Chase",
  "mid": "MERCHANT-ID-123",
  "externalTransactionId": "CHASEsID-5115-4fb0-aaeb-bd7d92ecbbc2",
  "authorizationCode": "authorizationCode",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

