
# Bundled Lodging Reservation

Represents a lodging reservation that is part of a bundle.

*This model accepts additional fields of type unknown.*

## Structure

`BundledLodgingReservation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required, Constant | Discriminator used to identify the type of line item.<br><br>**Value**: `'LODGING_RESERVATION'` |
| `title` | `string` | Required | What should be shown as the title of the line item on a receipt or billing summary. |
| `sku` | `string` | Required | Stock Keeping Unit (SKU) is a product and service identification code for a specific product.<br><br>**Constraints**: *Maximum Length*: `200` |
| `quantity` | `number` | Required | **Default**: `1`<br><br>**Constraints**: `>= 1` |
| `unitPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} |
| `totalPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Total Price for the line item. Should be equal to `unitPrice` * `quantity`, if `unitPrice` is specified. |
| `bookingReference` | `string` | Required | Reference number for the booking.<br><br>MUST match a bookingReference in `IndustryData.LodgingData`.<br><br>**Constraints**: *Minimum Length*: `1` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "type": "LODGING_RESERVATION",
  "title": "Hotel Reservation",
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
  "bookingReference": "REF001",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

