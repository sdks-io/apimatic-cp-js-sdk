
# Reward

Rewards that will be earned by a buyer post-purchase.

*This model accepts additional fields of type unknown.*

## Structure

`Reward`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `amountEarned` | `number` | Required | Number of reward type earned, i.e. number of points.<br><br>**Constraints**: `>= 0` |
| `rewardProgram` | `string` | Required | Name of reward program that buyer is earning rewards with. |
| `rewardName` | `string` | Required | Name of type of reward, i.e. "Points". |
| `description` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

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

