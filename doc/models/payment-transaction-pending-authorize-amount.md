
# Payment Transaction Pending Authorize Amount

If `status` is `AUTHORIZE_INITIATED` this is the amount that will be attempted to be authorized.

*This model accepts additional fields of type Object.*

## Structure

`PaymentTransactionPendingAuthorizeAmount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `currency` | `String` | Required | ISO 4217 currency code. Must be UPPERCASE.<br><br>**Constraints**: *Minimum Length*: `3`, *Maximum Length*: `3`, *Pattern*: `^[A-Z]{3}$` |
| `value` | `Integer` | Required | Cost in the lowest denominator of the currency.<br><br>E.g. 101 for £1.01<br><br>**Constraints**: `>= 0` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "currency": "USD",
  "value": 101,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

