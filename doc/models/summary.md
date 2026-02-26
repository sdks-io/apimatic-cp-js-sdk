
# Summary

Summary of the results of the bulk payment.

*This model accepts additional fields of type unknown.*

## Structure

`Summary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `results` | [`TransactionActionResult[]`](../../doc/models/transaction-action-result.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "results": [
    {
      "action": {
        "transactionId": "txn_abc123",
        "orderId": "ord_def456",
        "amount": {
          "currency": "USD",
          "value": 10000,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "type": "CAPTURE",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "status": "SUCCEEDED",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    {
      "action": {
        "transactionId": "txn_ghi789",
        "orderId": "ord_jkl012",
        "amount": {
          "currency": "USD",
          "value": 5000,
          "exampleAdditionalProperty": {
            "key1": "val1",
            "key2": "val2"
          }
        },
        "type": "REFUND",
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "status": "PENDING",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

