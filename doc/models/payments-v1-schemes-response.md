
# Payments V1 Schemes Response

*This model accepts additional fields of type unknown.*

## Structure

`PaymentsV1SchemesResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `cardSchemes` | [`CardScheme[] \| undefined`](../../doc/models/card-scheme.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "cardSchemes": [
    "VISA",
    "UATP"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

