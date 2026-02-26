
# Fulfilled Order

Contains the result of the order being fulfilled on the merchant's side.

Includes information on what was fulfilled and unfulfilled so CPD can
appropriately capture or cancel payments.

*This model accepts additional fields of type unknown.*

## Structure

`FulfilledOrder`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fulfillmentStatus` | [`FulfillmentStatus`](../../doc/models/fulfillment-status.md) | Required | Result of the fulfillment.<br><br>On `PARTIAL`, the amount that was fulfilled must be specified. |
| `fulfilledOrderAmount` | [`NonNegativeAmount \| undefined`](../../doc/models/non-negative-amount.md) | Optional | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} |
| `unfulfilledOrderAmount` | [`NonNegativeAmount \| undefined`](../../doc/models/non-negative-amount.md) | Optional | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} |
| `taxLines` | [`FulfilledTaxLine[] \| undefined`](../../doc/models/fulfilled-tax-line.md) | Optional | - |
| `lineItems` | [`FulfilledLineItem[] \| undefined`](../../doc/models/containers/fulfilled-line-item.md) | Optional | Represents a line item that has been fulfilled.<br><br>**Constraints**: *Minimum Items*: `1` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "fulfillmentStatus": "PARTIAL",
  "taxLines": [
    {
      "title": "Air Taxes and Fees",
      "fulfillmentStatus": "FULFILLED",
      "price": {
        "currency": "USD",
        "value": 10000,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "code": "code8",
      "authorizationGroupId": "authorizationGroupId4",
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
    },
    {
      "title": "Other taxes",
      "fulfillmentStatus": "FULFILLED",
      "price": {
        "currency": "USD",
        "value": 5000,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "code": "code8",
      "authorizationGroupId": "authorizationGroupId4",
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
  ],
  "lineItems": [
    {
      "type": "PRODUCT",
      "title": "Deluxe Widget",
      "fulfillmentStatus": "FULFILLED",
      "sku": "SKU-123",
      "quantity": 1,
      "unitPrice": {
        "currency": "USD",
        "value": 10000,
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
      "fulfilledPrice": {
        "currency": "currency4",
        "value": 204,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "authorizationGroupId": "authorizationGroupId0",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "fulfilledOrderAmount": {
    "currency": "currency2",
    "value": 8,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "unfulfilledOrderAmount": {
    "currency": "currency2",
    "value": 220,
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

