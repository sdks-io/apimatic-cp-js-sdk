
# Informational Price Section

Section of the informational price breakdown.

*This model accepts additional fields of type unknown.*

## Structure

`InformationalPriceSection`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string \| undefined` | Optional | Optional type of row that can be passed.<br><br>Depending on where this displayed, this field may or may not be used.<br><br>**Constraints**: *Maximum Length*: `50` |
| `rows` | [`InformationalPriceRow[]`](../../doc/models/informational-price-row.md) | Required | - |
| `totalRow` | [`TotalRow`](../../doc/models/total-row.md) | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "type": "AIR",
  "rows": [
    {
      "title": "US Transportation Tax",
      "amount": {
        "currency": "USD",
        "value": 101,
        "exampleAdditionalProperty": {
          "key1": "val1",
          "key2": "val2"
        }
      },
      "amountDescriptor": "x3 Passengers",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "totalRow": {
    "title": "Total Taxes and Fees",
    "amount": {
      "currency": "USD",
      "value": 101,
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

