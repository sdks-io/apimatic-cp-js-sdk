
# Bundle

Represents a collection of products and/or services sold as a single unit.

*This model accepts additional fields of type unknown.*

## Structure

`Bundle`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required, Constant | Discriminator used to identify the type of line item.<br><br>**Value**: `'BUNDLE'` |
| `title` | `string` | Required | What should be shown as the title of the line item on a receipt or billing summary. |
| `authorizationGroupId` | `string \| undefined` | Optional | AuthorizationGroup that the line item should be part of for splitting authorizations for Aggregate Payments Payments.<br><br>If this is set, there must be a matching AuthorizationGroup created in the PriceSummary.<br><br>> NOTE: Items within a Bundle should not have an `authorizationGroupId`, they will use the same `authorizationGroupId` as the top-level bundle. |
| `sku` | `string` | Required | Stock Keeping Unit (SKU) is a product and service identification code for a specific product.<br><br>**Constraints**: *Maximum Length*: `200` |
| `quantity` | `number` | Required | **Default**: `1`<br><br>**Constraints**: `>= 1` |
| `unitPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} |
| `totalPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Total Price for the line item. Should be equal to `unitPrice` * `quantity`, if `unitPrice` is specified. |
| `bundledItems` | [`BundledItem[]`](../../doc/models/containers/bundled-item.md) | Required | Represents a line item that is part of a bundle.<br><br>**Constraints**: *Minimum Items*: `1` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "type": "BUNDLE",
  "title": "Flight & Hotel Package",
  "authorizationGroupId": "PACKAGE",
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
  "bundledItems": [
    {
      "type": "PRODUCT",
      "title": "title2",
      "sku": "sku2",
      "quantity": 152,
      "unitPrice": {
        "currency": "currency6",
        "value": 100,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "totalPrice": null,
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

