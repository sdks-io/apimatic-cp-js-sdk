
# Security Code

Configuration related to card security codes (e.g. CVVs).

*This model accepts additional fields of type unknown.*

## Structure

`SecurityCode`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `digits` | `number` | Required | Exact number of digts that the security code should be.<br><br>**Constraints**: `>= 0`, `<= 4` |
| `required` | `boolean` | Required | If the card's security code is required.<br><br>Some card schemes, like UATP do not use security codes. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "digits": 3,
  "required": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

