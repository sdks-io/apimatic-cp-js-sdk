
# Card Identification

Card identification details.

*This model accepts additional fields of type unknown.*

## Structure

`CardIdentification`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `scheme` | [`CardScheme \| undefined`](../../doc/models/card-scheme.md) | Optional | - |
| `fundingType` | [`FundingType \| undefined`](../../doc/models/funding-type.md) | Optional | - |
| `country` | `string \| undefined` | Optional | **Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{2}$` |
| `issuingBank` | `string \| undefined` | Optional | - |
| `category` | [`Category \| undefined`](../../doc/models/category.md) | Optional | - |
| `level` | `string \| undefined` | Optional | **Constraints**: *Maximum Length*: `50` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "fundingType": "CREDIT",
  "issuingBank": "CITIBANK N.A.",
  "category": "CONSUMER",
  "level": "Infinite",
  "scheme": "DISCOVER",
  "country": "country0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

