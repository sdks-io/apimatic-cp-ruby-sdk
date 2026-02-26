
# Room

Details of a room

*This model accepts additional fields of type Object.*

## Structure

`Room`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `String` | Required | Unique identifier for the room |
| `room_type` | `String` | Required | Type of room |
| `bed_type` | `String` | Required | Type of bed in the room |
| `description` | `String` | Required | Description of the room |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "HH-1234",
  "roomType": "DELUXE",
  "bedType": "KING",
  "description": "Deluxe room with king bed",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

