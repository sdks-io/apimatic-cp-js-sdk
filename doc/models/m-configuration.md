
# M Configuration

How to configure a given card scheme.

*This model accepts additional fields of type unknown.*

## Structure

`MConfiguration`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `securityCode` | [`SecurityCode \| undefined`](../../doc/models/security-code.md) | Optional | Configuration related to card security codes (e.g. CVVs). |
| `cardNumber` | [`CardNumber \| undefined`](../../doc/models/card-number.md) | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "securityCode": {
    "digits": 4,
    "required": false,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "cardNumber": {
    "minimumDigits": 19,
    "maximumDigits": 19,
    "visualFormats": {
      "key0": "visualFormats9",
      "key1": "visualFormats0",
      "key2": "visualFormats1"
    },
    "binRanges": "binRanges2",
    "luhnVerifiable": false,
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

