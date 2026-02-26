
# Refund Reason

Optional merchant-defined reason for the refund.

*This model accepts additional fields of type unknown.*

## Structure

`RefundReason`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `code` | `string` | Required | Merchant-defined code for the reason of the refund.<br><br>**Constraints**: *Maximum Length*: `50` |
| `description` | `string` | Required | Human-readable reason for the refund.<br><br>**Constraints**: *Maximum Length*: `10000` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "code": "XY",
  "description": "Service unfulfilled.",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

