
# Payments V1 Refunds Closures Request

*This model accepts additional fields of type unknown.*

## Structure

`PaymentsV1RefundsClosuresRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `note` | `string \| undefined` | Optional | Optional note to attach to the refund closure. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "note": "Closing the refund",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

