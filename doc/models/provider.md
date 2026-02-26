
# Provider

Provider that performed the fraud assessment.

*This model accepts additional fields of type unknown.*

## Structure

`Provider`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string \| undefined` | Optional | Name of the fraud provider. |
| `externalId` | `string \| undefined` | Optional | Provider's identifier for the fraud assessment. |
| `externalStatus` | `string \| undefined` | Optional | Provider's status for the fraud assessment. |
| `externalCode` | `string \| undefined` | Optional | Provider's response code for the fraud assessment. |
| `externalDescription` | `string \| undefined` | Optional | Details provided by the provider about the result. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "name": "Accertify",
  "externalId": "eaaa71e4-b174-4b54-922e-88470954c7c2",
  "externalStatus": "PASSED",
  "externalCode": "0202",
  "externalDescription": "Details about success",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

