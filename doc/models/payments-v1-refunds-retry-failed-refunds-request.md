
# Payments V1 Refunds Retry Failed Refunds Request

*This model accepts additional fields of type unknown.*

## Structure

`PaymentsV1RefundsRetryFailedRefundsRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `note` | `string \| undefined` | Optional | Optional note to attach to the refund retry. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "note": "Retrying refund due to previous failure",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

