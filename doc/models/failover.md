
# Failover

*This model accepts additional fields of type unknown.*

## Structure

`Failover`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `processorName` | `string \| undefined` | Optional | Name of the payment processor.<br><br>**Constraints**: *Maximum Length*: `100` |
| `mid` | `string \| undefined` | Optional | Merchant Id (MID) used with the payment processor. |
| `failure` | [`TransactionFailure \| undefined`](../../doc/models/transaction-failure.md) | Optional | Details about a failure that happened on a transaction. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "processorName": "Chase",
  "mid": "MERCHANT-ID-123",
  "failure": {
    "module": "PAYMENT_PROCESSOR",
    "category": "TRANSACTION_ERROR",
    "reason": "reason8",
    "description": "description4",
    "attemptedAmount": {
      "currency": "currency2",
      "value": 82,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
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

