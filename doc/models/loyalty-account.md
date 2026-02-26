
# Loyalty Account

Loyalty account information.

*This model accepts additional fields of type unknown.*

## Structure

`LoyaltyAccount`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `program` | `string` | Required | Name of the loyalty program. |
| `number` | `string` | Required | Unique loyalty number associated with an individual customer. |
| `tier` | `string \| undefined` | Optional | Tier that customer has achieved in the program. |
| `joined` | `string \| undefined` | Optional | Date that the program was joined by the customer. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "program": "Airline SkyKilometers",
  "number": "39455X23",
  "tier": "Lifetime Diamond",
  "joined": "2011-05-12",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

