
# Action Base

An action that needs to be completed by the end-user.

*This model accepts additional fields of type Object.*

## Structure

`ActionBase`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `action_type` | [`ActionType`](../../doc/models/action-type.md) | Required | Type of action to take. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "actionType": "REDIRECT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

