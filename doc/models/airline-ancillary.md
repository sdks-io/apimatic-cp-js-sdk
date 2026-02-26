
# Airline Ancillary

Represents an airline ancillary that is part of a bundle.

*This model accepts additional fields of type unknown.*

## Structure

`AirlineAncillary`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string` | Required, Constant | Discriminator used to identify the type of line item.<br><br>**Value**: `'AIRLINE_ANCILLARY'` |
| `title` | `string` | Required | What should be shown as the title of the line item on a receipt or billing summary. |
| `authorizationGroupId` | `string \| undefined` | Optional | AuthorizationGroup that the line item should be part of for splitting authorizations for Aggregate Payments Payments.<br><br>If this is set, there must be a matching AuthorizationGroup created in the PriceSummary.<br><br>> NOTE: Items within a Bundle should not have an `authorizationGroupId`, they will use the same `authorizationGroupId` as the top-level bundle. |
| `sku` | `string` | Required | Stock Keeping Unit (SKU) is a product and service identification code for a specific product.<br><br>**Constraints**: *Maximum Length*: `200` |
| `quantity` | `number` | Required | **Default**: `1`<br><br>**Constraints**: `>= 1` |
| `unitPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | An amount that is a nonnegative number, i.e. {0, 1, 2, 3, 4, 5,…} |
| `totalPrice` | [`NonNegativeAmount`](../../doc/models/non-negative-amount.md) | Required | Total Price for the line item. Should be equal to `unitPrice` * `quantity`, if `unitPrice` is specified. |
| `pnr` | `string` | Required | Passenger Name Record.<br><br>MUST match a PNR in `IndustryData.AirlineData`. |
| `passengerId` | `string \| undefined` | Optional | If ancillary is linked to a specific passenger, include id linking it to that passenger. |
| `journeySegment` | [`JourneySegment \| undefined`](../../doc/models/journey-segment.md) | Optional | Optional journey segment that ancillary is tied to.<br><br>Example:<br>If a bag is being sold for an entire journey segment, regardless of number of layovers (legs), this should be provided. |
| `travelLegId` | `string \| undefined` | Optional | If ancillary is linked to a specific leg of travel, include id linking it to that leg. |
| `details` | [`AncillaryDetails`](../../doc/models/ancillary-details.md) | Required | Airline Ancillary details and codes. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "type": "AIRLINE_ANCILLARY",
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
  "pnr": "PNR001",
  "passengerId": "7d71c9eb-723f-4f30-8da8-54374bd01b00",
  "travelLegId": "ORD-JFK-ABCDE1-AA-BA98-2024-11-15T12:13:14.100+01:00",
  "details": {
    "subcode": "0MJ",
    "group": "BG",
    "subgroup": "CY",
    "rficCode": "A",
    "descriptions": {
      "10": "Up to 22 lb/10 kg",
      "80": "Between 80 li/201 lcm and 109 li/277 lcm"
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "journeySegment": "INBOUND",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

