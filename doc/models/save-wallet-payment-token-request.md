
# Save Wallet Payment Token Request

Wrapper object for saving wallet token request

*This model accepts additional fields of type Object.*

## Structure

`SaveWalletPaymentTokenRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `wallet_type` | [`WalletType`](../../doc/models/wallet-type.md) | Required | Digital wallet type |
| `token` | `Object` | Required | Original wallet token with metadata, the one that is received from the wallet service. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "walletType": "APPLE_PAY",
  "token": {
    "walletToken": ""
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

