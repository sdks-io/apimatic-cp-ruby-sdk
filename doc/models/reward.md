
# Reward

Rewards that will be earned by a buyer post-purchase.

*This model accepts additional fields of type Object.*

## Structure

`Reward`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amount_earned` | `Integer` | Required | Number of reward type earned, i.e. number of points.<br><br>**Constraints**: `>= 0` |
| `reward_program` | `String` | Required | Name of reward program that buyer is earning rewards with. |
| `reward_name` | `String` | Required | Name of type of reward, i.e. "Points". |
| `description` | `String` | Required | - |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "amountEarned": 1325,
  "rewardProgram": "Air Rewards",
  "rewardName": "Points",
  "description": "Earn 1,325 Air Points per member",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

