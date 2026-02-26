
# Refund Order Group Post 201 Response

Response containing the refunds created.

*This model accepts additional fields of type unknown.*

## Structure

`RefundOrderGroupPost201Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `refunds` | [`RefundItem[]`](../../doc/models/refund-item.md) | Required | - |
| `custom` | `unknown` | Required | Custom data associated with the refund. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "refunds": [],
  "custom": {
    "customField": "customFieldValue"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

