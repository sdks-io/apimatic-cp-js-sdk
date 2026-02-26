
# Wallet Tokenized Token Identification

Card identification details.

*This model accepts additional fields of type unknown.*

## Structure

`WalletTokenizedTokenIdentification`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `scheme` | [`CardScheme \| undefined`](../../doc/models/card-scheme.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "scheme": "MASTERCARD",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

