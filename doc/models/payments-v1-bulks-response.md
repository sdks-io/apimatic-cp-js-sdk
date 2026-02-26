
# Payments V1 Bulks Response

*This model accepts additional fields of type unknown.*

## Structure

`PaymentsV1BulksResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string \| undefined` | Optional | Identifier of the triggered bulk.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^blk_[a-zA-Z0-9]{22}$` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "id": "blk_s5raFzPCU3yqlVJiTcI7FN",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

