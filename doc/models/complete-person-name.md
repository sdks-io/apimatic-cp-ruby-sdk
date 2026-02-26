
# Complete Person Name

Full name of an individual.

*This model accepts additional fields of type Object.*

## Structure

`CompletePersonName`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `given_name` | `String` | Required | Name bestowed upon an individual to differentiate them from other members of a group that share a family name.<br>In the U.S., the first name of a Person. |
| `family_name` | `String` | Required | Name bestowed upon an individual to denote membership in a group or family.<br>In the U.S., the last name of a Person. |
| `middle_name` | `String` | Optional | Secondary name bestowed upon an individual to differentiate them from others that have the same given name. |
| `name_prefix` | `String` | Optional | The portion of a name's full form of address that precedes the name itself. |
| `name_suffix` | `String` | Optional | The portion of a name's full form of address that follows the name itself. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "givenName": "John",
  "familyName": "Smith",
  "middleName": "Francis",
  "namePrefix": "Mr.",
  "nameSuffix": "IV",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

