
# Search Vouchers Request

Search vouchers request.

*This model accepts additional fields of type Object.*

## Structure

`SearchVouchersRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `String` | Optional | Identifier for an order.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `owners` | [`Array[PersonName]`](../../doc/models/person-name.md) | Required | List of owners with issued vouchers |
| `issuer` | `String` | Required, Constant | Issuer of the voucher<br><br>**Value**: `'SWAV_PAYMENT_GATEWAY'` |
| `voucher_type` | [`VoucherType`](../../doc/models/voucher-type.md) | Required | Type of voucher |
| `merchant_order_reference` | `String` | Required | Reference for identifying an order.<br><br>**Constraints**: *Minimum Length*: `6`, *Maximum Length*: `7` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "orderId": "ord_s5raFzPCU3yqlVJiTcI7FN",
  "owners": [
    {
      "givenName": "John",
      "familyName": "Doe",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "issuer": "SWAV_PAYMENT_GATEWAY",
  "voucherType": "VTC",
  "merchantOrderReference": "PNR123",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

