
# Owner

*This model accepts additional fields of type Object.*

## Structure

`Owner`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Optional | **Constraints**: *Maximum Length*: `50` |
| `loyalty_account_id` | `String` | Optional | **Constraints**: *Maximum Length*: `100` |
| `given_name` | `String` | Required | Name bestowed upon an individual to differentiate them from other members of a group that share a family name.<br>In the U.S., the first name of a Person. |
| `family_name` | `String` | Required | Name bestowed upon an individual to denote membership in a group or family.<br>In the U.S., the last name of a Person. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "6B29FC40-CA47-1067-B31D-00DD010662DA",
  "loyaltyAccountId": "abc12345",
  "givenName": "John",
  "familyName": "Smith",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

