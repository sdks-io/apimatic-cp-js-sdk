
# Action Base

An action that needs to be completed by the end-user.

*This model accepts additional fields of type unknown.*

## Structure

`ActionBase`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `actionType` | [`ActionType`](../../doc/models/action-type.md) | Required | Type of action to take. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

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

