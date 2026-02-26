
# Product Data

Summary of individual line item that would appear on a receipt or billing summary for a buyer.

*This model accepts additional fields of type unknown.*

## Structure

`ProductData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `sku` | `string` | Required | Stock Keeping Unit (SKU) is a product and service identification code for a specific product.<br><br>**Constraints**: *Maximum Length*: `200` |
| `quantity` | `number` | Required | **Default**: `1`<br><br>**Constraints**: `>= 1` |
| `unitPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} |
| `totalPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Total Price for the line item. Should be equal to `unitPrice` * `quantity`, if `unitPrice` is specified. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "sku": "SKU-001",
  "quantity": 1,
  "unitPrice": {
    "currency": "USD",
    "value": 101,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "totalPrice": {
    "currency": "USD",
    "value": 10000,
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

