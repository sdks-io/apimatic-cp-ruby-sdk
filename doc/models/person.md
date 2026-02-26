
# Person

Person information.

*This model accepts additional fields of type Object.*

## Structure

`Person`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `given_name` | `String` | Required | Name bestowed upon an individual to differentiate them from other members of a group that share a family name.<br>In the U.S., the first name of a Person. |
| `family_name` | `String` | Required | Name bestowed upon an individual to denote membership in a group or family.<br>In the U.S., the last name of a Person. |
| `middle_name` | `String` | Optional | Secondary name bestowed upon an individual to differentiate them from others that have the same given name. |
| `name_prefix` | `String` | Optional | The portion of a name's full form of address that precedes the name itself. |
| `name_suffix` | `String` | Optional | The portion of a name's full form of address that follows the name itself. |
| `date_of_birth` | `Date` | Optional | The shopper's date of birth.<br><br>Format ISO-8601: YYYY-MM-DD |
| `gender` | [`Gender`](../../doc/models/gender.md) | Optional | Genders for individuals |
| `email` | `String` | Optional | User email address |
| `phone` | [`Phone`](../../doc/models/phone.md) | Optional | Telephone number. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "givenName": "John",
  "familyName": "Smith",
  "middleName": "Francis",
  "namePrefix": "Mr.",
  "nameSuffix": "IV",
  "dateOfBirth": "1970-01-01",
  "gender": "FEMALE",
  "email": "john.smith@example.com",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

