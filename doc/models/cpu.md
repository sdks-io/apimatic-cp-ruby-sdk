
# Cpu

Get type of CPU architecture from user-agent string.

*This model accepts additional fields of type Object.*

## Structure

`Cpu`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `architecture` | `String` | Required | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "architecture": "ARM",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

