
# Externally Tokenized Card

Card data encrypted by the Payment Service Provider (PSP).

*This model accepts additional fields of type unknown.*

## Structure

`ExternallyTokenizedCard`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `encryptedCardData` | `string` | Required | The card data encrypted by the Payment Service Provider (PSP).<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `16384` |
| `psp` | `string` | Required, Constant | Payment Service Provider (PSP)<br><br>**Value**: `'FLEX_PAY'` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "encryptedCardData": "eyJlbmMiOiJBMTI4Q0JDLUhTMjU2IiwiYWxnIjoiUlN....",
  "psp": "FLEX_PAY",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

