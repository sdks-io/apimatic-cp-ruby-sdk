
# Note Request

Request object for creating a note.

*This model accepts additional fields of type Object.*

## Structure

`NoteRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `entity_id` | `String` | Required | Unique identifier of whatever ID we decide to use. |
| `entity_type` | `String` | Required | Type of the ID that's connected to the note. |
| `text` | `String` | Required | The text of the note. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "entityId": "ord_1234567890",
  "entityType": "TRANSACTION_EVENT",
  "text": "This is a note about the transaction.",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

