
# Fulfillment Data

Additional information that is sent with line items/tax lines on fulfillment.

*This model accepts additional fields of type unknown.*

## Structure

`FulfillmentData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fulfillmentStatus` | [`FulfillmentStatus`](../../doc/models/fulfillment-status.md) | Required | Result of the fulfillment.<br><br>On `PARTIAL`, the amount that was fulfilled must be specified. |
| `fulfilledPrice` | [`Amount \| undefined`](../../doc/models/amount.md) | Optional | Conditional property that should be sent if `fulfillmentStatus` is `PARTIAL`.<br><br>`fulfilledPrice` must be less than or equal to original `price`. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "fulfillmentStatus": "PARTIAL",
  "fulfilledPrice": {
    "currency": "currency4",
    "value": 204,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

