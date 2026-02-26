
# Activity Data

Activity that is being purchased, such as tickets to an event.

*This model accepts additional fields of type unknown.*

## Structure

`ActivityData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `language` | `string \| undefined` | Optional | Language (ISO 639-1) code of the language that the activity will be in.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[a-z]{2}$` |
| `activityType` | `string \| undefined` | Optional | Type of activity.<br><br>Options are:<br><br>- comedy<br>- concert<br>- sports<br>- theater |
| `location` | [`Location \| undefined`](../../doc/models/location.md) | Optional | Details about a particular location. |
| `supplierName` | `string \| undefined` | Optional | Name of company supplying this activity. |
| `startTime` | `string` | Required | Planned start time of the activity. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "language": "en",
  "activityType": "Theater",
  "supplierName": "ACME",
  "startTime": "11/15/2024 11:13:14",
  "location": {
    "country": "country8",
    "name": "name4",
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

