
# Redirect Action

An action that needs to be completed by the end-user.

*This model accepts additional fields of type unknown.*

## Structure

`RedirectAction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `actionType` | [`ActionType`](../../doc/models/action-type.md) | Required | Type of action to take. |
| `url` | `string` | Required | Specifies the URL to redirect to. |
| `method` | `string` | Required | The HTTP method required to make the related call. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "actionType": "REDIRECT",
  "url": "https://example.com/redirect",
  "method": "POST",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

