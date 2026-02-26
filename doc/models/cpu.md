
# Cpu

Get type of CPU architecture from user-agent string.

*This model accepts additional fields of type unknown.*

## Structure

`Cpu`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `architecture` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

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

