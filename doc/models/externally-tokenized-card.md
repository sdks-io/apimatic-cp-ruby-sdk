
# Externally Tokenized Card

Card data encrypted by the Payment Service Provider (PSP).

*This model accepts additional fields of type Object.*

## Structure

`ExternallyTokenizedCard`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `encrypted_card_data` | `String` | Required | The card data encrypted by the Payment Service Provider (PSP).<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `16384` |
| `psp` | `String` | Required, Constant | Payment Service Provider (PSP)<br><br>**Value**: `'FLEX_PAY'` |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "encryptedCardData": "eyJlbmMiOiJBMTI4Q0JDLUhTMjU2IiwiYWxnIjoiUlN....",
  "psp": "FLEX_PAY",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

