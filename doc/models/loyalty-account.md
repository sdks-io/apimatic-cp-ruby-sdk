
# Loyalty Account

Loyalty account information.

*This model accepts additional fields of type Object.*

## Structure

`LoyaltyAccount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `program` | `String` | Required | Name of the loyalty program. |
| `number` | `String` | Required | Unique loyalty number associated with an individual customer. |
| `tier` | `String` | Optional | Tier that customer has achieved in the program. |
| `joined` | `Date` | Optional | Date that the program was joined by the customer. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "program": "Airline SkyKilometers",
  "number": "39455X23",
  "tier": "Lifetime Diamond",
  "joined": "2011-05-12",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

