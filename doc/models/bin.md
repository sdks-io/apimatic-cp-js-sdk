
# Bin

The first digits of a card number, which identify the card issuer.

*This model accepts additional fields of type unknown.*

## Structure

`Bin`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bin` | `string` | Required | The first digits of a card number, which identify the card issuer. 4 digits minimum.<br><br>**Constraints**: *Minimum Length*: `4`, *Maximum Length*: `11`, *Pattern*: `^\d{4,11}$` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "bin": "123456",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

